# Cloud Code Cracked Version

## How to Compile and Run Locally?

See `claude-code-source/README.md`

## Source Code Restoration Method

```bash
# 1. Download the package from npm
npm pack @anthropic-ai/claude-code --registry https://registry.npmjs.org

# 2. Extract
tar xzf anthropic-ai-claude-code-2.1.88.tgz

# 3. Parse cli.js.map and write sourcesContent to original paths
node -e "
const fs = require('fs');
const path = require('path');
const map = JSON.parse(fs.readFileSync('package/cli.js.map', 'utf8'));
const outDir = './claude-code-source';
for (let i = 0; i < map.sources.length; i++) {
  const content = map.sourcesContent[i];
  if (!content) continue;
  let relPath = map.sources[i];
  while (relPath.startsWith('../')) relPath = relPath.slice(3);
  const outPath = path.join(outDir, relPath);
  fs.mkdirSync(path.dirname(outPath), { recursive: true });
  fs.writeFileSync(outPath, content);
}
"
```

The source map contains **4,756** source files and their complete source code (`sourcesContent`), enabling lossless restoration of all TypeScript/TSX original code.

## Directory Structure

```
.
├── src/                  # Core source code (1,902 files)
│   ├── main.tsx          # Application entry point
│   ├── Tool.ts           # Tool base class
│   ├── Task.ts           # Task management
│   ├── QueryEngine.ts    # Query engine
│   ├── commands.ts       # Command registry
│   ├── tools.ts          # Tool registry
│   ├── assistant/        # Session history management
│   ├── bootstrap/        # Bootstrap initialization
│   ├── bridge/           # Bridge layer (31 files)
│   ├── buddy/            # Sub-agent system (6)
│   ├── cli/              # CLI argument parsing and entry (19)
│   ├── commands/         # Slash command implementations (207)
│   ├── components/       # Terminal UI components, based on Ink (389)
│   ├── constants/        # Shared constants (21)
│   ├── context/          # Context management (9)
│   ├── coordinator/      # Agent coordinator (1)
│   ├── entrypoints/      # Various entry points (8)
│   ├── hooks/            # Lifecycle hooks (104)
│   ├── ink/              # Custom Ink terminal rendering engine (96)
│   ├── keybindings/      # Shortcut key management (14)
│   ├── memdir/           # Memory directory system (8)
│   ├── migrations/       # Data migrations (11)
│   ├── moreright/        # Permission system (1)
│   ├── native-ts/        # Native TS utilities (4)
│   ├── outputStyles/     # Output formatting (1)
│   ├── plugins/          # Plugin system (2)
│   ├── query/            # Query processing (4)
│   ├── remote/           # Remote execution (4)
│   ├── schemas/          # Data schema definitions (1)
│   ├── screens/          # Screen views (3)
│   ├── server/           # Server mode (3)
│   ├── services/         # Core services (130)
│   ├── skills/           # Skill system (20)
│   ├── state/            # State management (6)
│   ├── tasks/            # Task execution (12)
│   ├── tools/            # Tool implementations (184)
│   ├── types/            # TypeScript type definitions (11)
│   ├── upstreamproxy/    # Upstream proxy support (2)
│   ├── utils/            # Utility functions (564)
│   ├── vim/              # Vim mode (5)
│   └── voice/            # Voice input (1)
├── vendor/               # Internal vendor code (4 files)
│   ├── modifiers-napi-src/   # Key modifier native module
│   ├── url-handler-src/      # URL handling
│   ├── audio-capture-src/    # Audio capture
│   └── image-processor-src/  # Image processing
└── node_modules/         # Bundled third-party dependencies (2,850 files)
```

## Core Module Description

| Module | Files | Description |
|--------|-------|-------------|
| `utils/` | 564 | Utility functions — file I/O, Git operations, permission checks, Diff handling, etc. |
| `components/` | 389 | Terminal UI components, built on Ink (CLI version of React) |
| `commands/` | 207 | Slash command implementations, such as `/commit`, `/review`, etc. |
| `tools/` | 184 | Agent tool implementations — Read, Write, Edit, Bash, Glob, Grep, etc. |
| `services/` | 130 | Core services — API client, authentication, configuration, session management, etc. |
| `hooks/` | 104 | Lifecycle hooks — tool execution pre/post interception and permission control |
| `ink/` | 96 | Custom Ink rendering engine, including layout, focus management, rendering optimization |
| `bridge/` | 31 | Bridge layer — communication between IDE extensions and CLI |
| `skills/` | 20 | Skill loading and execution system |
| `cli/` | 19 | CLI argument parsing and startup logic |
| `keybindings/` | 14 | Keyboard shortcut binding and customization |
| `tasks/` | 12 | Background and scheduled task management |

## Statistics

| Metric | Value |
|--------|-------|
| Total source files | 4,756 |
| Core source code (src/ + vendor/) | 1,906 files |
| Third-party dependencies (node_modules/) | 2,850 files |
| Source Map size | 57 MB |
| Package version | 2.1.88 |
