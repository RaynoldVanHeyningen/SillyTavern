# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SillyTavern is an LLM frontend for power users. It is an Express.js server with a vanilla JavaScript (jQuery) single-page frontend. Licensed under AGPL-3.0.

## Commands

```bash
npm start                  # Start the server (node server.js)
npm run lint               # Run ESLint across src/, public/, and root JS
npm run lint:fix           # Auto-fix lint errors

# Tests (run from /tests directory, has its own package.json)
cd tests && npm test                # Run all tests (unit + e2e)
cd tests && npm run test:unit       # Jest unit tests only
cd tests && npm run test:e2e        # Playwright e2e tests only
# Single test file:
cd tests && node --experimental-vm-modules node_modules/jest/bin/jest.js --config jest.config.json util.test.js
```

## Architecture

### Server (Node.js, ES modules)

- **Entry point**: `server.js` → `src/server-main.js` → `src/server-startup.js`
- **Endpoints**: `src/endpoints/` — each file exports an `express.Router()`, mounted in `server-startup.js::setupPrivateEndpoints()` at `/api/{resource}/`
- **LLM backends**: `src/endpoints/backends/` — chat-completions, text-completions, kobold
- **Middleware**: `src/middleware/` — auth, CORS, whitelist, caching, file validation
- **Vector embeddings**: `src/vectors/` — 9 provider implementations (OpenAI, Google, Ollama, Cohere, etc.)
- **Configuration**: `config.yaml` with env var overrides (`SILLYTAVERN_*` prefix) and CLI args

### Frontend (Vanilla JS + jQuery SPA)

- **Entry point**: `public/index.html` loading `public/script.js`
- **Modules**: `public/scripts/` — core UI logic, chat, characters, prompt management
- **Extensions**: `public/scripts/extensions/` — modular UI features (memory, TTS, stable-diffusion, vectors, translate, etc.)
- **Vendor bundle**: `public/lib.js` built by Webpack on startup, cached in `data/_webpack/`

### Plugin System

- **Server plugins**: `plugins/` directory, loaded by `src/plugin-loader.js`
  - Export `info` object, `init(router)` function, optional `exit()` cleanup
  - Routes mounted at `/api/plugins/{plugin-id}/`
  - Enabled via `enableServerPlugins` in config
- **Frontend extensions**: `public/scripts/extensions/` with manifest-based loading

### Data Storage

- User data in `./data/` (or `--dataRoot`), structured per-user with subdirectories for chats, characters, groups, settings, etc.
- JSON-based storage via `node-persist`

## Key Conventions

- **ES modules** throughout (`"type": "module"` in package.json). Node >= 18.
- **Formatting**: 4-space indent, single quotes, semicolons required, trailing commas in multiline, 1TBS brace style. Run `npm run lint` to verify.
- **Naming**: kebab-case files, camelCase functions, PascalCase classes, UPPER_CASE constants.
- **Endpoint pattern**: Create a new file in `src/endpoints/` exporting `express.Router()`, register in `server-startup.js`.
- **PR target**: `staging` branch (99% of contributions). `release` only for hotfixes/README updates.
- **PR size**: Soft limit of 200 lines changed per PR.
