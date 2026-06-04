# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate && npx prisma migrate dev
```

## Architecture

UIGen is a Next.js 15 App Router app where users chat with an AI to generate React components that render in a live preview iframe.

### Request flow

1. User sends a message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The route streams a response via Vercel AI SDK (`streamText`) with two tools: `str_replace_editor` and `file_manager`
3. Tool calls are forwarded to the client via the data stream
4. The client-side `FileSystemContext` intercepts tool calls via `onToolCall` and applies mutations to the `VirtualFileSystem`
5. When files change, `PreviewFrame` recompiles them using Babel standalone and renders them inside a sandboxed iframe

### Virtual file system

`src/lib/file-system.ts` — `VirtualFileSystem` is an in-memory tree structure (no disk writes). Files serialize to/from `Record<string, FileNode>` for persistence in the Prisma `Project.data` JSON column and for sending as request body to the chat API on each turn.

### Preview pipeline

`src/lib/transform/jsx-transformer.ts` — `createImportMap()` transforms every `.jsx`/`.tsx`/`.js`/`.ts` file with `@babel/standalone` and creates blob URLs. Third-party imports (non-relative, non-`@/`) are resolved to `https://esm.sh/<package>`. The `@/` alias maps to the virtual root `/`. Missing local imports get placeholder modules instead of erroring. The final HTML is injected into the iframe as `srcdoc`.

### AI provider

`src/lib/provider.ts` — `getLanguageModel()` returns either `anthropic("claude-3-7-sonnet-latest")` (when `ANTHROPIC_API_KEY` is set) or a `MockLanguageModel` that generates static counter/form/card components. The mock is used when the env var is absent so the app works out of the box.

### Auth

JWT-based, stored in an httpOnly `auth-token` cookie. Server-only helpers in `src/lib/auth.ts` (`createSession`, `getSession`, `deleteSession`, `verifySession`). Anonymous work (messages + file system state) is preserved in `sessionStorage` via `src/lib/anon-work-tracker.ts` and can be saved to a project on sign-up.

### Data model

Prisma + SQLite (`prisma/dev.db`). Two models: `User` (email/password with bcrypt) and `Project` (stores serialized `messages` and `data` as JSON strings). Prisma client is generated to `src/generated/prisma/`.

### Context providers

- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — owns the `VirtualFileSystem` instance and exposes mutations; handles AI tool calls
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, serializes the file system into each request body, and tracks anonymous work

### AI tools available to the model

- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/str_replace/insert operations on the virtual FS
- `file_manager` (`src/lib/tools/file-manager.ts`) — delete/rename/list operations

### Key constraints

- Every generated project must have a `/App.jsx` default export as the entry point
- All inter-file imports inside generated code use the `@/` alias (e.g. `@/components/Button`)
- Tailwind CSS (loaded from CDN in the iframe) is the only styling mechanism; no hardcoded styles
- CSS files in the virtual FS are injected as `<style>` tags; CSS imports are stripped from JS before Babel transform
