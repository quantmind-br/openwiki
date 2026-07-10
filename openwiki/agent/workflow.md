# Agent workflow

The documentation agent is implemented in `src/agent/`. It takes a command (`chat`, `init`, or `update`), gathers repository context, builds prompts, runs a DeepAgents session, and records successful update metadata — but only if the documentation content actually changed.

## Main flow

`src/agent/index.ts` follows this sequence for non-chat runs:

1. Load `~/.openwiki/.env` into `process.env`.
2. (Update only) Check for no-op: if no user message was provided, `getUpdateNoopStatus()` inspects the git HEAD and worktree for meaningful changes since the last recorded update. If none are found, the agent run is skipped entirely.
3. Resolve the provider via `resolveConfiguredProvider()` and ensure the provider's API key and base URL (if required) are configured via `ensureProviderCredentials()` and `ensureProviderBaseUrl()`.
4. Resolve the model ID from CLI input, `OPENWIKI_MODEL_ID`, or the provider's default model.
5. Create a run context from Git state and prior update metadata.
6. Snapshot the current `openwiki/` content hash (before the run).
7. Build the system prompt and user prompt.
8. Create the provider-specific model client (`ChatAnthropic`, `ChatGoogleGenerativeAI`, `ChatOpenRouter`, or the `ChatOpenAICompatible` subclass).
9. Create a DeepAgents `LocalShellBackend` rooted at the repository with a SQLite checkpointer.
10. Stream events back to the CLI using `agent.streamEvents()` with the protocol v3 format.
11. For `init` and `update`, compare the post-run content snapshot to the pre-run snapshot. Write `openwiki/.last-update.json` **only if the content changed**.

Chat runs skip metadata writes entirely.

## Provider-specific model creation

`createModel()` in `src/agent/index.ts` branches by provider:

- **anthropic** / **anthropic-compatible**: `new ChatAnthropic(modelId, { apiKey, maxTokens, anthropicApiUrl? })` — uses `@langchain/anthropic`. When `ANTHROPIC_BASE_URL` (or `ANTHROPIC_COMPATIBLE_BASE_URL`) is set, the resolved alternative base URL is passed as `anthropicApiUrl`. The `maxTokens` parameter is set from `OPENWIKI_MAX_OUTPUT_TOKENS` (default 32,000) to prevent large tool-call arguments from being truncated mid-JSON.
- **openrouter**: `new ChatOpenRouter({ apiKey, baseURL, model, siteName: "OpenWiki" })` — uses the selected OpenRouter model directly. OpenRouter no longer uses fallback routing; the agent uses only the selected model.
- **openai**: `new ChatOpenAI({ apiKey, model, useResponsesApi: true })` — uses OpenAI's Responses API for official OpenAI calls.
- **baseten / fireworks**: `new ChatOpenAICompatible({ apiKey, maxTokens, model, configuration: { baseURL?, fetch } })` — uses the `ChatOpenAICompatible` subclass with tool-call hardening (see below).
- **openai-compatible**: `new ChatOpenAICompatible({ apiKey, maxTokens, model, configuration: { baseURL, fetch }, streamUsage: false })` — forces Chat Completions API (never Responses API), disables `streamUsage` in the request body, and sanitizes each tool-call request to remove the JSON Schema `$schema` meta-key that strict servers reject.
- **google-compatible**: `new ChatGoogleGenerativeAI({ apiKey, model, baseUrl? })` — uses `@langchain/google-genai` with a user-supplied base URL via `GOOGLE_COMPATIBLE_BASE_URL`.

Base URLs are resolved through `resolveProviderBaseUrl()` in `src/constants.ts`, which prefers a provider's alternative base URL environment variable (`baseUrlEnvKey`) over the built-in default before falling back to the SDK's own default endpoint. Providers marked `requiresBaseUrl` are validated at startup by `ensureProviderBaseUrl()`, and credential/URL validation is unified in `ensureProviderCredentials()`.

### Tools and JSON schema sanitization

For all providers routed through `ChatOpenAI` (baseten, fireworks, openai-compatible), the agent uses a `ChatOpenAICompatible` subclass that overrides two behaviors:

1. **Force Chat Completions**: `_useResponsesApi()` always returns `false` so requests stay on the widely supported `/chat/completions` contract.
2. **JSON Schema meta-key stripping**: the `fetch` wrapper calls `sanitizeToolCallRequestInit()` to remove the `$schema` meta-key from tool parameters before sending, because some OpenAI-compatible servers reject it.
3. **Subclass preservation**: `withConfig()` rebuilds the compatible subclass so the overrides survive tool binding (which LangChain routes through `withConfig()`).

### Output token cap

All model providers respect `OPENWIKI_MAX_OUTPUT_TOKENS` (default 32,000, set via `resolveMaxOutputTokens()`). This cap prevents large `write_file` tool-call arguments from being truncated mid-JSON, which LangChain treats as a fatal `ToolInputParsingException`.

Provider retry attempts are resolved through `resolveProviderRetryAttempts()` and passed to the LangChain model client's `maxRetries` option. The value is the number of retries after the first provider request; unset values default to 3 retries.

## Prompting strategy

`src/agent/prompt.ts` encodes the product rules directly into the system prompt. The agent is instructed to:

