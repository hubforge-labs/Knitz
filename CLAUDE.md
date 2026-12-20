# Project Instructions: AI Account Hub

## Tech Stack
- JavaScript (ES2022) with Node.js, running in Electron
- Build: esbuild, electron-builder, c8
- Type checking: TypeScript (opt-in JSDoc via `// @ts-check`)
- Testing: Node.js built-in test runner (`node --test`)

## Code Style
- Use `'use strict';` at the top of every file
- 2-space indentation
- Single quotes for strings
- Keep functions small and single-purpose; comment non-obvious reasons
- Handle errors in async functions and IPC handlers

## Testing
- Run tests: `npm test`
- Coverage: `npm run coverage` (fails if below `.c8rc.json` floor)
- Type check: `npm run typecheck`
- Test files: `*.test.js` in `test/` directory

## Build & Run
- Dev: `npm start` (Electron app)
- Build preload: `npm run build:preload`
- Build installer: `npm run dist:win`, `npm run dist:linux`, `npm run dist:mac`
- Check syntax: Run the syntax check command from CI

## Project Structure
| Directory | Purpose |
|-----------|---------|
| `src/main.js` | Electron main process, IPC handlers |
| `src/store.js` | Account CRUD, usage tracking, cooldowns |
| `src/context-engine.js` | Projects, shared context, handoff storage |
| `src/agent/` | Project Agent module (controller, session, tools) |
| `src/handoff/` | Cross-AI context compilation utilities |
| `src/providers/` | AI provider mappings (selectors, requests) |
| `src/ui/` | Renderer process (HTML, CSS, JS for shell UI) |
| `test/` | Unit tests |

## Conventions
- **IPC naming**: Use `createGuardedIpc()` in `registerIpcHandlers()` - never use `ipcMain` directly
- **Channel names**: `hub:*` for shell UI, `ai-view:*` for AI views
- **Preload rules**: `src/preload-ai.js` and its imports must NOT use Node built-ins (`fs`, `path`, etc.) - runs in Chromium sandbox
- **File paths**: Keep cross-platform (Windows, Linux, macOS)
- **Branch naming**: `feat/description` or `fix/description`
- **Commits**: Use Conventional Commits format

## Key Files to Know
- `PROVIDERS` object in `src/store.js` - defines all supported AI services (claude, gpt, gemini, deepseek, qwen, grok)
- `SELECTORS` in `src/providers/selectors.js` - CSS selectors for each AI site page
- `isSignedIn()` - check authentication status for a provider
- `context-engine.js` - manages Projects (persistent work) and Ephemeral sessions (current chat)
- `src/web-security.js` - navigation guards, permission policies for AI views
- `src/ipc-guard.js` - enforces sender checks for IPC channels

## Data Model
- **Accounts**: Managed by `AccountStore`, stored in `state.json`
- **Projects**: Persistent projects with turns, artifacts, tool calls stored in `projects-state.json`
- **Partitions**: Each account gets `persist:acct_<id>` session partition for isolated cookies
- **Views**: LRU pool of max 8 `WebContentsView` instances for AI pages

## When AI sites change pages
1. Open `src/providers/selectors.js` and find the broken feature (composer, userMessage, sendButton, etc.)
2. Add new selector at the **front** of its list in the provider's array
3. Run tests and verify on real site
4. Do not edit `src/preload-ai.js` directly - it's bundled from the registry