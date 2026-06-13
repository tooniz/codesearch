# csagent — Design for a Coding Agent CLI

A Claude Code / Cursor-Agent-style terminal coding agent, assembled from existing
open-source projects, with **bring-your-own-keys (BYOK)** model access: the user
configures their own API inference services (Anthropic, OpenAI, Google, OpenRouter,
local servers) and the CLI never proxies traffic through a vendor backend.

The distinguishing feature of this design is that the agent's code-navigation tools
are backed by **this repository** — Google's trigram-indexed codesearch
(`cindex`/`csearch`) — giving the agent sub-100ms regex search over multi-million-line
codebases instead of brute-force `grep`/`ripgrep` scans on every tool call.

---

## 1. Goals and non-goals

### Goals

- **Terminal-first agent loop**: prompt → model → tool calls (read/edit/search/bash) →
  results → model, until the task is done. Interactive TUI plus a non-interactive
  `-p "prompt"` mode for scripting and CI.
- **BYOK**: keys come from the user's environment, OS keychain, or config file.
  Provider, model, and base URL are all user-configurable. No telemetry, no relay.
- **OSS-first**: every layer reuses a maintained open-source project where one exists.
  We write glue, the system prompt, and the tool implementations — not a TUI framework,
  not an LLM client, not a search engine.
- **Fast code intelligence at scale**: persistent trigram index (this repo) so that
  `grep`-style tool calls are index lookups, not filesystem walks.
- **Safety**: permission-gated tool execution (allow/ask/deny), no destructive action
  without consent, sandbox-friendly.
- **Extensibility**: MCP (Model Context Protocol) client support for third-party tools,
  and project-level instruction files (`AGENTS.md` / `CLAUDE.md`).

### Non-goals (v1)

- IDE/editor plugins (the CLI can later be wrapped, as Claude Code is).
- Hosted/server-side execution, web UI, team features.
- Training, fine-tuning, or local model *hosting* (we only *connect* to local
  servers the user already runs, e.g. Ollama/vLLM).

---

## 2. Build vs. fork — survey of existing OSS agents

