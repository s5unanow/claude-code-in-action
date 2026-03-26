# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

UIGen is an AI-powered React component generator with live in-browser preview. Users describe components in a chat interface, and an AI (Claude via Vercel AI SDK) generates React code that renders in a sandboxed iframe — all without writing files to disk.

## Commands

```bash
npm run setup          # Install deps + generate Prisma client + run migrations
npm run dev            # Dev server with Turbopack (localhost:3000)
npm run build          # Production build
npm run lint           # ESLint
npm test               # Vitest (watch mode)
npx vitest run         # Single test run
npx vitest run src/lib/__tests__/file-system.test.ts  # Single test file
npm run db:reset       # Reset SQLite database
```

The dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` (already in npm scripts) to fix Node.js 25+ SSR issues with `globalThis.localStorage/sessionStorage`.

## Architecture

### AI Chat Flow

1. User sends message via `ChatProvider` (`src/lib/contexts/chat-context.tsx`) which wraps Vercel AI SDK's `useChat`
2. Request hits `POST /api/chat` (`src/app/api/chat/route.ts`) with message history + serialized virtual file system
3. The route uses `streamText` with two tools the AI can call:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/replace/insert operations on virtual files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete virtual files
4. Tool calls stream back to the client; `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`) applies them to the client-side VFS
5. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) detects VFS changes, transforms JSX via Babel standalone, builds an import map with blob URLs (+ esm.sh for third-party deps), and renders in a sandboxed iframe

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is the core data structure — a tree of `FileNode` objects stored in a `Map<string, FileNode>`. It exists both server-side (in the chat route, reconstructed per request) and client-side (in React context). All file paths are absolute from root `/`. The VFS serializes to/from plain objects for JSON transport.

### Preview Pipeline

`src/lib/transform/jsx-transformer.ts` handles the entire preview build:
- Transforms JSX/TSX files with `@babel/standalone`
- Creates blob URLs for each transformed file
- Builds an ES module import map (`@/` aliases resolve to root `/`)
- Third-party imports resolve via `esm.sh`
- CSS files are collected into a `<style>` block
- Missing local imports get placeholder modules
- The entry point is `/App.jsx` (the AI's system prompt enforces this)

### Provider/Mock System

`src/lib/provider.ts` — if `ANTHROPIC_API_KEY` is set, uses `claude-haiku-4-5` via `@ai-sdk/anthropic`. Otherwise, falls back to `MockLanguageModel` which returns canned component responses (counter/form/card based on user prompt keywords). Mock mode limits `maxSteps` to 4.

### Auth & Data Persistence

- JWT-based auth using `jose` (not NextAuth), stored in httpOnly cookies (`src/lib/auth.ts`)
- Server actions for signUp/signIn/signOut in `src/actions/index.ts`
- Prisma with SQLite (`prisma/dev.db`); Prisma client generates to `src/generated/prisma`
- Authenticated users get projects persisted (messages + VFS data as JSON blobs in the `Project` model)
- Anonymous users can use the app without auth; their work is tracked in `sessionStorage` (`src/lib/anon-work-tracker.ts`)

### Page Routing

- `/` — anonymous users see `MainContent` directly; authenticated users redirect to their most recent project (or create one)
- `/[projectId]` — loads saved project for authenticated users; redirects unauthenticated users to `/`

## Key Conventions

- UI components use shadcn/ui (new-york style) at `src/components/ui/`, configured via `components.json`
- Path alias `@/*` maps to `./src/*`
- Tailwind CSS v4 with `@tailwindcss/postcss`
- Tests use Vitest + React Testing Library + jsdom
- The AI system prompt (`src/lib/prompts/generation.tsx`) requires all generated projects to have a root `/App.jsx` entry point and use `@/` import aliases

## Shell Commands
Always run commands directly without prepending `cd` to the project root. The working directory is already set to the project root.
