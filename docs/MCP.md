# MCP (предложение по дизайну)

> Статус: **черновик, ничего не реализовано.** Цель: показать, как подключить MCP к ActiveHarness так, чтобы он не создавал параллельную систему исполнения, а вписывался в существующие `Tool`, `Agent`, хуки и трассировку.

## 1. Что такое MCP (коротко)

**MCP (Model Context Protocol)** — открытый протокол, по которому приложение (клиент) общается с **MCP-сервером** через JSON-RPC. Сервер может отдавать:

| Что | Для чего | Аналог в ActiveHarness |
| --- | --- | --- |
| **tools** | действия, которые может вызвать модель (`tools/list`, `tools/call`) | [`Tool`](TOOLS.md) |
| **resources** | данные «только для чтения» (файлы, записи БД, документы) | источник для `context_builder` / `Memory` |
| **prompts** | готовые шаблоны промптов | [`Prompt`](PROMPTS.md) |

Транспорты: **stdio** (клиент запускает локальный процесс, например `npx @modelcontextprotocol/server-filesystem`) и **Streamable HTTP** (удалённый сервер по URL, обычно с токеном).

## 2. Два направления

```
                 ┌──────────────── ActiveHarness ────────────────┐
 внешний MCP ──► │  MCP-КЛИЕНТ ──► Tool (обёртка) ──► Agent       │   «использовать чужие инструменты»
 сервер          └────────────────────────────────────────────────┘

                 ┌──────────────── ActiveHarness ────────────────┐
 Claude Desktop, │  MCP-СЕРВЕР ◄── Tool (ваши) ◄── Tool.call      │   «отдать свои инструменты наружу»
 IDE, другие     └────────────────────────────────────────────────┘
 агенты
```

В обоих случаях **единственная дверь — `Tool`**: любой вызов проходит через его шаги, проверки и `deny!`. MCP — это транспорт и каталог, а не новая модель безопасности.

## 3. Принципы (важнее кода)

1. **Default deny.** Подключили сервер ≠ разрешили все его тулы. В агент попадают только перечисленные (`only:`), остальные не существуют.
2. **Каждый MCP-инструмент — обычный `Tool`** со своим `tool_scope` (имя сервера) и `tool_name`. Поэтому для него работают шаги, хуки, лимиты агента, трасса и `detail`.
3. **Всё, что приходит от сервера, недоверенно:** описания тулов, аргументы по схеме, ответы (в них может быть prompt injection). Подсказки `readOnlyHint` / `destructiveHint` из аннотаций — только подсказка, не политика.
4. **Секреты** (токены) живут в конфигурации клиента и не попадают ни в `input`, ни в сообщения модели, ни в `detail`.
5. **Размер и время:** лимит на длину ответа и таймаут на вызов — до того, как результат вернётся модели.

## 4. Клиент: использовать чужие инструменты

### 4.1 Как это могло бы выглядеть

```ruby
# app/ai/mcp/github_mcp.rb
class GithubMcp < ActiveHarness::MCP
  tool_scope :github                          # имя в ActiveHarness: github::create_issue

  url   "https://mcp.example.com/github"      # Streamable HTTP;  или  command "npx", "-y", "…"  для stdio
  bearer_token { ENV.fetch("GITHUB_MCP_TOKEN") }
  timeout 15

  only :search_issues, :create_issue          # default deny: остальных тулов сервера нет
end
```

```ruby
# app/ai/agents/triage_agent.rb
class TriageAgent < ActiveHarness::Agent
  max_turns 10

  request TriageRequest
  tools   LsTool, *GithubMcp.tools            # MCP-инструменты — обычные Tool-классы
end
```

`GithubMcp.tools` читает `tools/list`, берёт только разрешённые и **собирает по каждому `Tool`-класс**: `tool_name` — имя тула на сервере, `description` и схема параметров — из `inputSchema`, а `perform` вызывает `tools/call`.

### 4.2 Свои проверки поверх чужого тула

Шаги и хуки добавляются так же, как у обычного `Tool`:

```ruby
class GithubMcp < ActiveHarness::MCP
  # …

  # шаг выполняется ДО отправки на сервер, deny! — отказ без обращения к сети
  step :only_our_repo do |input|
    deny!("only the acme/* repositories") unless input[:repo].to_s.start_with?("acme/")
  end

  # очистка ответа: обрезать и пометить как недоверенный
  on :after_perform do |output|
    self.output = output.to_s[0, 4_000]
  end
end
```

Для записи нужен человек или трибунал — как и для любого опасного тула:

```ruby
class TriageAgent < ActiveHarness::Agent
  on :before_tool, "github::create_issue" do |call|
    deny!("rejected by tribunal") unless IssueSafetyTribunal.new(input: call.input.to_json).call.verdict
  end
end
```

### 4.3 Что происходит при вызове

```
модель просит github__create_issue
  → реестр агента (нет в only → «unknown tool»)
  → шаги Tool (only_our_repo …, deny! при отказе)
  → MCP: tools/call по stdio/HTTP, таймаут
  → результат:  isError=false → ToolResult(:ok, output = текст/JSON из content)
                isError=true  → ToolResult(:error), модель видит безопасное сообщение, текст сервера → detail
```