| Project | Lang | License | BYOK | Notes |
|---|---|---|---|---|
| [Crush](https://github.com/charmbracelet/crush) | Go | FSL→MIT | ✅ | Bubble Tea TUI, multi-provider, MCP, LSP. Closest existing match. |
| [OpenCode](https://github.com/sst/opencode) | TS | MIT | ✅ | Client/server split, strong TUI, multi-provider. |
| [Aider](https://github.com/Aider-AI/aider) | Py | Apache-2.0 | ✅ | Pioneered repo-map + git-native edits; chat-style rather than agentic loop. |
| [Goose](https://github.com/block/goose) | Rust | Apache-2.0 | ✅ | Extension (MCP) centric. |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Py | MIT | ✅ | Sandboxed runtime, heavier footprint (Docker). |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | TS | Apache-2.0 | partial | Good reference for ReAct loop structure. |

**Decision: build a thin Go harness from components rather than fork.**

Reasons:

1. The load-bearing differentiator — in-process trigram search — wants to link
   `github.com/google/codesearch/{index,regexp}` directly. Codesearch is Go; a Go
   harness gets the index as a library instead of shelling out.
2. Forking Crush/OpenCode means carrying their whole product surface. The actual
   agent harness (~loop + tools + permissions) is small; the hard parts (TUI
   framework, SDKs, MCP, search) are all importable libraries.
3. Single static binary, trivial install (`go install` / one curl), no Node/Python
   runtime — same operational profile as `cindex`/`csearch` themselves.

We still **steal designs liberally**: Crush's provider/permission config shape,
Claude Code's tool surface and `<system-reminder>` conventions, Aider's repo-map idea.

---

## 3. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  TUI / CLI front-end (Bubble Tea + Glamour)                     │
│  interactive REPL · -p one-shot mode · session picker · diffs   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│  Agent core                                                     │
│  · agentic loop (assistant ↔ tool_result)                       │
│  · system prompt assembly + prompt-cache discipline             │
│  · context management (compaction, tool-result pruning)         │
│  · subagent spawner (cheap-model explorers)                     │
└───────┬──────────────────────┬─────────────────────┬────────────┘
        │                      │                     │
┌───────▼────────┐   ┌─────────▼─────────┐   ┌───────▼───────────┐
│ Provider layer │   │ Tool registry      │   │ Permission engine │
│ (BYOK)         │   │ built-ins + MCP    │   │ allow / ask / deny│
│ anthropic-sdk- │   │                    │   │ + audit log       │
│ go, openai-go, │   │ read · write ·     │   └───────────────────┘
│ genai, custom  │   │ edit · glob ·      │
│ base_url       │   │ grep* · bash ·     │   * grep/glob served by
└────────────────┘   │ web_fetch · ask    │     the codesearch
                     └─────────┬──────────┘     trigram index
                               │
                     ┌─────────▼──────────┐
                     │ Search service      │
                     │ codesearch index/   │
                     │ regexp (in-proc) +  │
                     │ fsnotify re-index   │
                     └─────────────────────┘
```

### 3.1 Component → OSS mapping

| Layer | OSS project | Why |
|---|---|---|
| TUI | [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea) + [bubbles](https://github.com/charmbracelet/bubbles) + [lipgloss](https://github.com/charmbracelet/lipgloss) | De-facto standard Go TUI stack; battle-tested by Crush itself. |
| Markdown rendering | [charmbracelet/glamour](https://github.com/charmbracelet/glamour) | Render assistant markdown in-terminal. |
| CLI/flags | [spf13/cobra](https://github.com/spf13/cobra) | Subcommands: `csagent`, `csagent -p`, `csagent index`, `csagent mcp`, `csagent config`. |
| Anthropic provider | [anthropics/anthropic-sdk-go](https://github.com/anthropics/anthropic-sdk-go) | Official SDK: streaming, tool runner, prompt caching, thinking. |
| OpenAI provider | [openai/openai-go](https://github.com/openai/openai-go) | Official SDK; `base_url` override also covers OpenRouter/vLLM/Ollama-compat endpoints. |
| Google provider | [googleapis/go-genai](https://github.com/googleapis/go-genai) | Official Gemini SDK. |
| Code search | **this repo** (`index`, `regexp` packages) | Trigram index + regex query planner, importable as a Go library. |
| Index freshness | [fsnotify/fsnotify](https://github.com/fsnotify/fsnotify) | Watch workspace, incrementally re-index changed files. |
| MCP client | [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) | Official Go SDK; stdio + streamable-HTTP transports. |
| Diff/patch | [sergi/go-diff](https://github.com/sergi/go-diff) | Render edit previews; apply patches. |
| Git | [go-git/go-git](https://github.com/go-git/go-git) (plus shell-out for porcelain) | Status/diff context, snapshot-before-edit. |
| Secrets | [zalando/go-keyring](https://github.com/zalando/go-keyring) | Store keys in macOS Keychain / Secret Service / WinCred, fall back to env vars. |
| Config | [knadh/koanf](https://github.com/knadh/koanf) | Layered JSON/TOML + env config. |
| Syntax-aware outline (later) | [tree-sitter/go-tree-sitter](https://github.com/tree-sitter/go-tree-sitter) | Repo map / symbol outline tool, Aider-style. |

---

## 4. BYOK provider layer

### 4.1 Principles

- **Keys never leave the machine** except in requests to the endpoint the user
  configured. Resolution order: CLI flag → env var → OS keychain → config file
  (config file storage is opt-in and warned about).
- **Official SDKs per provider**, not a lowest-common-denominator shim. Claude is
  driven through `anthropic-sdk-go` so prompt caching, adaptive thinking, effort,
  and 1M-context behave correctly; OpenAI-compatible endpoints (OpenRouter, vLLM,
  Ollama, LM Studio) reuse `openai-go` with a custom `base_url`.
- A small internal interface is the seam:

```go
type Provider interface {
    // Stream one assistant turn. The harness owns the loop; the provider
    // owns wire format, streaming, retries, and usage accounting.
    StreamTurn(ctx context.Context, req TurnRequest) (TurnStream, error)
    // Capabilities the loop adapts to (caching, thinking, parallel tools…).
    Caps() Capabilities
}
```

Tool schemas are stored once in a neutral JSON-Schema form and translated per
provider at the adapter boundary.

### 4.2 Configuration

`~/.config/csagent/config.json` (global) merged with `.csagent/config.json` (project):

```jsonc
{
  "default_model": "anthropic/claude-opus-4-8",
  "small_model": "anthropic/claude-haiku-4-5",   // subagents, summaries, titles
  "providers": {
    "anthropic": {
      "type": "anthropic",
      "api_key_env": "ANTHROPIC_API_KEY"          // or "api_key_keychain": true
    },
    "openai": {
      "type": "openai",
      "api_key_env": "OPENAI_API_KEY"
    },
    "openrouter": {
      "type": "openai",                            // OpenAI-compatible wire format
      "base_url": "https://openrouter.ai/api/v1",
      "api_key_env": "OPENROUTER_API_KEY"
    },
    "local": {
      "type": "openai",
      "base_url": "http://localhost:11434/v1",     // Ollama — no key required
      "api_key": "ollama"
    }
  },
  "permissions": {
    "allow": ["read", "grep", "glob", "bash(git status*)", "bash(go test*)"],
    "ask":   ["write", "edit", "bash"],
    "deny":  ["bash(rm -rf*)", "web_fetch(http://*)"]
  }
}
```

`csagent config set-key anthropic` prompts for a key and writes it to the OS
keychain. `csagent models` lists models per configured provider (via each
provider's list-models endpoint where available).

### 4.3 Default model behavior (Anthropic path)

When the configured provider is Anthropic, the harness defaults to
`claude-opus-4-8` with:

- `thinking: {"type": "adaptive"}` — interleaved thinking between tool calls,
  no budget to tune;
- `output_config: {"effort": "xhigh"}` for the main coding loop (the recommended
  setting for agentic coding), `low` for subagents and housekeeping calls;
- streaming always on (`messages.stream`), `max_tokens` ≈ 64K;
- prompt caching breakpoints as described in §7.

Other providers map to their nearest equivalents (e.g. `reasoning_effort` on
OpenAI-compatible endpoints); the `Capabilities` struct tells the loop what is
available so nothing is silently dropped.

---

## 5. Tool surface

Built-in tools, modeled on Claude Code's surface. Per the bash-vs-dedicated-tool
rule: anything we need to **gate, render, audit, or parallelize** is a dedicated
tool; bash remains the breadth escape hatch.

| Tool | Parallel-safe | Gate default | Implementation |
|---|---|---|---|
| `read` | ✅ | allow | Direct FS read; line-numbered output; offset/limit. |
| `glob` | ✅ | allow | File-name pattern match over the **index file list** (no FS walk). |
| `grep` | ✅ | allow | **codesearch**: trigram query planner → candidate files → `regexp` match. Falls back to `ripgrep`/walk for unindexed paths. |
| `outline` | ✅ | allow | tree-sitter symbol outline of a file or package (v1.1). |
| `edit` | ❌ | ask | Exact string replace; **rejects if file changed since last `read`** (staleness invariant bash can't enforce). Diff preview rendered before approval. |
| `write` | ❌ | ask | New file / full overwrite, diff preview. |
| `bash` | ❌ | ask (prefix allowlist) | PTY-backed shell; timeout; output truncation; command-prefix permission matching. |
| `web_fetch` | ✅ | ask | HTTPS only by default; readability-extracted text. |
| `ask_user` | ❌ | n/a | Renders a question modal in the TUI, blocks the loop (Claude Code's `AskUserQuestion` pattern). |
| `task` | ✅ | allow | Spawn a subagent (see §8). |
| MCP tools | per-server | ask | Discovered from configured MCP servers, namespaced `mcp__<server>__<tool>`. |

### 5.1 The codesearch integration (the interesting part)

`cindex`/`csearch` already solve the hard problem: regex search over a large tree
in milliseconds via a trigram index (`index.Create` / `index.Open` /
`index.PostingQuery`, `regexp.RegexpQuery`). The agent integrates it as follows:

- **Index lifecycle.** On session start in a workspace, `csagent` opens
  `.csagent/index` (codesearch index file format, one index per workspace rather
  than the global `~/.csearchindex`). If absent or stale, it builds one — for a
  multi-million-line monorepo this is a one-time cost of seconds-to-minutes;
  thereafter every `grep` tool call is an index lookup.
- **Incremental freshness.** An `fsnotify` watcher accumulates dirty paths; the
  search service re-indexes dirty files on a debounce (codesearch's index format
  is rebuilt-by-merge: re-index changed files into a delta index and `index.Merge`
  with the base — both operations this repo already implements). Files the agent
  itself just edited are force-refreshed synchronously so the model never searches
  stale state. Query-time, results for dirty-but-not-yet-merged files are verified
  against the live file.
- **Tool semantics.** `grep` exposes ripgrep-flavored options (`-i`, context lines,
  glob filter, `files_with_matches` / `content` / `count` modes) but executes as:
  `regexp.RegexpQuery(re)` → `ix.PostingQuery(q)` → run `regexp.Grep` over only the
  candidate files. `glob` is answered straight from the index's path list.
- **Respecting ignores.** Indexing honors `.gitignore` (via go-git's matcher) plus
  `.csagentignore`, mirroring what `cindex` skips.
- **Why this matters for an agent.** Agent loops issue dozens-to-hundreds of search
  calls per task. Cutting each from O(repo) to O(matches) both makes the TUI feel
  instant and lets the model afford broader exploratory searches (which measurably
  improves task success on large codebases). It also makes fan-out subagent
  exploration cheap — ten parallel explorers share one mmap'd index.

This is also the natural upstream contribution path: the agent work motivates
finishing incremental re-index/merge ergonomics in this repo's `index` package.

---

## 6. Agent loop

Manual loop (not the SDK tool-runner) because we need permission gates,
rendering hooks, and parallel scheduling between the API call and tool execution:

```
for {
    resp := provider.StreamTurn(history)        // stream text/thinking to TUI live
    if resp.StopReason != tool_use { break }
    calls := resp.ToolCalls()
    plan  := scheduler.Plan(calls)              // parallel-safe batch vs serial
    for batch := range plan {
        results := permissionEngine.GateAndRun(batch)   // ask-modal may block here
        history.Append(assistantTurn(resp), toolResults(results))
    }
}
```

Loop invariants:

- Every `tool_use` id gets exactly one `tool_result` (denials return an
  `is_error: true` result saying the user declined — the model adapts rather
  than retrying).
- `pause_turn` → re-send to continue; `max_tokens` → raise/stream;
  `refusal` → surface to user, never auto-retry the same prompt.
- All tool results are size-capped with head/tail truncation and a note, so a
  single `bash` call can't blow the context.
- Esc interrupts: in-flight request cancelled via context, partial turn kept.

### 6.1 System prompt assembly

Order (stable → volatile, for cache friendliness):

1. Core harness prompt (frozen per release).
2. Tool guidance (frozen).
3. Project instructions: `AGENTS.md` and/or `CLAUDE.md`, walked from cwd to repo
   root (read-time, cached for session).
4. Environment block (cwd, platform, git status summary) — **last**, since it varies.

Dynamic mid-session facts (file changed on disk, mode toggles) are injected as
`<system-reminder>` blocks in user turns, never by editing the system prompt
(which would invalidate the cache).

---

## 7. Context management & cost discipline

- **Prompt caching (Anthropic).** Breakpoints: end of system prompt; last content
  block of the most recent appended turn (rolling). Tools serialized
  deterministically (sorted), system prompt byte-stable. Result: each loop
  iteration re-reads the whole prefix at ~0.1× cost. Cache hit-rate is shown in
  the status line (`usage.cache_read_input_tokens`).
- **Tool-result pruning.** Old large tool results (> N turns back, > K tokens)
  are replaced with a stub `[truncated: read again if needed]` — the file is one
  `read` away thanks to the index, so keeping stale bodies is pure waste.
- **Compaction.** When the context crosses a threshold, summarize the early
  conversation with the `small_model` and restart the window with
  summary + recent turns (server-side compaction beta used when the provider
  supports it; client-side summarization otherwise).
- **Session persistence.** Every session is an append-only JSONL transcript under
  `.csagent/sessions/`; `csagent --resume` and `--continue` replay it. SQLite
  (via `modernc.org/sqlite`, CGo-free) indexes sessions for the picker.

---

## 8. Subagents

`task(prompt, subagent_type)` spawns a child loop with:

- its own fresh context (results come back as a single tool result),
- a restricted tool set (`read/grep/glob/outline` for `explore` type — read-only,
  so freely parallelizable),
- the `small_model` by default (e.g. Haiku-class), keeping the main loop's cache
  intact instead of switching models mid-session,
- shared access to the same mmap'd trigram index (fan-out search is cheap).

v1 ships `explore` (read-only research) and `general` (full tools, gated through
the same permission engine). Async subagents with progress events come later.

---

## 9. Permissions & safety

- **Three-state policy** per tool (and per bash-prefix / per MCP server):
  `allow` / `ask` / `deny`, layered global → project → session ("always allow
  this session" answers upgrade the session layer only).
- **Ask modal** renders exactly what will happen: full command line for bash,
  rendered diff for edit/write, URL for web_fetch.
- **Write containment**: `edit`/`write` refuse paths outside the workspace root
  unless explicitly allowed. Bash cannot be containment-checked the same way —
  hence prefix policies and the option to run it inside a sandbox:
  `bubblewrap` (Linux) / `sandbox-exec` profile (macOS) when
  `permissions.sandbox_bash: true`.
- **Audit log**: every executed tool call (input + decision + duration) appended
  to the session JSONL.
- **Git snapshot**: optional auto-stash ref before the first write of a session
  (`csagent undo` restores), in lieu of Aider's auto-commit behavior.
- MCP servers are untrusted by default: their tools start at `ask`, and tool
  descriptions are displayed before first use (prompt-injection surface).

---

## 10. MCP & extensibility

- `csagent mcp add <name> -- <cmd>` (stdio) and `csagent mcp add <name> --url`
  (streamable HTTP), stored in config; OAuth flows handled by the MCP Go SDK.
- Discovered tools join the registry under `mcp__<server>__*` with per-server
  permission policy.
- Many-tool servers are handled with deferred loading: only names/short
  descriptions go in the prompt; full schemas are fetched on demand via a
  built-in `tool_search` tool (append-only, so the prompt cache survives).
- Project instruction files (`AGENTS.md`, `CLAUDE.md`) and slash-command files
  (`.csagent/commands/*.md`) cover the prompt-side extensibility.

---

## 11. CLI surface (v1)

```
csagent                      # interactive TUI in cwd
csagent -p "fix the failing test" [--output-format json]   # one-shot / CI
csagent --continue | --resume [id]
csagent index [--rebuild]    # manage the workspace trigram index
csagent config get|set|set-key
csagent mcp add|list|remove
csagent models               # list models across configured providers
csagent undo                 # restore pre-session git snapshot
```

---

## 12. Milestones

| Milestone | Scope |
|---|---|
| **M0 – skeleton** | Cobra CLI, config/keys, Anthropic provider, manual loop, `read/glob/grep(rg fallback)/bash/edit/write`, plain stdout rendering, `-p` mode. |
| **M1 – codesearch** | In-process trigram index: build/open per workspace, `grep`/`glob` on index, fsnotify incremental refresh, post-edit sync refresh. |
| **M2 – TUI & safety** | Bubble Tea UI, diff previews, ask-modals, permission layers, session persistence/resume, audit log. |
| **M3 – multi-provider** | openai-go (+ base_url targets: OpenRouter/Ollama/vLLM), go-genai, capability adaptation, `csagent models`. |
| **M4 – scale** | Prompt caching discipline + metrics, compaction, tool-result pruning, subagents, MCP client. |
| **M5 – polish** | `outline` (tree-sitter), slash commands, bash sandboxing, git snapshots/undo, Windows support pass. |

---

## 13. Risks & open questions

- **Provider drift.** Tool-call semantics differ across providers (parallel calls,
  strict schemas, reasoning replay). The `Capabilities` seam contains this, but
  each new provider needs conformance tests (golden transcripts).
- **Index staleness windows.** Between an external edit and the debounce merge,
  `grep` could miss/false-positive. Mitigated by query-time verification of dirty
  files; worst case equals plain grep correctness on those files.
- **Windows.** codesearch builds on Windows, but fsnotify semantics and PTY bash
  differ; M5 item, not a v1 blocker.
- **License hygiene.** All chosen components are BSD/MIT/Apache; Crush is FSL
  (becomes MIT after 2 years) — we borrow ideas, not code, from it.
- **Open:** should the index live per-workspace (`.csagent/index`, current plan)
  or per-user keyed by path (codesearch's `~/.csearchindex` model)? Per-workspace
  wins for containers/CI; revisit if users want cross-repo search.
