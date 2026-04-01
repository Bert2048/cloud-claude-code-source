# Claude Code Source Code Restoration

> Complete TypeScript source code restored from the `@anthropic-ai/claude-code` npm package source map, **locally runnable**

<p align="center">
  <img src="preview.png?raw=true" alt="Claude Code CLI" width="700">
</p>

> [!WARNING]
> This repository is an **unofficial** version, restored from the publicly released npm package source map, **for research and learning purposes only**. Source code copyright belongs to [Anthropic](https://www.anthropic.com).

---

## Quick Start

```bash
bun install       # Install dependencies (requires Bun ≥ 1.3.5, Node.js ≥ 24)
bun run dev       # Start CLI
bun run version   # Verify version
```

---

## 7 Major Hidden Features Discovered from Source Code

By reading the restored 1,987 TypeScript source files, we discovered a large number of unreleased hidden features. These features are gated via **compile-time switches** (`feature()`) and **user types** (`USER_TYPE`), and most are stripped from the external release version.

---

### 1. BUDDY — AI Electronic Pet

> Source location: `src/buddy/`

A Tamagotchi-like system in the terminal! A complete virtual pet system.

- **18 species**: Duck, Goose, Cat, Dragon, Octopus, Owl, Penguin, Turtle, Snail, Ghost, Axolotl, Capybara, Cactus, Robot, Rabbit, Mushroom, Jelly, Fat Cat
- **5 rarity tiers**: Common (60%) → Uncommon (25%) → Rare (10%) → Epic (4%) → Legendary (1%)
- **1% shiny chance**: Independent of rarity, any pet has a 1% chance to become shiny
- **Deterministic generation**: Uses account UUID + fixed salt `'friend-2026-401'` via FNV-1a hash → Mulberry32 PRNG. Each person gets exactly one fixed pet, changing config won't help
- **Appearance system**: 6 eye styles + 8 hat options (crown, wizard hat, halo, etc.), common rarity has no hat
- **Interactions**: `/buddy pet` to pet (heart animation), `/buddy hatch` to hatch, `/buddy card` to view card
- **Animations**: 500ms frame rate ASCII sprite animations, speech bubbles. Narrow terminals automatically degrade to emoticon faces (e.g., `=·ω·=`)
- **Compile switch**: `feature('BUDDY')`

---

### 2. KAIROS — Claude That Never Stops

> Source location: `src/assistant/`, `src/proactive/`, `src/services/autoDream/`

A persistent assistant mode where Claude keeps running even after you close the terminal.

- **Cross-session persistent execution**: Activated via `assistant: true` in `.claude/settings.json`, session state persisted to disk
- **Daily logs**: Automatically records work logs to `<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md`
- **Auto Dream (Dream)**: After 24+ hours since last consolidation and 5+ new sessions, background automatically launches memory consolidation sub-agent in four phases: Orient → Gather → Consolidate → Prune
- **Lock mechanism**: `.consolidate-lock` file + PID liveness check prevents multiple processes dreaming simultaneously
- **Proactive mode (Proactive)**: Self-finds tasks when nobody's talking. If no tasks, calls `SleepTool` to wait. Receives periodic `<tick>` hints to check if there's work to do
- **Background tasks**: Commands over 15 seconds automatically go to background. Supports persistent cron tasks (`permanent: true` not subject to 7-day expiration)
- **Compile switches**: `feature('KAIROS')`, `feature('KAIROS_BRIEF')`, `feature('KAIROS_CHANNELS')`
- **Remote switches**: GrowthBook `tengu_kairos`, `tengu_onyx_plover` (Dream threshold config)

---

### 3. ULTRAPLAN — Cloud Deep Planning

> Source location: `src/commands/ultraplan.tsx`, `src/utils/ultraplan/`

Delegate hard problems to cloud Opus for independent research up to 30 minutes.

- **Flow**: `/ultraplan <prompt>` → Create remote CCR session → Opus model independent research → Background polling (30-minute timeout) → View/modify plan in browser → Approve and execute or teleport back to local
- **Keyword triggers**: Message containing "ultraplan" auto-triggers, smart exclusion of false positives in quotes/paths/identifiers
- **Teleport (Teleport)**: `src/utils/teleport.tsx` implements local ↔ remote session transfer, supports Git Bundle to pack code context
- **Completely internal-only**: `isEnabled: () => "external" === 'ant'`, never available in external version
- **Compile switch**: `feature('ULTRAPLAN')`
- **Remote switch**: `tengu_ultraplan_model` (controls which model to use)

---

### 4. Coordinator — Multi-Agent Orchestration

> Source location: `src/coordinator/`

Main Claude becomes pure commander, Workers execute tasks in parallel.

- **Role separation**: Coordinator has only three tools — assign work (Agent), communicate (SendMessage), shutdown (Shutdown)
- **Worker mechanism**: Workers run in independent subprocesses, each with full tool set
- **Core iron rule**: System prompt explicitly forbids "buck-passing delegation" — cannot directly throw unclear requirements to Workers
- **Task tracking**: File-based shared task list (`~/.claude/tasks/`), Coordinator and Workers read/write together
- **Compile switch**: `feature('COORDINATOR_MODE')`
- **Environment variable**: `CLAUDE_CODE_COORDINATOR_MODE`

---

### 5. 26+ Hidden Commands & Secret Switches

> Source location: `src/commands.ts`, `src/commands/`

#### Feature-gated Commands (Controlled by Compile Switches)

| Command | Function | Switch |
|---------|----------|--------|
| `/buddy` | Pet system | `BUDDY` |
| `/proactive` | Proactive autonomous mode | `PROACTIVE` / `KAIROS` |
| `/assistant` | Assistant mode | `KAIROS` |
| `/brief` | Brief mode | `KAIROS` / `KAIROS_BRIEF` |
| `/bridge` | Remote control bridge | `BRIDGE_MODE` |
| `/voice` | Voice mode | `VOICE_MODE` |
| `/ultraplan` | Cloud deep planning | `ULTRAPLAN` |
| `/fork` | Sub-agent fork | `FORK_SUBAGENT` |
| `/peers` | Peer communication | `UDS_INBOX` |
| `/workflows` | Workflow scripts | `WORKFLOW_SCRIPTS` |
| `/torch` | Torch function | `TORCH` |
| `/force-snip` | Force history truncation | `HISTORY_SNIP` |

#### Internal Users Only (`USER_TYPE === 'ant'`) Commands

| Command | Function |
|---------|----------|
| `/teleport` | Teleport session to remote/local |
| `/bughunter` | Internal bug hunter |
| `/mock-limits` | Simulate rate limiting |
| `/ctx_viz` | Context visualization |
| `/break-cache` | Force cache clearing |
| `/ant-trace` | Internal trace tool |
| `/good-claude` | Internal feedback |
| `/agents-platform` | Agents platform |
| `/autofix-pr` | Auto-fix PR |
| `/debug-tool-call` | Debug tool calls |
| `/reset-limits` | Reset rate limits |

#### Hidden CLI Arguments

```
--teleport [session]    Restore teleported session
--remote [description]  Create remote session
--proactive             Proactive mode
--assistant             Assistant mode
--brief                 Brief mode
--remote-control        Remote control
--hard-fail             Hard fail mode
--agent-teams           Multi-agent teams
```

---

### 6. Bridge — Remote Terminal Control

> Source location: `src/bridge/` (31 files)

Control your local CLI directly from claude.ai or mobile.

- **WebSocket real-time connection**: Local CLI establishes bidirectional channel with claude.ai via WebSocket
- **Full remote control**: Remote end can send messages, approve permissions, view output
- **Inter-process communication**: Message passing across Claude sessions
- **State sync**: `bridgeStatusUtil.ts` syncs running state in real-time
- **Permission callbacks**: `bridgePermissionCallbacks.ts` remote permission approval
- **Compile switches**: `feature('BRIDGE_MODE')`, `feature('DAEMON')`

---

### 7. 50 Compile Switches + Remote Gating

The external release version is **crippled**. Anthropic controls features via three-layer gating:

#### Layer 1: Compile-time Switches (`feature()`, ~50 total)

Features are included/excluded at build time. Here's the complete list:

<details>
<summary>Click to expand all 50 compile switches</summary>

| Switch | Description |
|--------|-------------|
| `BUDDY` | Pet companion system |
| `KAIROS` | Persistent assistant mode |
| `KAIROS_BRIEF` | Brief mode |
| `KAIROS_CHANNELS` | Channel notifications |
| `KAIROS_GITHUB_WEBHOOKS` | GitHub Webhook |
| `ULTRAPLAN` | Cloud deep planning |
| `COORDINATOR_MODE` | Multi-Agent orchestration |
| `BRIDGE_MODE` | Remote control bridge |
| `VOICE_MODE` | Voice interaction |
| `PROACTIVE` | Proactive autonomous mode |
| `FORK_SUBAGENT` | Sub-agent fork |
| `DAEMON` | Daemon mode |
| `UDS_INBOX` | Unix Socket inbox |
| `WORKFLOW_SCRIPTS` | Workflow scripts |
| `TORCH` | Torch function |
| `MONITOR_TOOL` | Monitoring tool |
| `HISTORY_SNIP` | History truncation |
| `ANTI_DISTILLATION_CC` | Anti-distillation protection |
| `BASH_CLASSIFIER` | Bash command classifier |
| `BG_SESSIONS` | Background sessions |
| `CACHED_MICROCOMPACT` | Cached micro-compaction |
| `CCR_REMOTE_SETUP` | Web remote setup |
| `CHICAGO_MCP` | MCP extension (Computer Use) |
| `COMMIT_ATTRIBUTION` | Commit attribution labeling |
| `CONNECTOR_TEXT` | Connector text |
| `CONTEXT_COLLAPSE` | Context collapse |
| `COWORKER_TYPE_TELEMETRY` | Collaborator telemetry |
| `DOWNLOAD_USER_SETTINGS` | Download user settings |
| `EXPERIMENTAL_SKILL_SEARCH` | Experimental skill search |
| `EXTRACT_MEMORIES` | Auto-extract memories |
| `FILE_PERSISTENCE` | File persistence |
| `HARD_FAIL` | Hard fail mode |
| `LODESTONE` | Lodestone function |
| `MCP_SKILLS` | MCP skill system |
| `MEMORY_SHAPE_TELEMETRY` | Memory shape telemetry |
| `MESSAGE_ACTIONS` | Message actions |
| `NATIVE_CLIENT_ATTESTATION` | Client attestation |
| `PROMPT_CACHE_BREAK_DETECTION` | Cache break detection |
| `QUICK_SEARCH` | Quick search |
| `REACTIVE_COMPACT` | Reactive compaction |
| `SLOW_OPERATION_LOGGING` | Slow operation logging |
| `STREAMLINED_OUTPUT` | Streamlined output |
| `TEAMMEM` | Team memory sync |
| `TEMPLATES` | Templates/classifier |
| `TERMINAL_PANEL` | Terminal panel |
| `TOKEN_BUDGET` | Token budget |
| `TRANSCRIPT_CLASSIFIER` | Transcript classifier |
| `UNATTENDED_RETRY` | Unattended retry |
| `UPLOAD_USER_SETTINGS` | Upload user settings |
| `BREAK_CACHE_COMMAND` | Cache clear injection |

</details>

#### Layer 2: User Type (`USER_TYPE`)

- **`ant`** (Anthropic internal) — Unlock all features, 20-minute GrowthBook refresh, debug tools, 200+ exclusive checks
- **`external`** (External users) — Crippled version, 6-hour GrowthBook refresh

#### Layer 3: GrowthBook Remote A/B Testing

| Switch | Controls |
|--------|----------|
| `tengu_kairos` | KAIROS assistant mode switch |
| `tengu_onyx_plover` | Auto Dream threshold (interval/sessions) |
| `tengu_cobalt_frost` | Voice recognition (Nova 3) switch |
| `tengu_ultraplan_model` | Ultraplan model |
| `tengu_ant_model_override` | Internal user model override |
| `tengu_session_memory` | Session memory feature |
| `tengu_max_version_config` | Auto-update kill switch |
| `tengu_frond_boric` | Data sink kill switch |
| `tengu_herring_clock` | Team memory path |
| `tengu_sm_config` | Session memory config |

---

## Hidden Environment Variables Quick Reference

<details>
<summary>Click to expand complete environment variable list</summary>

| Environment Variable | Description |
|----------------------|-------------|
| `ANTHROPIC_MODEL` | Model override |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Max output tokens |
| `CLAUDE_CODE_DISABLE_THINKING` | Disable thinking |
| `CLAUDE_CODE_PROACTIVE` | Proactive mode |
| `CLAUDE_CODE_COORDINATOR_MODE` | Coordinator mode |
| `CLAUDE_CODE_BRIEF` | Brief mode |
| `CLAUDE_CODE_USE_BEDROCK` | Use AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | Use Google Vertex |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | Disable auto memory |
| `CLAUDE_CODE_EXTRA_BODY` | API additional JSON |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | Syntax highlight theme |
| `CLAUDE_CODE_IDLE_THRESHOLD_MINUTES` | Idle threshold (default 75 minutes) |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | GrowthBook override (ant only) |

</details>

---

## Project Structure

```
src/                    # Core source code (1,987 TS/TSX)
├── tools/              # 53 tools (Bash/FileEdit/Agent/MCP...)
├── commands/           # 87 slash commands
├── services/           # API / MCP / analytics / autoDream
├── components/         # 148 terminal UI components (React + Ink)
├── hooks/              # 87 custom hooks
├── buddy/              # Pet companion system
├── assistant/          # KAIROS assistant mode
├── coordinator/        # Multi-Agent coordinator
├── bridge/             # Remote control bridge (31 files)
├── proactive/          # Proactive mode
├── vim/                # Vim mode engine
├── voice/              # Voice interaction
└── ...
shims/                  # Native module compatibility shims
vendor/                 # Native binding source code
```

---

## Data Source

- npm package: [@anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- Restoration method: Extract `sourcesContent` from `cli.js.map`

## Disclaimer

- Source code copyright belongs to [Anthropic](https://www.anthropic.com)
- For technical research and learning only, do not use for commercial purposes
- If there are any copyright concerns, please contact for removal