## 5. Сервер: отдать свои инструменты наружу

Ваши `Tool` уже описывают всё, что нужно MCP: имя, описание, схему и безопасное исполнение.

```ruby
# app/ai/mcp/workspace_server.rb
class WorkspaceServer < ActiveHarness::MCP::Server
  server_name "acme-workspace"

  tools LsTool, ReadFileTool            # только перечисленные; RmTool наружу не отдаётся

  authenticate { |token| User.find_by(mcp_token: token) }     # возвращает пользователя → context[:user]
end
```

```ruby
# stdio: для локальных клиентов (Claude Desktop, IDE)
WorkspaceServer.run_stdio

# HTTP: Rack-приложение для config.ru / Rails routes
mount WorkspaceServer.rack_app => "/mcp"
```

Соответствие протокола:

| MCP | ActiveHarness |
| --- | --- |
| `tools/list` | `tools.map(&:to_schema)` |
| `tools/call` | `Tool.call(input: arguments, context: { user: user })` |
| `content` ответа | `ToolResult#output` (текст) |
| `isError: true` | `status != :ok`; наружу только безопасное сообщение (`failed_step.message`), `detail` остаётся в логах |

Внешний клиент получает тот же набор проверок, что и ваш агент: нельзя вызвать то, чего нет в `tools`, нельзя обойти шаги, нельзя увидеть внутренности ошибок.

## 6. Resources и prompts (позже)

- **resources** → читать как `context_builder` агента или источник для `Memory`: только чтение, размер ограничен, содержимое недоверенно.
- **prompts** сервера → подключать как `Prompt`-класс с `@params`; вывод проходит те же правила, что обычный промпт.

В первой версии — только **tools** (клиент и сервер).

## 7. Как реализовать транспорт

| Вариант | Плюсы | Минусы |
| --- | --- | --- |
| **A. Использовать MCP-клиент из `ruby_llm`** (в соседнем репозитории уже есть `RubyLLM::MCP`: `url`, `command`, `only`, `except`, `prefix`, таймаут, OAuth) | почти ничего не писать, протокол отлажен | зависимость от `ruby_llm`; его модель одобрений отличается от нашей — берём только транспорт и `tools/list`/`tools/call` |
| **B. Официальный Ruby SDK для MCP** (гем `mcp`; перед выбором проверить актуальность и покрытие транспортов) | стандарт, есть и клиент, и сервер | нужен обзор API, ещё одна зависимость |
| **C. Свой минимальный JSON-RPC** (stdio + HTTP, только `initialize`, `tools/list`, `tools/call`) | ноль зависимостей, полный контроль | поддерживать протокол самим |

Предложение: тонкий слой `ActiveHarness::MCP::Transport` с тремя методами (`start`, `request(method, params)`, `close`) и **необязательной** зависимостью (`require` внутри, как у `concurrent-ruby`): сначала адаптер **A** (быстрее всего проверить идею), стабильный интерфейс оставить за ActiveHarness.

## 8. Как это ложится в проект

```
app/ai/
├── mcp/        # GithubMcp (клиент), WorkspaceServer (сервер)
├── tools/      # свои Tool
└── agents/     # tools LsTool, *GithubMcp.tools
```

- Используются существующие `Tool`, `Agent`, хуки, `stop_if`, лимиты `max_tool_calls` и трассировка (`call.full_name` будет `github::create_issue`).
- Новая сущность одна — `ActiveHarness::MCP` (клиент) и `ActiveHarness::MCP::Server`; всё остальное переиспользуется.

## 9. План

1. Транспорт + `tools/list` / `tools/call` (адаптер к ruby_llm или свой), сборка `Tool`-классов из схемы.
2. DSL клиента: `url` / `command`, `only`, `tool_scope`, `timeout`, `bearer_token`, шаги и хуки поверх.
3. Сервер: `Tool` → MCP, stdio, затем Rack, аутентификация.
4. Тесты на скриптовом MCP-сервере: `only`, отказ шага, `isError`, таймаут, обрезка ответа.
5. Resources / prompts — после первого релиза.

## 10. Открытые вопросы

1. Какой транспорт берём первым: адаптер к `ruby_llm` (быстро) или сразу свой слой?
2. Имена тулов с сервера могут содержать недопустимые символы — нормализуем (`create-issue` → `create_issue`) и храним оригинал для вызова?
3. Схемы `inputSchema` сложнее плоского списка параметров (вложенные объекты, `oneOf`): поддерживаем в `Tool.schema` или принимаем готовый JSON Schema как есть?
4. Динамический каталог: читать `tools/list` один раз при загрузке класса или на каждый запуск агента (тулы сервера могут меняться)?
5. Аннотации (`readOnlyHint`) — только показывать в трассе или дать правилу `only` разделять чтение и запись?
6. Сервер: один общий `context` на соединение или `context` на каждый вызов (токен → пользователь)?