- inspect the current codebase and write documentation under `openwiki/`,
- use filesystem discovery tools and git history rather than inventing facts,
- keep the initial wiki focused and navigable,
- avoid thin/slim pages — merge stubs into broader pages rather than creating many small directories,
- document the repository for both humans and future agents,
- respect the repository root as the only project in scope,
- avoid reading secrets or `.env` files,
- use git history for init and update runs,
- respect the temporary plan file and update metadata requirements,
- ensure top-level `/AGENTS.md` and/or `/CLAUDE.md` reference the OpenWiki quickstart (inserting or refreshing a standardized section).

The user prompt changes with the command:

- `init` includes the current Git summary and asks for fresh documentation.
- `update` includes last update metadata and a Git change summary.
- `chat` just forwards the user message.

### Local brain open questions

Local brain runs use `~/.openwiki/wiki/open-questions.md` as a compact queue for uncertainty about the user's wiki or core memory model, not as a place to copy unresolved questions from every source document. Good open questions are things that would impair future assistance, such as unclear recurring routines, missing locations, uncertain preferences, ambiguous people/org relationships, or contradictions between sources.

Do not add an open question merely because a Notion spec, meeting note, email thread, or source page contains open product/design questions. Keep those on source pages, `themes.md`, or `commitments.md` unless they are explicitly owned by the user or reveal a gap in the user's memory graph. Group similar questions under one topic key instead of creating many same-project entries.

The file should use three sections:

- `Active`: unresolved questions with `Owner`, `Seen`, `Evidence`, and optional `Notes`.
- `Answered`: previously open questions with `Evidence` linking to the canonical answer or source evidence, plus `Answered`.
- `Stale`: dropped questions with `Why` and `Last seen`.

The agent should read `open-questions.md` at the start of each local-wiki run when it exists, use the run's evidence to answer known questions, and return to the file at the end to add new unresolved questions or move answered ones out of `Active`. Answered entries should link to the answer evidence rather than duplicating an answer summary that can drift.

### Local brain themes

Local brain runs use `themes.md` as a compact trend index, not as a narrative page. Prefer a Markdown table with `Topic key`, `Theme/Signal`, `First seen`, `Last seen`, `Confidence`, `Sources`, `Evidence count`, `Status`, and `Evidence`. If a table is too cramped, use one short fielded entry per theme.

Each theme should have at most 1-2 short sentences of prose. Keep detailed examples, long context, source-specific item lists, and tweet/feed clusters in `sources/<connector>.md`, then link to that evidence from the theme row. Watchlist entries should be especially terse.

### Local brain commitments and logistics

Local brain runs use `commitments.md` for work commitments, follow-ups, approvals, deadlines, and scheduled work items. Entries should include `Owner` when inferable from evidence: `me`, `team`, `other:<name>`, or `unknown`.

Use `personal-logistics.md` for non-work personal items such as appointments, pickups, travel, household tasks, and life-admin deadlines. Personal logistics should not be mixed into `commitments.md` unless they are also work commitments.

## Git evidence and update metadata

`src/agent/utils.ts` is responsible for the repository evidence that the prompt sees:

- current working tree status,
- current HEAD,
- a change window since the last successful update when `.last-update.json` includes a `gitHead` or `updatedAt`,
- the most recent 20 commits with changed files for init runs (or updates without prior metadata),
- a diff summary against HEAD.

On successful init/update runs where content changed, the agent writes JSON metadata with:

- `updatedAt`
- `command`
- `gitHead`
- `model`

That metadata is later used to scope update runs.

### Content snapshot

`createOpenWikiContentSnapshot()` computes a SHA-256 hash of the entire `openwiki/` directory tree (excluding `.last-update.json`). The agent runtime takes a snapshot before and after the run. If they match — meaning the model made no documentation changes — the metadata file is not updated. This prevents scheduled update loops from churning the metadata when the wiki is already current.

## Model errors

The agent runtime uses only the selected provider and model for a run. Transient request failures use the LangChain model client's retry handling, configurable with `OPENWIKI_PROVIDER_RETRY_ATTEMPTS`. If the selected provider/model still fails, OpenWiki surfaces the provider error and stops instead of retrying with another model.

## Why this matters

The agent is not just a generic chat wrapper. It is intentionally constrained so it can:

- write repository-local docs without wandering outside the repo,
- preserve continuity across runs via checkpointing and metadata,
- keep updates grounded in Git evidence,
- avoid metadata churn via the content-snapshot check,
- support both interactive and scheduled maintenance use cases.

## Things to watch when changing agent behavior

- Keep the prompt in sync with the actual filesystem tools and path conventions used by the CLI.
- Be careful with `.last-update.json` semantics, because update runs use it to decide what changed since the previous successful run.
- The content-snapshot check means a no-op update will not update metadata. If you change the snapshot logic, ensure `.last-update.json` is still excluded.
- Credential loading happens before model resolution; changes there affect both onboarding and agent startup.
- When adding a provider, add a branch in `createModel()` and ensure the API key env key is checked in `ensureProviderCredentials()`.
- The DeepAgents backend is configured with `virtualMode: true`, which is important for documentation-only behavior.
- The update no-op check (`getUpdateNoopStatus`) runs before credential loading in the update path. Changing the no-op logic must account for the `canSkipCleanUpdateBeforeCredentials` bypass in `src/startup.ts`.
- `ensureProviderCredentials()` now validates both the API key and the base URL. Providers with `requiresBaseUrl: true` fail startup if the base URL is unset.

## Source map

- `src/agent/index.ts`
- `src/agent/prompt.ts`
- `src/agent/utils.ts`
- `src/agent/types.ts`
- `src/constants.ts`
- `src/env.ts`
- Git evidence: commits `ceded10`, `f89b05d`, `dfa73cc`, `a82759f`, `0fa1430`
