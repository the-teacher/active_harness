# Changelog

## Unreleased

- Transcription model chain entries (`use`/`fallback`) accept `prompt:` (and the already-supported `temperature:` is now forwarded too), sent by `Providers::Audio::OpenAI` as the `prompt`/`temperature` form fields — a vocabulary/context hint for `whisper-1` and `gpt-4o-transcribe`/`gpt-4o-mini-transcribe` (not supported by `gpt-4o-transcribe-diarize`). OpenRouter's transcription provider still ignores both; use `provider_options:` there.

## v0.3.9 — 2026-10-22 — Tools and Agents (first iteration)

- **`ActiveHarness::Tool`** — a controlled action behind named, ordered steps (checks and transforms) with default deny. `tool_scope` and `tool_name` (both required and explicit; full name `scope::name`, wire name `scope__name`), `description`, `param` (typed, `required:`, `enum:`), `step`, `perform`, `deny!`, `unknown_outcome!`, hooks (`before_step`/`after_step`/`before_perform`/`after_perform`, per-step form). `Tool.call(input:, context:)` returns a `ToolResult` (`:ok | :denied | :error`, per-step trace, `outcome_unknown`); expected failures never raise. The model sees only the safe `deny!` message; internals go to `detail`. `Tool::PathPolicy` (`safe_path!`: symlinks, `..`, prefix check). `Tool.to_schema` builds the provider-neutral function schema (wire name `scope__name`). See `docs/TOOLS.md`.
- **`ActiveHarness::Agent`** — a tool-calling loop on top of `Request`: `request`/`request :name`, `tools`, `max_turns`/`max_cost`/`max_tool_calls`/`max_tool_errors`/`max_denials`/`max_goal_retries`, `request_for`, `goal`, `setup`/`finalize` (Pipelines), `context_builder`, `loop_guard`, `stop_if`, hooks and `stream:` events with the `:agent` source. Tool failures go back to the model and never stop the run by themselves. `Agent.call` returns the agent (`status`, `stop_reason`, `output`, `usage`, `turns`, `tool_calls`, `trace`, `result`); an agent can be a `Pipeline` step. Stream hooks rescue a new `ActiveHarness::ClientGone` matcher (IOError, plus `ActionController::Live::ClientDisconnected` only when Rails is loaded) — no more `NameError` outside Rails; `Agent` turns a forgotten `#call`/`#perform` (`NotImplementedError`) into a `:failed` run. Goal checks subclass `ActiveHarness::GoalCheck` (only `#call`, which raises `NotImplementedError` until overridden; any object with that `call`, or a block, is still accepted). New structs: `Goal`, `GoalCheckResult`, `AgentState`, `AgentTurn`, `ToolCall`. See `docs/AGENT.md`.
- `Request` accepts `messages:` (neutral `user`/`assistant`/`tool` shape) and `tools:`; `Result` gains `tool_calls` and `message`. `Request.call(input:)` is unchanged. Providers without tool support are skipped by the model chain (`InvalidRequestError`).
- Tool calling in providers: OpenAI-compatible (`openai`, `openrouter`, `groq`, `xai`, `deepseek`, `mistral`, `ollama`, `ollama_cloud`, `hetzner`, `gpustack`; shared `Providers::ToolCalling`) and `anthropic` (`tool_use`/`tool_result` blocks). Streaming is off for calls that carry `tools:`. **Verified with mocked HTTP and a scripted model only — not yet against real APIs.**
- Rails: autoload paths and install generator know `app/ai/agents`, `tools`, `goals`, `concerns`; new generators `active_harness:agent`, `:tool`, `:goal`. `rails g active_harness:install` now creates a small working example in every directory (`FilesAgent`, `LsTool`, `ReadFileTool`, `AnswerPresentGoal`, …) and a `concerns/` set that shows basic tracing extracted out of the examples (`TracingLog`, `RequestTracing`, `TribunalTracing`, `PipelineTracing`, `AgentTracing`, `ToolTracing`); new route `POST ai/files_agent`. `active_harness:install` is idempotent and per-file (never overwrites; adds only missing example files and missing routes; previously it copied a directory's examples only when the directory had no `.rb` files and added the routes on every run). Fixed the controller template: `Request.call` returns the request, so the actions now read `.result`.
- First test suite (`test/`, minitest): `ruby -Ilib -Itest -e 'Dir["test/**/*_test.rb"].each { |f| require "./#{f}" }'`.

## v0.3.8 — 2026-10-03

- `Http::Client` gains a generic `request(method, url, headers:, body:, timeout:)` plus `get`, `put`, `patch` and `delete` (`post` unchanged), and TLS now follows the URL scheme (`http://` works, e.g. local servers) instead of always forcing HTTPS — groundwork for polling/deferred-job APIs. Unsupported methods raise `ArgumentError`.
- `Http::StreamingClient` now checks the HTTP status: a non-2xx response raises the usual provider error (401/403 → `InvalidApiKeyError`, 429 → `RateLimitError`, 503 → `ProviderUnavailableError`, other 5xx → `ServerError`, else `InvalidRequestError`) with the message taken from the error body, instead of silently returning an empty stream. Provider errors raised inside the stream are no longer re-wrapped as `ProviderUnavailableError`.
- Internal: `Http::Client#request` split into private helpers (`build_http`, `build_request`, `with_http_status`); no behavior change.

## v0.3.7 — 2026-10-03

- `provider: :cohere` — Cohere's native v2 Chat API (`https://api.cohere.com/v2/chat`), streaming supported, errors classified by HTTP status. Text chat only: `text` blocks are joined, `thinking` blocks discarded; no tools/citations/rerank/embeddings. Config: `cohere_api_key` (`ENV["COHERE_API_KEY"]`) / `cohere_api_url`. Mocked-only testing, like the rest of this section.
- `Http::Client#post` now returns the same body String as before, but extended with `#http_status` (Integer), so providers can classify errors by HTTP status. Backward compatible — nothing else changes. `Vercel`/`TypeSafe` use it for `{ "detail": ... }` errors (401/403 → `InvalidApiKeyError`, 429 → `RateLimitError`, 5xx → `ServerError`, other → `InvalidRequestError`), falling back to message sniffing only when no status is available. Other providers can adopt it the same way.

## v0.3.6 — 2026-10-03

### New providers (parity with ruby_llm)

- `provider: :ollama_cloud` — hosted Ollama models via `https://ollama.com/v1/chat/completions` (OpenAI-compatible, streaming supported). Config: `ollama_cloud_api_key` (`ENV["OLLAMA_CLOUD_API_KEY"]`) / `ollama_cloud_api_url`. For a local server keep using `:ollama`.
- `provider: :hetzner` — Hetzner Inference (`https://inference.hetzner.com/api/v1/chat/completions`, OpenAI-compatible, streaming supported). Config: `hetzner_api_key` (`ENV["HETZNER_API_KEY"]`) / `hetzner_api_url`.
- `provider: :typesafe` — direct access to Jev (System One) at `https://api.typesafe.ai/v1/systemone`, modelled on ruby_llm's TypeSafe provider. Subclasses `Providers::Vercel`, so `questions:`, `format :json` and usage work identically; model ids `jev-latest` / `jev-preview`. Also understands TypeSafe's own `{ "detail": ... }` error shape, and works with any Jev-compatible server via `typesafe_api_url`. Config: `typesafe_api_key` (`ENV["TYPESAFE_API_KEY"]`) / `typesafe_api_url`. See `docs/JEV.md`.
- Audio transcription: `:deepgram` (`Providers::Audio::Deepgram`, raw audio body + query-string options, e.g. `nova-3`) and `:elevenlabs` (`Providers::Audio::ElevenLabs`, multipart, e.g. `scribe_v1`) added to `Request::TRANSCRIPTION_PROVIDERS`. Both are duration-billed — `result.usage` is `nil`. Config: `deepgram_api_key`/`deepgram_api_url`, `elevenlabs_api_key`/`elevenlabs_api_url`.
- **Testing status:** all of the above were checked against mocked HTTP responses only (success, error mapping, usage) — not yet verified end-to-end with real API keys.
- `Providers::Vercel` internals refactored to expose overridable `provider_name`, `endpoint_url` and `api_key` (used by `TypeSafe`); `:vercel` behavior is unchanged,
- Docs: `docs/common/providers.md`, `docs/common/api_keys.md`, `docs/requests/audio_transcription.md`, `docs/JEV.md` and the install-generator initializer template updated.

## v0.3.5 — 2026-10-03

- Transcription model chain entries (`use`/`fallback`) now also accept `chunking_strategy:`, `known_speaker_names:`, and `known_speaker_references:`, forwarded to `Providers::Audio::OpenAI`'s multipart request (array params sent as repeated `name[]` form fields). This is what OpenAI's real speaker-diarization model, `gpt-4o-transcribe-diarize`, requires: `response_format: "diarized_json"` + `chunking_strategy: "auto"` (mandatory for audio over 30s) returns per-segment `speaker`/`text`/`start`/`end` — unlike OpenRouter, where diarization does not currently work at all (see below). Verified against a real direct-OpenAI call: 10 segments, correct timestamps, `speaker: "A"` populated. Note this model is direct-`:openai` only (25MB file size cap, not available via `:openrouter`), and `whisper-1`/`gpt-4o-transcribe`/`gpt-4o-mini-transcribe` are all retiring ~2026-06 in favor of it per OpenAI's own docs.
- Transcription model chain entries (`use`/`fallback` under `transcribe true`) now accept `response_format:` and `timestamp_granularities:`, forwarded to `Providers::Audio::OpenRouter`. `response_format: "verbose_json"` returns the full structured response (language, duration, per-segment `start`/`end`/`text`, and word-level entries when `timestamp_granularities: ["word"]` is requested) as `result.processed` on a `format :json` request, instead of just the flat transcript text. Also added `provider_options:`, passed through as-is to the request body's `provider.options` — this is OpenRouter's mechanism for provider-specific features such as speaker diarization (e.g. `{ deepgram: { diarize: true } }`). Verified against real OpenRouter calls: `verbose_json` + segment timestamps work correctly; diarization itself does not currently work through OpenRouter for either provider its own docs cite as an example (`azure` via `microsoft/mai-transcribe-2`, `deepgram` via `deepgram/nova-3`) — both return the same "does not support large audio inputs" 400 even on a small (17.7MB) file, so this looks like a broken/unwired route on OpenRouter's side rather than a size limit.
- `Result#attempts` (surfaced in `Errors::AllModelsFailed`'s message) now includes `error_metadata:` alongside the existing `error_code:` — providers like `Providers::Audio::OpenRouter` already captured `metadata` from the upstream error response but it was being dropped before reaching the attempts summary, making some failures (e.g. a bare `"Provider returned 400"` from a specific transcription model) harder to diagnose than necessary.

## v0.3.4 — 2026-09-25

- Release housekeeping only, no code changes: changelog entries for `v0.3.2`/`v0.3.3` were consolidated and dated (previously a single `Unreleased` block).

## v0.3.3 — 2026-09-25

- `questions:` (Vercel/Jev provider) now also accepts a `Proc`, resolved via `instance_exec` with no arguments — same convention as `system_prompt` — so the question set can be built per call (e.g. from `params:`) instead of only as a static Hash on the class. Plain Hash usage is unaffected. See `docs/JEV.md#passing-questions-dynamically-per-call`.

## v0.3.2 — 2026-09-25

- Docs only, no code changes: added a Jev/TypeSafe AI evaluation feature section to `README.md` (with a link to `docs/JEV.md`), and a "Naming note" callout near the top explaining the `v0.3.0` `Agent` → `Request` rename.

## v0.3.1 — 2026-09-25

### New: Vercel AI Gateway provider — Jev / TypeSafe AI evaluation models

New `provider: :vercel` for Jev, TypeSafe AI's "System One" evaluation model, reached through Vercel AI Gateway:

```ruby
class ModerationRequest < ActiveHarness::Request
  format :json

  model do
    use provider: :vercel, model: "typesafe-ai/jev", questions: {
      harmful: { type: "noul", instructions: "Does this contain hate speech, threats, or dangerous content?" }
    }
  end
end
```

- Jev is fundamentally unlike every other provider here: it doesn't take free-form chat messages and doesn't return free text. It evaluates a single `state` string against typed `questions` (`noul` = 0..1 probability, `choice` = pick one named option, `score` = position on an ordered scale) and returns typed answers, not prose.
- New `questions:` option on `use`/`fallback` in the model-chain DSL (`ModelConfig#use`, `lib/active_harness/request/models.rb`) — accepts a Hash already in the API's own shape, one entry per named question. Omit it and the provider falls back to a single default `noul` question built from the system prompt (`instructions`) and `@input` (`state`) — the simplest case, since `noul` is the only question type that needs no `criteria`.
- With `format :json`, `result.processed` is the raw `answers` object as a parsed Ruby Hash — no interpretation of `choice`/`score`/probabilities happens inside the gem.
- New `Providers::Vercel` (`lib/active_harness/providers/vercel.rb`), config via `vercel_api_key`/`vercel_api_url` (`ENV["VERCEL_API_KEY"]` by default). Handles two distinct error shapes seen in practice: flat TypeSafe request-validation errors and nested, OpenAI-style Gateway/billing errors (e.g. no payment method on file).
- Does not support token streaming (raises `InvalidRequestError` if `stream:` is used) or structured (non-string) `state` — `state` is always the last user message's string content.
- See [`docs/JEV.md`](docs/JEV.md) for the full request/response schema, real fields observed in practice but missing from Vercel's own docs (`confidence`, `legend`), and use-case examples (ticket triage, refund detection, tool-call risk gating, content moderation).

---

## v0.3.0 — 2026-09-25

### Breaking: `Agent` renamed to `Request` across the whole gem

`ActiveHarness::Agent` — the single resilient LLM call (model chain, fallback, retry policy, hooks, streaming, output parsing) — has been renamed to `ActiveHarness::Request`. This is a deliberate, gem-wide terminology change, not a cosmetic one: the name `Agent` is being reserved for a _future_, different abstraction — an entity that uses a model to decide and take actions — which does not exist yet in this gem. Today's class has never had any notion of tool use or autonomous action; `Request` describes what it actually does.

This is a **breaking change with no backward-compatible alias**. There is no `ActiveHarness::Agent = ActiveHarness::Request` shim — code depending on the old name must be updated.

What moved, in brief:

- `ActiveHarness::Agent` → `ActiveHarness::Request` (`lib/active_harness/agent.rb` → `lib/active_harness/request.rb`, `lib/active_harness/agent/` → `lib/active_harness/request/`)
- `Tribunal`'s `agents`/`agents:`/`agent_execution_times` DSL and `:before_agent`/`:after_agent`/`:agent_error` hooks → `requests`/`requests:`/`request_execution_times` and `:before_request`/`:after_request`/`:request_error`
- `Errors::AllAgentsFailed` → `Errors::AllRequestsFailed` (`Errors::AllModelsFailed` is unrelated and unchanged)
- `Pipeline`'s `on_agent_event` → `on_request_event`, and the `:agent` stream source symbol → `:request`
- Generator `active_harness:agent` → `active_harness:request`; `app/ai/agents/` → `app/ai/requests/`
- `docs/agents/` → `docs/requests/`, `docs/AGENTS.md` → `docs/REQUESTS.md`

See the bullet list above for what moved; check `git log` around this release for the full file-by-file diff if needed.

---

## v0.2.42 — 2026-07-20

### New: native OpenAI provider for audio transcription

`transcribe true` agents can now use `provider: :openai` directly, alongside the existing `:openrouter` support:

```ruby
class TranscriptionAgent < ActiveHarness::Agent
  transcribe true

  model do
    use      provider: :openai,     model: "whisper-1"
    fallback provider: :openrouter, model: "deepgram/nova-3"
  end
end
```

- New `Providers::Audio::OpenAI` (`lib/active_harness/providers/audio/openai.rb`), registered in `Agent::TRANSCRIPTION_PROVIDERS`.
- OpenAI's native transcription endpoint is **multipart/form-data only** — no base64/JSON mode like OpenRouter's. The multipart body is hand-built (no new gem dependency) and was validated byte-for-byte against Rack's own multipart parser before any live testing.
- Accepted file extensions differ per provider: `:openai` only takes `.mp3`/`.mp4`/`.mpeg`/`.mpga`/`.m4a`/`.wav`/`.webm` (no `.flac`/`.ogg`/`.aac`); an unsupported extension raises `InvalidRequestError` before any network call — retryable, so the chain falls through to the next model.
- Unlike OpenRouter, OpenAI's response never includes a direct dollar cost. `whisper-1` reports duration-based usage (`{type: "duration", seconds:}`) with no token counts at all — `result.usage` is `nil` for it. `gpt-4o-transcribe`/`gpt-4o-mini-transcribe` report token-based usage, which is mapped to `result.usage.tokens`, but `result.usage.cost` is still `nil` unless the `Pricing` registry has a token rate for that model.
- `system_prompt` still has no effect on transcription agents on either provider (documented as a known gap — OpenAI's endpoint does have a real `prompt` bias parameter that isn't wired up yet).
- Verified end-to-end with a real (billed) API key: `whisper-1` (duration-billed, `usage: nil` as expected) and `gpt-4o-mini-transcribe` (token-billed, `usage.tokens` populated, `usage.cost: nil` as expected) both transcribed real audio correctly. Error paths were verified against real OpenAI responses too — invalid key → `InvalidApiKeyError`, no billing configured → `InvalidRequestError` (`insufficient_quota`).
- `docs/agents/audio_transcription.md` updated with a per-provider comparison table and the verification notes above.

---

## v0.2.41 — 2026-07-20

### New: audio transcription agents

Agents can now transcribe audio natively via OpenRouter's speech-to-text endpoint — no `custom_llm_backend`/RubyLLM required:

```ruby
class TranscriptionAgent < ActiveHarness::Agent
  transcribe true

  model do
    use      provider: :openrouter, model: "openai/whisper-1"
    fallback provider: :openrouter, model: "deepgram/nova-3"
  end
end

result = TranscriptionAgent.call(input: "/path/to/recording.mp3")
result.output # => "Hello, this is a test recording."
```

- `transcribe true` / `language "en"` class DSL (`lib/active_harness/agent/transcription.rb`), mirroring the existing `image true` pattern.
- `@input` is a path to a local audio file, not free text — the format (`.mp3`/`.wav`/`.flac`/`.m4a`/`.ogg`/`.webm`/`.aac`) is auto-detected from the extension, and `normalize_input` is automatically skipped since a path shouldn't have its whitespace collapsed.
- Only `:openrouter` is supported for now (`Agent::TRANSCRIPTION_PROVIDERS`); models are validated against the `Pricing` registry's `"transcription"` category, same validation pattern as image generation.
- `system_prompt` has no effect here — OpenRouter's transcription endpoint accepts a `prompt` field for OpenAI-SDK compatibility but silently ignores it, unlike image generation where `system_prompt` is prepended to the prompt.
- Synchronous call, no job id/polling — but upstream providers time out around 60s per request, so long recordings need to be split by the caller before transcribing.
- Cost tracking uses the provider's own reported `usage.cost` directly (most transcription models are priced by duration, not tokens, so `result.usage.tokens` is typically all zeros while `result.usage.cost.total` is still accurate).
- New `docs/agents/audio_transcription.md`, including a documented caveat: some models (observed with `google/chirp-3`) can return an empty `text` and `cost: 0` instead of an error when they don't detect speech — treat that as "no speech detected," not a failure.

---

## v0.2.40 — 2026-07-19

### Image generation agents now respect `system_prompt`

Previously, `system_prompt` on an `image true` agent was resolved but silently discarded — only `@input` was sent as the image prompt. It is now prepended to `@input` (joined by a blank line) to form the final prompt, so a base style/format guidance can be layered under the user's specific request:

```ruby
class ImageAgent < ActiveHarness::Agent
  image true
  system_prompt "Watercolor style, soft pastel colors, no text overlays."

  model do
    use provider: :openrouter, model: "openai/gpt-5-image-mini"
  end
end

ImageAgent.call(input: "A fox in a snowy forest")
# prompt sent to provider:
#   "Watercolor style, soft pastel colors, no text overlays.
#
#   A fox in a snowy forest"
```

`system_prompt` accepts a String, a Prompt class, or a lambda here too — same as text agents. Agents without a `system_prompt` are unaffected — `@input` is still sent as-is.

### New: Image Generation docs

Added `docs/agents/image_generation.md` — the `image true`/`size` DSL, supported providers (`:openai`, `:openrouter`), per-model `size:`/`quality:` overrides, model validation against the Pricing registry, error mapping, and usage/cost caveats. This capability existed since earlier versions but was previously undocumented.

### Documentation accuracy pass

A full audit of `docs/` against the current source turned up and fixed roughly twenty stale or incorrect references, including:

- `docs/agents/pricing.md` — corrected cache TTL (72h, not 24h) and cache file path, removed a nonexistent bundled-fallback-file claim and a nonexistent public `Pricing.update` method
- `docs/PIPELINES.md`, `docs/NESTED_PIPLINES.md`, `docs/pipelines/pipeline_hooks.md`, `docs/agents/execution_time.md`, `lib/active_harness/pipeline/README.md` — replaced remaining `pipeline.step_results` references (removed in v0.2.39, see below) with the `pipeline.steps` enumerator
- `docs/agents/examples/014_guards_and_validation.md` — rewritten; it described a `guard`/`ActiveHarness::GuardError` DSL that never existed in the gem, replaced with real `before_call`/`raise` hook usage
- Corrected several examples' access to `Result#usage`/`#attempts` fields, a broken `result.verdict` reference in a Pipeline `stop_if` example, and a handful of dead cross-links
- `docs/common/activeharness_and_rubyllm.md` — corrected the comparison table, which claimed ActiveHarness had no image generation support
- Removed `docs/images/README.md`, a stale duplicate of the pre-restructure root `README.md` left behind after images moved into their own folder

---

## v0.2.39 — 2026-06-15

### Pipeline: lambda steps, `executors` accessor, `steps` iterator, unified `call` interface

#### Lambda steps

A step can now be a plain Ruby lambda instead of an agent class. The lambda must return an `ActiveHarness::Result`:

```ruby
step :normalize, ->(input) {
  clean = input.strip.gsub(/\s+/, " ")
  ActiveHarness::Result.new(output: clean, processed: clean)
}
```

Declare `context:` and/or `params:` in the signature to receive pipeline context and params:

```ruby
step :enrich, ->(input, context:, params:) {
  prefix = context[:user_name] || params[:prefix] || ""
  ActiveHarness::Result.new(output: "#{prefix}: #{input}", processed: "#{prefix}: #{input}")
}
```

Lambda steps support `stop_if` via the block form:

```ruby
step :length_guard do
  use ->(input) {
    ActiveHarness::Result.new(output: input, processed: { "too_long" => input.length > 500 })
  }
  stop_if ->(result) { result.processed["too_long"] == true }
end
```

Lambda steps have no model chain, no retry logic, and no hooks. They run synchronously.

#### `pipeline.executors` — pre-call configuration

All non-lambda executor instances (agents, tribunals, nested pipelines) are now created at `Pipeline.new` — before `call` runs. This lets you reconfigure them per-request:

```ruby
pipeline = SupportPipeline.new(input: "...")
pipeline.executors[:translate].models.prepend(provider: :openai, model: "gpt-4.1-mini")
pipeline.executors[:respond].params = { tone: "formal" }
pipeline.call
```

#### `pipeline.steps` iterator — replaces `step_results`

`pipeline.step_results` (hash) is replaced by `pipeline.steps` (enumerator). Each iteration yields `(name, executor, result)`:

```ruby
pipeline.steps { |name, executor, result| puts "#{name}: #{result.output}" }

# Enumerator form
pipeline.steps.map { |name, executor, result| [name, result.output] }
```

Steps that did not run (pipeline stopped before reaching them) are skipped automatically.

**Breaking change:** `pipeline.step_results` is removed. Use `pipeline.steps { |name, executor, result| }` or `pipeline.steps.to_a`.

#### Unified `call` interface

`Pipeline#call` and `Tribunal#call` now accept `(input = nil, token: nil, stream: nil)`, matching the `Agent#call` interface. This makes all three abstractions interchangeable as pipeline executors.

---

## v0.2.38 — 2026-06-15

### Cost lookup extracted to `agent/cost.rb` with extensible provider table

`lookup_model_cost` moved from `agent.rb` to `agent/cost.rb` and refactored to a three-tier fallback:

1. `provider_cost` in the API response (handled upstream in `build_usage`)
2. Provider-specific source from `PROVIDER_PRICING_SOURCES` (e.g. `Pricing::OpenRouter` for `:openrouter`)
3. `Pricing::ModelsDev` general fallback

```ruby
PROVIDER_PRICING_SOURCES = {
  openrouter: Pricing::OpenRouter
}.freeze
```

To add pricing support for a new provider, add an entry to `PROVIDER_PRICING_SOURCES` — no other changes required.

---

## v0.2.37 — 2026-06-14

### Pricing extracted to `active_harness_pricing` gem

`ActiveHarness::Pricing` and its two data sources (`ModelsDev`, `OpenRouter`) moved to a standalone gem [`active_harness_pricing`](https://github.com/the-teacher/active_harness). `active_harness` now declares it as a required dependency.

- `lib/active_harness/pricing.rb` and `lib/active_harness/pricing/` removed from this repo
- `require "active_harness_pricing"` replaces the three `require_relative` calls in `active_harness.rb`
- `spec.add_dependency "active_harness_pricing"` added to gemspec
- Namespace `ActiveHarness::Pricing` is unchanged — no call-site changes required

---

## v0.2.36 — 2026-06-14

### Unified streaming interface — `streams:` hash replaced by `token:` and `stream:`

The four-key `streams: { token:, agent:, tribunal:, pipeline: }` hash is removed in favour of two flat keyword params:

| Param     | Signature                     | Purpose                                                                             |
| --------- | ----------------------------- | ----------------------------------------------------------------------------------- |
| `token:`  | `->(chunk) {}`                | Raw token-by-token streaming from the LLM provider. Controls HTTP streaming mode.   |
| `stream:` | `->(source, event, *args) {}` | Lifecycle events from any layer. `source` is `:agent`, `:tribunal`, or `:pipeline`. |

All three abstractions — `Agent`, `Tribunal`, `Pipeline` — now accept `token:` and `stream:` as top-level keyword arguments. The `stream:` lambda flows automatically through the entire chain: Pipeline → Tribunal → Agent. Each layer prefixes its events with the appropriate source symbol, so a single lambda handles all event types at the call site:

```ruby
SupportPipeline.new(
  input:  input,
  stream: ->(source, event, *args) {
    case source
    when :pipeline then handle_pipeline_event(event, args)
    when :tribunal then handle_tribunal_event(event, args)
    when :agent    then handle_agent_event(event, args)
    end
  }
)
```

Adding new entity types in the future only requires a new `when` branch — the interface stays the same.

**Breaking changes:**

- `Agent.call(..., streams: { token: t, agent: s })` → `Agent.call(..., token: t, stream: s)`
- `Tribunal.new(..., streams: { token: t, agent: s, tribunal: s })` → `Tribunal.new(..., token: t, stream: s)`
- `Pipeline.new(..., streams: { token: t, agent: s, tribunal: s, pipeline: s })` → `Pipeline.new(..., token: t, stream: s)`
- `Agent#token_stream` / `Agent#event_stream` → `Agent#token` / `Agent#stream`
- `Tribunal#token_stream` / `Tribunal#agent_event_stream` / `Tribunal#tribunal_event_stream` → `Tribunal#token` / `Tribunal#stream`
- Lifecycle hooks inside agent/tribunal subclasses that called `@event_stream&.call(event, *args)` or `@tribunal_event_stream&.call(event, *args)` must now call `@stream&.call(:agent, event, *args)` or `@stream&.call(:tribunal, event, *args)` respectively
- The class-level Pipeline DSL (`on_agent_event`, `on_tribunal_event`, `on_pipeline_event`) is unchanged — only the runtime-passed parameter changed

**Internal:** `Agent#fire` now calls `@stream&.call(:agent, event, *args)`; `Tribunal#fire` calls `@stream&.call(:tribunal, event, *args)`; `Pipeline#fire` calls `@stream&.call(:pipeline, event, step_name, data)`. `Pipeline#merge_stream` updated to dispatch class-level handlers by source.

---

## v0.2.35 — 2026-06-13

### `Pricing::OpenRouter` — complete rewrite (all modalities)

Previously only fetched `?output_modalities=image` models. Now fetches all 7 modality endpoints and merges results by model id:

- `GET /api/v1/models` (base, ~337 text models)
- `GET /api/v1/models?output_modalities=image` (~32 image-gen models, 25 unique)
- `GET /api/v1/models?output_modalities=embeddings` (~26 models, all unique)
- `GET /api/v1/models?output_modalities=speech` (~9 TTS models)
- `GET /api/v1/models?output_modalities=transcription` (~10 STT models)
- `GET /api/v1/models?output_modalities=video` (~14 models, $0 pricing in API)
- `GET /api/v1/models?output_modalities=rerank` (~4 models, $0 pricing in API)

Merge strategy: models seen in multiple endpoints are deduplicated by id; pricing fields are merged (non-zero value wins); `input_modalities` and `output_modalities` are unioned. Image-output models are further enriched via `GET /api/v1/models/{id}/endpoints` to get the accurate `image_output` rate.

- **Transcription pricing detection** — OpenRouter stores the audio cost in the `prompt` field with two different units depending on the model: values `< 0.0001` are per-audio-token (e.g. `gpt-4o-transcribe` at $2.5/M tokens) and converted with `× 1_000_000`; values `≥ 0.0001` are per-minute (e.g. Whisper at $0.006/min) and stored as raw USD.
- **Zero-priced models included** — rerank and video models have `pricing: {prompt: "0", completion: "0"}` in the API; previously they were filtered out; now only models with missing `id` or `name` are skipped.
- **Cache file renamed** — `pricing_openrouter.json` → `openrouter_pricing.json`

### `Pricing::ModelPrice` — extended modality-specific pricing fields

Five new fields added to the `ModelPrice` struct (all `keyword_init:`):

| field                      | unit                  | notes                                 |
| -------------------------- | --------------------- | ------------------------------------- |
| `image_input_per_million`  | USD / 1M image tokens | vision models (maps from `p[:image]`) |
| `image_output_per_million` | USD / 1M image tokens | imggen models (from `/endpoints`)     |
| `audio_input_per_million`  | USD / 1M or per-min   | audio/transcription input             |
| `audio_output_per_million` | USD / 1M audio tokens | TTS models (from `/endpoints`)        |
| `web_search_per_request`   | USD flat              | per web-search call                   |

`categories` method updated:

- `"speech"` — `output_modalities.include?("speech")`
- `"transcription"` — `output_modalities.include?("transcription")`
- `"rerank"` — `output_modalities.include?("rerank")`
- `"embed"` — `output_modalities.include?("embeddings")` (was name-matching before, now modality-based)
- `"audio"` — now only from `input_modalities` (removed the `output_modalities` side that conflated audio-input and TTS)

### `Pricing::ModelsDev` — 3-day in-memory cache

- `CACHE_TTL = 86_400` (24h file TTL) → `MEMORY_TTL = 3 * 86_400` (72h, applies to both file and memory)
- Three-tier freshness: `memory_fresh?` → `file_fresh?` → network fetch; no network hit while in-memory registry is fresh
- `preload!` class method — forces a network fetch and loads result into memory; network failures are silently rescued; called by `Pricing.preload!` at Rails startup
- `reload!` now also nils `@loaded_at` so next access re-reads from file/network
- Cache file renamed: `pricing_models_dev.json` → `models_dev_pricing.json`

### `Pricing.preload!` facade method

New `Pricing.preload!` method calls `ModelsDev.preload!` and `OpenRouter.preload!` in sequence. Network failures from either source are silently rescued — the other source still loads.

### `Railtie` — pricing preloaded at Rails startup

```ruby
config.after_initialize do
  ActiveHarness::Pricing.preload!
end
```

Runs after all initializers, before the first request. In Puma with `preload!` the fetch happens in the master process and workers inherit the in-memory registry via copy-on-write.

---

## v0.2.34 — 2026-06-13

- **Image generation support** — new `image true` / `size "1024x1024"` class-level DSL on `Agent`; when set, the model chain is routed through `IMAGE_PROVIDERS` instead of the standard text provider table
- **`Providers::Images::OpenAI`** (`lib/active_harness/providers/images/openai.rb`) — calls `/v1/images/generations`; accepts `model:`, `prompt:`, `size:`, `quality:`; returns `b64_json`; defaults to `"1024x1024"` (compatible with dall-e-3 and gpt-image models)
- **`Providers::Images::OpenRouter`** (`lib/active_harness/providers/images/openrouter.rb`) — uses the chat completions endpoint with `modalities: ["image", "text"]`; builds `messages` internally from the `prompt:` string
- **`agent/image.rb`** — model validation at call time: each model in the chain is checked against `Pricing.find(model_id).categories`; raises `ArgumentError` if the model does not include `"imggen"` in its output modalities; unknown models (not in registry) pass silently
- **`Pricing::ModelsDev`** (`lib/active_harness/pricing/models_dev.rb`) — models.dev implementation extracted from `pricing.rb` into its own module; cache file renamed to `pricing_models_dev.json`; serves as the general fallback source
- **`Pricing::OpenRouter`** (`lib/active_harness/pricing/openrouter.rb`) — new pricing source specific to OpenRouter; fetches image models via `GET /api/v1/models?output_modalities=image`, then enriches each with `image_output` rate from `/api/v1/models/{id}/endpoints`; cache file `pricing_openrouter.json`; `image_output` rate is used as `output_per_million` for image-output models
- **`pricing.rb` rewritten as facade** — now only defines shared types (`ModelPrice`, `ProvidersProxy`) and delegates `Pricing.find` / `Pricing.all` / etc. to `ModelsDev`
- **`provider_cost` from response** — `Providers::Base#extract_usage_openai` extracts `usage["cost"]` when present (returned by OpenRouter for image calls); `Agent#build_usage` uses it as exact cost, bypassing token-rate calculation; `lookup_model_cost` now checks `Pricing::OpenRouter` first for `:openrouter` provider before falling back to `Pricing::ModelsDev`
- **Bundled `data/models.json` removed** — 1.4 MB snapshot deleted; `Pricing::ModelsDev` returns `nil` / `[]` when cache is absent and network is unavailable rather than serving stale bundled data

---

## v0.2.33 — 2026-06-12

- **`Core::HookRunner#run_hooks`** — minor readability fix: condition inverted from `args.any?` to `args.empty?` (same behaviour, clearer branch ordering)

---

## v0.2.32 — 2026-06-12

- **`Costs` → `Pricing`** — module renamed from `ActiveHarness::Costs` to `ActiveHarness::Pricing`; file `lib/active_harness/costs.rb` renamed to `pricing.rb`; all internal references updated
- **`docs/agents/costs.md` → `pricing.md`** — doc file renamed to match the new module name

---

## v0.2.31 — 2026-06-12

- **`Result` struct restructured** — flat fields (`provider`, `model` string, `temperature`, `context_window`, `cost`) replaced with nested value objects:
  - `ModelInfo` — `.name`, `.provider`, `.temperature`, `.context_window`, `.pricing` (`ModelPricing` or nil); `result.model` now returns this struct
  - `ModelPricing` — `.input`, `.output` per-token rates in USD
  - `TokenCounts` — `.input`, `.output`, `.total`; `result.usage.tokens`
  - `CostBreakdown` — `.input`, `.output`, `.total` in USD; `result.usage.cost`
  - `UsageInfo` — `.tokens` + `.cost`; `result.usage` now returns this struct
- **`Agent#build_model_info` / `#build_usage`** — extracted as private methods; `calculate_cost` signature changed from `(model_id, usage)` to `(pricing, tokens)` to work with the new structs
- **`@context_window` removed from `Agent` attrs** — no longer set in `initialize` or exposed as `attr_reader`; computed lazily via `context_window_for_prompt` only when injecting state into a prompt class instance

---

## v0.2.30 — 2026-06-11

- **`Pipeline#result`** — new method that wraps pipeline outcome into a `Result` struct (`input`, `output`, `processed`, `execution_time`); `processed` carries `{ "stopped" => bool, "stopped_at" => step_name_or_nil }`; lets a pipeline be used as a step inside another pipeline with the same duck-type interface as `Agent` and `Tribunal`
- **`Pipeline::Step#transform` DSL** — new block-form DSL inside a step definition; the block receives the `Result` and must return the new payload value; enables custom extraction when the raw `result.output` is not what should flow downstream (e.g. nested pipeline steps, struct fields)
- **`Step#transform?` updated** — now returns `true` when an explicit `transform` block is defined, regardless of whether `stop_if` is also set; legacy default (`!tribunal? && @stop_if.nil?`) still applies when no block is given
- **`Step#extract_payload`** — new private helper; calls the user's `transform` block when present, otherwise falls back to `result.output`; replaces the inline `result.output` assignment in `Pipeline#call`
- **`execute_step` forwards `pipeline:` stream** — nested pipeline instances now receive the outer pipeline's `@pipeline_event_stream`; inner pipeline step events (`:before_step`, `:after_step`, `:stopped`, `:complete`) propagate to SSE controllers and other stream consumers transparently

---

## v0.2.29 — 2026-06-10

- **`Memory` direct instantiation blocked** — `Memory.new(...)` now raises `NotImplementedError` when called directly; users must instantiate one of the concrete subclasses: `Memory::JsonFile`, `Memory::Postgresql`, or `Memory::Sqlite`
- **Documentation** — `docs/MEMORY.md` added: covers `Memory::JsonFile` with all options, custom memory subclass pattern, managing memory via agent callbacks, `AgentMemory` concern, three injection patterns (input prepend, system prompt hook, prompt class), `to_messages` filters, API reference, namespace isolation, pipeline sharing, and PostgreSQL / SQLite backend setup; each backend section includes a custom subclass example

---

## v0.2.28 — 2026-06-09

- **`Result#context_window`** — new field on `Result`; populated from `ActiveHarness::Pricing` after each successful call using the model that actually ran (primary or fallback); `nil` if the model is not in the registry
- **`Agent#context_window`** — new `attr_reader`; set at initialization time from the first model in the list via `Pricing`; available in all hook blocks as `@context_window`; injected into prompt class instances alongside `@input`, `@memory`, etc.
- **`Memory#to_messages(token_budget:)`** — new optional parameter; trims turns oldest-first using a `chars / 4` token estimate until the budget is satisfied; composable with existing `filter:`, `since:`, and `depth:` options
- **`MemoryPrompt` updated** — automatically passes `token_budget: context_window * 0.25` to `to_messages` when `@context_window` is present; falls back to no limit when context window is unknown

---

## v0.2.27 — 2026-06-09

- **`memory:` as a first-class parameter** — `Agent.call`, `Agent.new`, and `Tribunal.new` now accept `memory: nil` alongside `input:`, `context:`, `params:`, `streams:`; stored as `@memory` / `attr_accessor :memory`; passing memory through `context: { memory: mem }` is no longer needed or recommended
- **`inject_agent_state` injects `@memory`** — prompt classes now receive `@memory` directly as an instance variable, just like `@input` and `@context`; reading memory from `@context[:memory]` in prompts is no longer needed
- **`AgentMemory` concern simplified** — `:setup` callback that extracted `@memory` from `@context` removed; `@memory` is set by the constructor before any hook fires
- **Docs updated** — examples `011`, `019`, `020` rewritten to use `memory:` parameter at call sites; concern code updated to remove the setup extraction step

---

## v0.2.26 — 2026-06-09

- **`Result#parsed` renamed to `Result#processed`** — the field that holds the parsed JSON output of an agent is now called `processed`; reflects that the value has been processed/normalized, not just parsed; all internal code, generator templates, and docs updated
- **`Tribunal#result`** — new method that returns a `Result` with `processed: { "verdict" => @verdict }`; tribunals and agents now expose the same interface from the pipeline's point of view
- **`Pipeline#execute_step` unified** — the `if tribunal? / else` branch removed; both agents and tribunals are executed via the same single path: `.call.result`; `tribunal?` check retained only in `Step#transform?` to prevent tribunal steps from updating the payload
- **Pipeline `README.md`** — new file at `lib/active_harness/pipeline/README.md` covering basic usage, step types, payload propagation, stop mechanics, events/hooks, memory, and a design proposal for a universal step interface (duck-type, lambda, Rack-style env, module-based options)

---

## v0.2.25 — 2026-06-09

- **Memory adapter files consolidated** — `adapter/file.rb` removed; `Memory::JsonFile` (convenience class) and `Adapter::JsonFile` (raw adapter, renamed from `Adapter::File`) now live together in `adapter/json_file.rb`; same pattern applied to PostgreSQL and SQLite — each `adapter/*.rb` file defines both the raw adapter and the public `Memory::*` subclass; require chain in `memory.rb` simplified to three lines
- **`ADAPTERS` registry updated** — `:file` key replaced with `:json_file`; default adapter in `Memory#initialize` changed from `:file` to `:json_file`
- **`ActiveHarness::Memory::Postgresql`** — new PostgreSQL-backed memory; `pg` gem is NOT a dependency — install it yourself; adapter lazy-loads `pg` and raises a descriptive `LoadError` if missing; accepts `connection:` (borrow a `PG::Connection`) or `url:`/`host:`/`dbname:`/… (adapter opens and owns the connection); parameterized queries throughout; `storage_size:` + `eviction_percent:` trim oldest rows via subquery DELETE; `namespace:` uses `IS NOT DISTINCT FROM` for NULL-safe comparison
- **`ActiveHarness::Memory::Sqlite`** — new SQLite-backed memory; `sqlite3` gem is NOT a dependency — install it yourself; adapter lazy-loads `sqlite3`; accepts `connection:` (borrow a `SQLite3::Database`) or `database:` path (adapter opens, enables WAL, and owns the connection); `database: ":memory:"` supported for tests; `?` placeholders and `IS` for NULL-safe namespace comparison; meta stored as JSON text (no JSONB)
- **`Memory::Sqlite.create_schema!`** — class method that creates the table and index using `CREATE TABLE IF NOT EXISTS`; accepts a file path or an existing `SQLite3::Database`; covers plain Ruby projects where no migration system exists
- **Rails generators for migrations** — `rails generate active_harness:memory_postgresql` and `rails generate active_harness:memory_sqlite` each create a timestamped migration in `db/migrate/` using the current `ActiveRecord::Migration` version; PostgreSQL migration uses `jsonb` for meta; SQLite migration uses `text`
- **Generator templates updated** — `install` and `memory` generator templates now produce classes that inherit from `Memory::JsonFile` with `file_name:` interface instead of raw `Memory` with `adapter: :file`
- **Docs** — `docs/agents/examples/019_memory_postgresql.md` and `020_memory_sqlite.md` added; cover schema setup, Rails and plain Ruby usage, constructor options, API reference, SQL queries over history, and adapter comparison table

---

## v0.2.24 — 2026-06-09

- **`ActiveHarness::Memory::JsonFile`** — new convenience subclass of `Memory` with a `file_name:` interface; replaces `session_id:` with a path-safe name that may contain slashes (`"users/42/chat"`); final file is always `<storage_path>/<file_name>.json`; path traversal segments (`..`, `.`) and null bytes are rejected with `ArgumentError`; missing directories are created automatically on first write; default `storage_path` is `"storage/ai/memory"`
- **`Memory::JsonFile` — `.json` deduplication** — passing `file_name` with a `.json` suffix (e.g. `"chat.json"`) no longer produces a double extension (`chat.json.json`); the suffix is stripped in `sanitize!` before the session_id is set
- **Example 011 rewritten** — `docs/agents/examples/011_memory_and_history.md` updated to show the recommended concern-based pattern (`AgentMemory` concern with `:setup` / `:before_call` / `:after_call` hooks), full `JsonFile` API reference, file storage layout, and in-memory history pattern without persistence

---

## v0.2.23 — 2026-06-09

- **Memory removed from `Agent`** — `memory:` parameter removed from `Agent.call` and `Agent.new`; `memory=` setter removed; automatic `save_to_memory` and `@memory&.load` on call removed; memory management is now the caller's responsibility
- **`:before_call` fires before `resolve_system_prompt`** — hook order corrected so that `:before_call` blocks run before the system prompt is resolved; hooks can now mutate `@input` / `@context` and have those changes reflected in the system prompt
- **Pipeline class-level event stream DSL** — three new class-level methods: `on_agent_event`, `on_tribunal_event`, `on_pipeline_event`; each accepts a block and accumulates multiple handlers; blocks run via `instance_exec` so pipeline instance variables (`@params`, `@otel_span`, etc.) are accessible
- **`Pipeline#merge_stream`** — private helper that combines a runtime-passed `streams:` lambda with class-level handler blocks; returns `nil` when no handlers exist, preserving the existing no-stream fast path in agents and tribunals
- **Examples** — 18 annotated example docs added under `docs/agents/examples/` (basic agent, fallback chain, hooks, streaming, memory, error handling, custom LLM backend, guards, pipelines, caching, monitoring, testing)

---

## v0.2.22 — 2026-05-29

- **`Core::HookRunner`** — shared hook execution module extracted to `lib/active_harness/core/hooks.rb`; included by `Agent`, `Tribunal`, and `Pipeline`; replaces duplicated `run_hook` logic across all three classes
- **Multiple hooks per event** — hooks are now stored as arrays; registering the same event multiple times (e.g. from a concern and from the class body) accumulates all blocks in order instead of overwriting; `include SomeTracingConcern` + `before(:call) { ... }` in the same class both run
- **`params:` argument** — `Agent`, `Tribunal`, and `Pipeline` now accept `params: {}` alongside `context: {}`; forwarded to inner agents when a tribunal or pipeline resolves its agent chain; accessible as `@params` / `attr_accessor :params`
- **`transform_hook` multi-block chaining** — `:before_verdict` now pipes the result through every registered block in sequence (`reduce`); consistent with the new array-based hook storage
- **`Tribunal#on` instance method** — no longer overwrites class-level hooks; appends to per-instance hook array instead
- **`@hooks` deep-dup on init** — `Tribunal#initialize` clones hooks with `transform_values { Array(v).dup }` so instance-level `on(...)` calls don't mutate the shared class config

---

## v0.2.21 — 2026-05-27

- **`pipeline/hooks.rb`** — hooks DSL extracted from `pipeline.rb` into a dedicated file, consistent with `agent/hooks.rb` and `tribunal/hooks.rb`
  - `VALID_HOOKS`, `VALID_STEP_HOOKS` constants moved to `pipeline/hooks.rb`
  - Class-level DSL (`on`, `before`, `after`, `callback`) moved to `pipeline/hooks.rb`
  - Private instance methods `fire` and `fire_step` moved to `pipeline/hooks.rb`
  - `pipeline.rb` now `require_relative`s `pipeline/hooks` alongside `pipeline/step`

---

## v0.2.20 — 2026-05-27

- **`streams:` hash API** — `Agent`, `Tribunal`, and `Pipeline` now accept a single `streams: {}` hash instead of discrete keyword arguments; keys: `:token` (token stream lambda), `:agent` (agent lifecycle events), `:tribunal` (tribunal lifecycle events), `:pipeline` (pipeline lifecycle events)
  - `Agent.new(streams: { token: ->(t){...}, agent: ->(ev,*a){...} })`
  - `Tribunal.new(streams: { token:, agent:, tribunal: })`
  - `Pipeline.new(streams: { token:, agent:, tribunal:, pipeline: })`
  - All three cascade streams automatically to inner agents/tribunals; no manual wiring needed
  - Old params `stream:`, `token_stream:`, `event_stream:`, `agent_event_stream:`, `tribunal_event_stream:`, `pipeline_event_stream:` removed
- **`Agent#fire`** — new unified internal method replacing `run_hook`; fires the DSL hook **and** the `@event_stream` lambda in one call; rescues `IOError` / `ActionController::Live::ClientDisconnected`
- **`Pipeline#fire`** — replaces `fire_global`; fires the DSL hook **and** `@pipeline_event_stream`; `:stopped` and `:complete` hooks also forward to `@pipeline_event_stream` directly
- **`attr_reader` for stream attrs** — `token_stream`, `event_stream` (Agent), `token_stream`, `agent_event_stream`, `tribunal_event_stream` (Tribunal) are now read-only from outside; `stream` attr removed

---

## v0.2.19 — 2026-05-27

- **`VERSION` auto-sync** — `make up` / `make up/minor` / `make up/major` now automatically update `VERSION` in `lib/active_harness.rb` to match the gemspec; new `sync-version` Make target handles this step

---

## v0.2.18 — 2026-05-27

- **`custom_llm_backend`** — renamed from `ruby_llm_backend`; the DSL now makes it clear that any LLM client can be plugged in, not just `ruby_llm`
- File `agent/ruby_llm_backend.rb` → `agent/custom_llm_backend.rb`; internal methods `attempt_via_ruby_llm` / `ruby_llm_usage` renamed accordingly
- Docs updated: `ruby_llm_integration.md`, `activeharness_and_rubyllm.md`, `providers.md`

---

## v0.2.17 — 2026-05-25

- **Pipeline stream propagation** — `Pipeline.new` / `Pipeline.call` now accept `stream:`, `agent_event_stream:`, `tribunal_event_stream:`, `pipeline_event_stream:`; all four are forwarded automatically to every agent and tribunal step
- **Pipeline hooks via `instance_exec`** — `:stopped`, `:complete`, per-step and global hooks are now called with `instance_exec` so hook blocks can reference pipeline instance variables (`@payload`, `@context`, `@step_results`, …)
- **Tribunal `fire` method** — `run_hook` replaced by `fire` in the call loop; `fire` invokes the DSL hook **and** the external `tribunal_event_stream` lambda in one place; `IOError` / `ActionController::Live::ClientDisconnected` are silently rescued to survive SSE disconnects
- Docs: `docs/pipelines/pipeline_hooks.md`

---

## v0.2.16 — 2026-05-25

- **`normalize_input`** — automatic strip + whitespace collapse on `@input` before every call; enabled by default, disable with `normalize_input false`
- Docs: `docs/agents/normalize_input.md`

---

## v0.2.15 — 2026-05-25

- **Verdict strategies** — `verdict :unanimous` / `verdict :majority, may_fail: N` DSL
- **`tribunal/dsl.rb`** — `agents`, `verdict`, `process` moved to dedicated module
- **`tribunal/processing.rb`** — `compute_verdict`, `apply_strategy`, `check_failure_threshold!` extracted as named private methods
- **`may_fail: N`** — tolerate up to N agent errors before raising `AllAgentsFailed`
- Docs: `docs/tribunals/tribunal_verdict_strategies.md`

---

## v0.2.14 — 2026-05-25

- **Tribunal stream separation** — `stream:` (passed to agents), `agent_event_stream:` (agents' lifecycle), `tribunal_event_stream:` (tribunal's own lifecycle)
- **Tribunal refactor** — `tribunal/hooks.rb`: hooks DSL (`on`, `before`, `after`, `callback`) extracted from main class
- `before_agent` / `after_agent` / `agent_error` hooks now receive agent index as extra argument
- `resolve_agents` propagates `stream:` and `event_stream:` to each instantiated agent
- Docs: `docs/tribunals/tribunal_streaming.md`, `docs/tribunals/tribunal_errors_processing.md`

---

## v0.2.13 — 2026-05-25

- **`result.cost`** — `{ input_cost:, output_cost:, total_cost: }` in USD per request
- **`agent/cost.rb`** — `calculate_cost` private method; `nil` when model or usage is missing
- **`Pricing.load_registry`** — robust loading: falls back to bundled `data/models.json` when cache is absent or corrupted (`JSON::ParserError`)

---

## v0.2.12 — 2026-05-25

- **`ActiveHarness::Pricing`** module — pricing registry for 100+ models
- **`data/models.json`** — bundled pricing data (`input_per_million` / `output_per_million` in USD)
- Docs: `docs/agents/costs.md`

---

## v0.2.11 — 2026-05-24

- **Streaming refactor** — unified `StreamingClient`, all providers share base streaming logic
- Anthropic streaming overhauled, token delta handling normalised across providers
- All providers (OpenAI, Groq, Mistral, Gemini, DeepSeek, Ollama, GPUStack, Perplexity, xAI) use shared base streaming

---

## v0.2.9 — 2026-05-24

- **Streaming token usage** — usage stats available after SSE stream finishes
- Streaming client extracted to `lib/active_harness/http/streaming_client.rb`

---

## v0.2.8 — 2026-05-22

- **`ActiveHarness.configure` block** — global defaults for model, temperature, timeout, retry
- **Retry policy** — exponential back-off with `max_attempts` / `base_delay`; `RETRYABLE_ERRORS` / `STOP_ERRORS` split
- **Custom LLM backend** — `ActiveHarness::Agent::CustomLLMBackend`, plug in any LLM client as the HTTP layer
- **New providers** — Azure OpenAI, AWS Bedrock, Vertex AI, DeepSeek, Mistral, Ollama, GPUStack, Perplexity, xAI
- **Custom provider** — `providers/custom.rb`, bring your own HTTP adapter
- **Rails configuration** — `ActiveHarness::Railtie`, `config/initializers/active_harness.rb`
- Docs: `rails_configuration.md`, `ruby_configuration.md`, `ruby_llm_integration.md`

---

## v0.2.7 — 2026-05-21

- **Token streaming** — `token_stream:` lambda passed to agent / `Agent.call`; live token callbacks
- **Pipeline event hooks** — `before_call`, `after_step`, `after_call`
- **Tribunal event hooks** — `before_call`, `before_agent`, `after_agent`, `agent_error`, `after_call`, `before_verdict`, `after_verdict`
- **`event_stream:`** — lifecycle event lambda for agents (separate from token stream)
- Railtie: auto-loads agents, pipelines, tribunals in Rails apps

---

## v0.2.3 — 2026-05-21

- **Rails generators** — `rails g active_harness:install`, `rails g active_harness:agent NAME`
- **Memory generator** — `rails g active_harness:memory NAME`
- **Pipeline generator** — `rails g active_harness:pipeline NAME`
- Install generator scaffolds full directory structure: agents, pipelines, tribunals, prompts, memory, controller

---

## v0.2.0 — 2026-05-20 (initial release)

- **`ActiveHarness::Agent`** — class-level DSL: `system_prompt`, `model`, `format`, `on` hooks
- **`ActiveHarness::Pipeline`** — sequential agent steps, `before_call` / `after_step` hooks
- **`ActiveHarness::Tribunal`** — parallel agent execution, verdict via `process` block
- **`ActiveHarness::Memory`** — conversation memory with `load` / `record` / `recall`
- **`ActiveHarness::Result`** — `output`, `parsed`, `usage`, `execution_time`, `model`, `attempts`
- Providers: OpenAI, Anthropic, Gemini, Groq, OpenRouter
- Output formats: `:json`, `:text`
- Model fallback chain — try models in order until one succeeds
- Docs: `agent_hooks.md`, `pipeline_hooks.md`, `tribunal_hooks.md`
