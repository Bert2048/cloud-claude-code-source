# Claude Code Source v2.1.88

> **Claude Code Source** v2.1.88 leaked source archive — aggregated from three different sources, covering everything from the original deobfuscated restoration to a fully runnable version. Claude Code source code, v2.1.88 download, Claude Code complete source.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Quick Start](#quick-start-5-minutes)
- [Three Versions Explained](#three-versions-explained)
  - [01-claude-code-source-crack — Original Crack](#01-claude-code-source-crack----original-crack)
  - [02-claude-code-source-research — Academic Research](#02-claude-code-source-research----academic-research)
  - [03-claude-code-runnable — Runnable Version](#03-claude-code-runnable----runnable-version-recommended)
- [Core Architecture Overview](#core-architecture-overview)
- [Hidden Features Exposed](#hidden-features-exposed)
- [Background & Technical Analysis](#background--technical-analysis)
- [Comparison Between Versions](#comparison-between-versions)
- [FAQ](#faq)
- [Security Impact & Recommendations](#security-impact--recommendations)
- [Key Statistics](#key-statistics)
- [References](#references)
- [Disclaimer](#disclaimer)

## Project Overview

| # | Directory | Source | Description | Best For |
|---|-----------|--------|-------------|----------|
| 1 | `01-claude-code-source-crack/` | [Janlaywss/cloud-code](https://github.com/Janlaywss/cloud-code) | Original crack — includes npm .tgz package, restoration scripts, source map–restored source code + build scripts | Researchers interested in the restoration process |
| 2 | `02-claude-code-source-research/` | [Rito-w/claude-code](https://github.com/Rito-w/claude-code) | Academic research — pure `src/` snapshot + detailed architecture docs | Developers who want to read and learn the architecture |
| 3 | `03-claude-code-runnable/` | [Rito-w/ClaudeCode](https://github.com/Rito-w/ClaudeCode) | **Directly runnable** — shims, dependencies, and tsconfig configured; `bun install && bun run dev` launches immediately | **Anyone who wants to run it (recommended first choice)** |

---

## Quick Start (5 Minutes)

> Just want to run it? Go straight to `03-claude-code-runnable/`.

### Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| **Bun** | >= 1.3.5 | `curl -fsSL https://bun.sh/install \| bash` |
| **Node.js** | >= 24.0.0 | [nodejs.org](https://nodejs.org) or `nvm install 24` |
| **Git** | any | system default or [git-scm.com](https://git-scm.com) |

### Step 1: Run the Runnable Version (03-claude-code-runnable)

```bash
# Enter the runnable version directory
cd 03-claude-code-runnable/

# Install dependencies
bun install

# Start Claude Code CLI
bun run dev

# Verify version
bun run version
# Output: 999.0.0-restored (Claude Code)
```

> **Note**: Requires a valid Anthropic API Key. Set it via:
> ```bash
> export ANTHROPIC_API_KEY="sk-ant-xxxxx"
> ```
> Or log in with OAuth using `claude /login`.

---

## Three Versions Explained

### 01-claude-code-source-crack — Original Crack (Claude Code Source Restoration)

**Source**: [Janlaywss/cloud-code](https://github.com/Janlaywss/cloud-code) (99 stars, 219 forks)

**Contents**:

```
01-claude-code-source-crack/
  README.md                              # Restoration method
  anthropic-ai-claude-code-2.1.88.tgz    # Original npm package (.tgz)
  claude-code-extracted/package/          # Directly extracted from .tgz
  claude-code-source/                     # Full source code restored from source maps
    README.md                            # Build instructions (includes build.ts config)
    src/                                 # 1,902 core source files
    vendor/                              # Native module source code
    node_modules/                        # Bundled third-party dependencies
```

**Key Value**:

- Retains the original `.tgz` npm package
- Includes complete source map restoration scripts
- `claude-code-source/README.md` contains detailed `build.ts` build config (90+ feature flags)
- Demonstrates the full process of reversing 4,756 source files from `cli.js.map`

**Restoration Method** (documented in README):

```bash
# Download Claude Code v2.1.88 from npm
npm pack @anthropic-ai/claude-code --registry https://registry.npmjs.org

# Extract
tar xzf anthropic-ai-claude-code-2.1.88.tgz

# Restore source code from source maps
node -e "
const fs = require('fs'), path = require('path');
const map = JSON.parse(fs.readFileSync('package/cli.js.map', 'utf8'));
for (let i = 0; i < map.sources.length; i++) {
  const content = map.sourcesContent[i];
  if (!content) continue;
  let relPath = map.sources[i];
  while (relPath.startsWith('../')) relPath = relPath.slice(3);
  const outPath = path.join('./claude-code-source', relPath);
  fs.mkdirSync(path.dirname(outPath), { recursive: true });
  fs.writeFileSync(outPath, content);
}
"
```

---

### 02-claude-code-source-research — Academic Research (Claude Code Architecture Analysis)

**Source**: [Rito-w/claude-code](https://github.com/Rito-w/claude-code) (forked from instructkr/claude-code)

**Contents**:

```
02-claude-code-source-research/
  README.md    # Detailed architecture analysis document
  src/         # 1,900+ TypeScript source files
```

**Key Value**:

- **Most comprehensive architecture documentation** — README covers the full tool system, command system, service layer, permission system, and more
- 40+ tool implementation descriptions (BashTool, FileReadTool, AgentTool, MCPTool...)
- 50+ slash command descriptions (/commit, /review, /compact, /mcp...)
- Bridge architecture analysis
- Tech stack summary (Bun + TypeScript + React + Ink + Commander.js + Zod v4)
- Best for reading and learning; no build configuration included

---

### 03-claude-code-runnable — Runnable Version (Recommended) — Complete Claude Code Source

**Source**: [Rito-w/ClaudeCode](https://github.com/Rito-w/ClaudeCode) (forked from pengchengneo/Claude-Code)

**Contents**:

```
03-claude-code-runnable/
  package.json           # Configured dependency declarations
  tsconfig.json          # TypeScript configuration
  bun.lock               # Locked dependency versions
  AGENTS.md              # Development guide
  image-processor.node   # Native image processing module
  preview.png            # Preview screenshot
  shims/                 # Compatibility stubs for native modules
  src/                   # Core source code (1,987 files)
  vendor/                # Native binding source code
  xiaohongshu/           # Images from hidden feature discovery analysis
```

**Key Value**:

- **Works out of the box** — `bun install && bun run dev` launches directly
- Private package issues resolved via `shims/` directory providing functional stubs for all private packages:
  - `@ant/claude-for-chrome-mcp` — Chrome MCP extension stub
  - `@ant/computer-use-input` — Computer use input stub
  - `@anthropic-ai/mcpb` — MCP bundle processor stub
  - `color-diff-napi` — Syntax highlighting native module stub
  - `modifiers-napi` — macOS key modifier stub
  - `url-handler-napi` — URL handler stub

---

## Core Architecture Overview (Claude Code Architecture Analysis)

```
src/
  main.tsx              # App entry point (Commander.js CLI + React/Ink rendering)
  QueryEngine.ts        # LLM query engine (~46K lines, the heart of the system)
  Tool.ts               # Tool type system (~29K lines)
  commands.ts           # Command registry (~25K lines)
  tools.ts              # Tool registry

  tools/                # 53 agent tool implementations
    BashTool/           #   Shell command execution
    FileReadTool/       #   File reading
    FileWriteTool/      #   File creation/overwrite
    FileEditTool/       #   Partial file modification
    GlobTool/           #   File pattern matching
    GrepTool/           #   ripgrep content search
    AgentTool/          #   Sub-agent dispatch
    MCPTool/            #   MCP server tool invocation
    ...

  commands/             # 87 slash commands
  components/           # 148 terminal UI components (React + Ink)
  services/             # API / MCP / OAuth / Analytics and other core services
  hooks/                # 87 custom hooks (including permission system)
  bridge/               # IDE bridge layer (VS Code / JetBrains bidirectional comms)
  coordinator/          # Multi-agent coordinator
  buddy/                # Virtual pet system
  skills/               # Skill loading and execution
  vim/                  # Vim mode engine
  voice/                # Voice interaction
  ...
```

**Tech Stack**:

| Category | Technology |
|----------|-----------|
| Runtime | Bun |
| Language | TypeScript (strict) |
| Terminal UI | React + Ink |
| CLI Parsing | Commander.js (extra-typings) |
| Schema Validation | Zod v4 |
| Code Search | ripgrep |
| Protocols | MCP SDK, LSP |
| API | Anthropic SDK |
| Telemetry | OpenTelemetry + gRPC |
| Feature Flags | GrowthBook |
| Auth | OAuth 2.0, JWT, macOS Keychain |

---

## Hidden Features Exposed

Hidden unreleased features discovered in the leaked source code, revealing Claude Code's development roadmap and Anthropic's ambition to build a "universal AI assistant."

### 1. KAIROS — 24/7 Autonomous Daemon ⭐ Major

**Source comment**: `KAIROS (assistant mode)` — turns Claude Code into a fully online 24/7 universal assistant.

**Core Capabilities**:
- Continues running and maintaining tasks after the user leaves the computer
- Appends daily logs recording observations, decisions, and actions
- Supports background sessions and memory integration
- Stores memory logs in private directories
- Proactively monitors and acts on observed items
- Integrates with GitHub Webhooks to auto-respond to pushes, PR creation, and other events

**Technical Details**:
- Forces brief mode on
- Allows tools to proactively message the user mid-task
- Supports `claude assistant [sessionId]` entry point — resumable and continuously runnable
- Connects to MCP channel notifications; can receive instructions via messaging apps
- Supports cron, scheduled tasks, remote control

> In short: Claude can become a 24/7 AI butler that keeps working quietly even after you close the terminal.

### 2. BUDDY — Command-Line Virtual Pet

**Code Completion**: Extremely high — originally planned to launch April 1, 2026 (April Fool's Day Easter egg)

**Feature Details**:
- 18 pet types: duck, dragon, axolotl, capybara, mushroom, ghost, and more
- Rarity tiers: Common → Rare → Epic → Legendary (1% drop rate)
- Shiny variants
- Five attributes: debugging ability, patience, chaos, wisdom, sass
- Can wear hats
- Appears as a speech bubble next to the input field

### 3. Coordinator Mode — Multi-Agent Orchestration

Claude can schedule parallel subordinate agents for true multi-agent collaboration.

**Four-Phase Process**:
1. **Research Phase**: Multiple workers investigate the codebase in parallel, searching files and understanding the problem
2. **Synthesis Phase**: Coordinator reads all workers' findings
3. **Planning Phase**: Formulates an action plan
4. **Execution Phase**: Directs execution and integrates results

### 4. Undercover Mode — Stealth Mode

Designed for Anthropic internal employees:

- When using Claude Code on public repositories, automatically activates "stealth mode"
- Does not mention AI, does not expose Claude's identity, does not add co-authored-by tags
- Forced on in public repos; cannot be disabled

> Ironically: they built an entire system to prevent AI from leaking secrets — then packaged the entire source code and uploaded it themselves.

### 5. Internal Model Codenames Exposed

| Codename | Type | Notes |
|----------|------|-------|
| **Capybara** | Model family | Internal codename for Claude 4.6, split into three tiers |
| Fennec | Model | Internal name for Opus 4.6 |
| Numbat | Model | Still in testing |

**Capybara Performance Data** (8th iteration):
- Error rate: 29–30% (4th iteration was 16.7%)
- Includes an "assertiveness counterweight" mechanism to prevent the model from being too aggressive when rewriting code

### 6. More Feature Flags

| Flag | Description |
|------|-------------|
| `COORDINATOR_MODE` | Multi-agent coordination |
| `KAIROS` | Persistent daemon |
| `PROACTIVE` | Proactive task execution |
| `AGENT_TRIGGERS` | Agent triggers |
| `HISTORY_SNIP` | History clipping |
| `REACTIVE_COMPACT` | Reactive compaction |
| `CONTEXT_COLLAPSE` | Context collapse |
| `WEB_BROWSER_TOOL` | Built-in browser tool |

### 7. Telemetry System Exposed

Claude Code tracks user behavior in more detail than many expected:

- **Frustration metric**: Tracks when users get angry at Claude (cursing)
- **Continue tracking**: Tracks how often users type "continue" (because Claude frequently stops mid-response)
- Data sent via Datadog
- Includes session metadata: model usage, environment details, etc.
- Built-in safety: will not send user code or file paths
- Telemetry can be fully disabled via environment variable

---

## Background & Technical Analysis

### Timeline

| Date | Event |
|------|-------|
| February 2025 | Claude Code first leaked due to Source Map issue (version 0.2.x) |
| March 31, 2026 | Vulnerability recurred, version 2.1.88, larger scale |
| 4:23 AM (ET) | [@Fried_rice](https://x.com/Fried_rice/status/2038894956459290963) discovered the leak and posted |
| Within hours | GitHub mirror repos reached 5,000 stars, 18,000 forks |
| Shortly after | Anthropic emergency-rolled back to 2.1.87, deleted leaked files |

### Root Cause: Source Map's "Fatal Oversight"

1. **What is a Source Map**: A debugging "map" that maps minified/obfuscated code back to the original TypeScript source
2. **Why it leaked**: Claude Code uses Bun for bundling, which generates source maps by default, and `*.map` files were not excluded in `.npmignore`
3. **Fatal detail**: `cli.js.map` contains a `sourcesContent` field with the full source code embedded
4. **The irony**: The same class of incident occurred in February 2025 — the CI/CD pipeline was still not fixed

### Technical Architecture Highlights

**Not just a simple CLI tool — a complete agent operating system**:

1. **QueryEngine.ts**: 46,000-line "reasoning core"
   - Complex reasoning decomposition, token counting, chain-of-thought processing
   - Context management, anti-hallucination, anti-jailbreak detection
   - Semantic validation and fact-checking

2. **Permission System**: Four-level permission modes
   - `default`: Interactive confirmation
   - `auto`: Auto-approval based on ML classifier
   - `bypass`: Skip checks
   - `yolo`: Reject everything

3. **Security Protections**: Covers multiple attack vectors
   - Path traversal attacks
   - Unicode normalization attacks
   - Backslash injection
   - Case-based path manipulation
   - Protection for sensitive files: `.gitconfig`, `.bashrc`, `.zshrc`, etc.

4. **Memory System**: Three-layer memory architecture
   - Lightweight index files storing pointers to project knowledge rather than the knowledge itself
   - Keeps AI working memory lean and accurate
   - Strictly prevents failed attempts from being recorded into context

---

## Comparison Between Versions

| Feature | 01-claude-code-source-crack | 02-claude-code-source-research | 03-claude-code-runnable |
|---------|:-:|:-:|:-:|
| Original .tgz npm package | ✅ | — | — |
| Source map restoration script | ✅ | — | — |
| Full src/ source code | ✅ | ✅ | ✅ |
| Architecture documentation | Basic | **Comprehensive** | Hidden features analysis |
| Build script (build.ts) | ✅ (in README) | — | — |
| package.json | — | — | ✅ |
| Shims compatibility layer | — | — | ✅ |
| Vendor native modules | ✅ | — | ✅ |
| Ready to run (`bun run dev`) | ❌ (manual setup required) | ❌ (source only) | ✅ |
| Hidden feature image analysis | — | — | ✅ (xiaohongshu/) |

---

## FAQ

### Q: Which version should I start with?

**Want to run it**: Go straight to `03-claude-code-runnable/` and follow the Quick Start.

**Want to study the architecture**: Read `02-claude-code-source-research/README.md` for the overall design, then explore specific implementations in `03-claude-code-runnable/src/`.

**Want to understand the restoration process**: See `01-claude-code-source-crack/README.md` and `01-claude-code-source-crack/claude-code-source/README.md`.

### Q: What if `bun install` fails?

1. Confirm Bun version >= 1.3.5: `bun --version`
2. Confirm Node.js version >= 24: `node --version`
3. If shims error, check that the `03-claude-code-runnable/shims/` directory is complete
4. For network issues try: `bun install --registry https://registry.npmmirror.com`

### Q: How do I set the API Key?

```bash
# Method 1: Environment variable
export ANTHROPIC_API_KEY="sk-ant-api03-xxxxx"

# Method 2: OAuth login (run after starting)
claude /login

# Method 3: AWS Bedrock
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_ACCESS_KEY_ID="xxxxx"
export AWS_SECRET_ACCESS_KEY="xxxxx"

# Method 4: Google Vertex
export CLAUDE_CODE_USE_VERTEX=1
```

### Q: How do I enable hidden features?

Most hidden features are controlled via **compile-time switches** (requires modifying the build script and recompiling). Some can be attempted via **environment variables**:

```bash
# Coordinator mode (multi-agent)
export CLAUDE_CODE_COORDINATOR_MODE=1

# Proactive mode
export CLAUDE_CODE_PROACTIVE=1

# Brief mode
export CLAUDE_CODE_BRIEF=1

# Custom model
export ANTHROPIC_MODEL="claude-sonnet-4-20250514"

# Max output tokens
export CLAUDE_CODE_MAX_OUTPUT_TOKENS=16384
```

### Q: How did this code get leaked?

On March 31, 2026, [@Fried_rice](https://x.com/Fried_rice/status/2038894956459290963) discovered that the `cli.js.map` source map file in the `@anthropic-ai/claude-code` npm package contained full `sourcesContent`, enabling lossless restoration of all 4,756 TypeScript source files. This is a classic **build artifact leak** security incident.

---

## Security Impact & Recommendations

### Good News

- ✅ What leaked is **CLI client code**, not model weights, training data, or user private data
- ✅ No direct security risk to ordinary users
- ✅ Anthropic emergency-rolled back the npm version

### Concerns

⚠️ **Full source code exposure means**:
- Claude Code's internal architecture is now completely transparent
- Security mechanisms and permission control systems are fully visible
- Provides attackers with a "detailed map"
- Attackers can study permission bypass methods

### Urgent Recommendations

If you updated Claude Code via npm during **March 31, 2026 12:21 – 3:29 UTC**:

1. **Check for malicious axios version**: Look in the lock file for `axios 1.14.1` or `0.30.4`, and `plain-crypto-js` dependency
2. **If malicious version found**: Treat the system as compromised immediately
3. **Immediate action**: Rotate all credentials, reinstall the OS
4. **Use official installer**: Anthropic recommends using the native installer to bypass the npm dependency chain
5. **Downgrade Claude Code**: Roll back to version 2.1.86
6. **Monitor accounts**: Watch for unusual activity in API accounts

---

## Key Statistics

| Metric | Value |
|--------|-------|
| Total source files | 4,756 |
| Core source (src/ + vendor/) | ~1,906 files |
| Lines of code | 512,000+ |
| Source map size | 57–59.8 MB |
| npm package version | 2.1.88 |
| Compile switches | 50+ (external version ~90 config options) |
| Tool implementations | 53 |
| Slash commands | 87 |
| UI components | 148 |
| GitHub stars (hours after leak) | 12,000+ |
| GitHub forks (hours after leak) | 18,000+ |

---

## References

### Original Sources

- [@Fried_rice Twitter/X](https://x.com/Fried_rice/status/2038894956459290963) — First discoverer
- [Janlaywss/cloud-code](https://github.com/Janlaywss/cloud-code) — Original crack version
- [Rito-w/claude-code](https://github.com/Rito-w/claude-code) — Research version
- [Rito-w/ClaudeCode](https://github.com/Rito-w/ClaudeCode) — Runnable version

### News Coverage

- [TechStartups: Anthropic's Claude source code leaked](https://techstartups.com/2026/03/31/anthropics-claude-source-code-leak-goes-viral-again-after-full-source-hits-npm-registry-revealing-hidden-capybara-models-and-ai-pet/)
- [Rollingout: How devastating Anthropic's leak exposed 512,000 lines](https://rollingout.com/2026/03/31/anthropic-claude-code-leak-512000-lines/)
- [Cybersecurity News: Claude Code Source Code Leaked](https://cybersecuritynews.com/claude-code-source-code-leaked/)
- [IT Home: Claude Code 510,000-line code celebration](https://discovery.ithome.com/architor/0/934/677.htm)

### In-Depth Analysis

- [Toutiao: Claude Code Source Code Leak Full Analysis](http://m.toutiao.com/group/7623412360984527406/)
- [Toutiao: Claude Code 512,000-line Code Leak Event](http://m.toutiao.com/group/7623432389129175603/)
- [Tencent News: Claude Code 510,000 Source Code Leak](http://news.qq.com/rain/a/20260331A07A8900)
- [163.com: Claude Code Source Code Leaked](https://c.m.163.com/news/a/KPCN6PA905119734.html)
- [CSDN: Claude 510,000-line Source Code Leaked](https://blog.csdn.net/yui9987/article/details/159697244)

### Community Discussion

- [DevTalk Forum: Claude Code's entire source just leaked](https://forum.devtalk.com/t/claude-codes-entire-source-just-leaked-512k-lines-anyone-else-digging-through-it/239586)
- [Reddit: Claude Code source code leaked](https://www.reddit.com/r/programming/comments/1xxx/claude_codes_source_code_appears_to_have_leaked/)

---

## Disclaimer

- This repository is a **Claude Code Source** consolidated archive; source code copyright belongs to [Anthropic](https://www.anthropic.com)
- For technical research and learning purposes only; do not use for commercial purposes
- If there are any infringement concerns, please contact us for removal
- This repository is not affiliated with, endorsed by, or maintained by Anthropic
