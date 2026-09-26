# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CanvaCodeCraft is an **Ink Game Creator** - a visual game development tool for creating interactive fiction games using the Ink scripting language. It provides a drag-and-drop canvas interface combined with an Ink script editor, allowing users to create narrative-driven games with visual UI elements.

### Core Features
- Visual canvas for placing game elements (buttons, text, images)
- Monaco-based Ink script editor with syntax highlighting and validation
- Scene management system
- Game preview with live Ink story execution
- Export to multiple formats (JSON, Ink, HTML, ZIP)
- Persistent game storage via PostgreSQL

## Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for bundling and dev server
- **TailwindCSS** for styling
- **shadcn/ui** (Radix UI) for components
- **TanStack Query** for data fetching
- **react-dnd** for drag-and-drop functionality
- **Monaco Editor** for the code editor
- **inkjs** for Ink script compilation and execution
- **wouter** for client-side routing

### Backend
- **Express.js** with TypeScript
- **Drizzle ORM** for database operations
- **Neon PostgreSQL** (serverless) for storage
- **Archiver** for ZIP file generation
- **Zod** for schema validation

## Directory Structure

```
CanvaCodeCraft/
├── client/                    # Frontend application
│   ├── index.html            # Entry HTML file
│   └── src/
│       ├── App.tsx           # Root component with routing
│       ├── main.tsx          # React entry point
│       ├── index.css         # Global styles
│       ├── components/
│       │   ├── auth-gate.tsx # Password gate wrapping the app (see server/auth.ts)
│       │   ├── canva/        # Canva connect button + asset picker dialog
│       │   ├── canvas/       # Visual game canvas (drag-drop target)
│       │   ├── editor/       # Monaco-based Ink script editor
│       │   ├── export/       # Export dialog with multiple formats
│       │   ├── library/      # Component library (draggable elements)
│       │   ├── preview/      # Game preview with Ink execution
│       │   ├── properties/   # Element property editor
│       │   └── ui/           # shadcn/ui components
│       ├── hooks/            # Custom React hooks
│       ├── lib/
│       │   ├── ink-language.ts   # Monaco Ink language registration
│       │   ├── ink-utils.ts      # Ink script utilities
│       │   ├── queryClient.ts    # TanStack Query config
│       │   ├── scene-utils.ts    # Pure scene/element array helpers
│       │   └── utils.ts          # General utilities (cn helper)
│       └── pages/
│           ├── workspace.tsx # Main workspace page
│           └── not-found.tsx # 404 page
├── server/                    # Backend application
│   ├── index.ts              # Express server entry point (session + auth wiring)
│   ├── auth.ts               # Shared-password login/session middleware
│   ├── canva.ts              # Canva OAuth (PKCE) + REST API client
│   ├── routes.ts             # API route definitions
│   ├── storage.ts            # Database storage layer
│   ├── db.ts                 # Database connection
│   └── vite.ts               # Vite dev server integration
├── shared/
│   └── schema.ts             # Shared types and Drizzle schema
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.ts
└── drizzle.config.ts
```

## Key Concepts

### Game Elements
Defined in `shared/schema.ts`:
- **GameElement**: Visual element on canvas with `id`, `type`, `x`, `y`, `width`, `height`, `properties`
- **Element Types**: `button`, `text`, `image`
- **ElementProperties**: `text`, `fontSize`, `color`, `imageUrl`, `onClick`, `inkVariable`

### Scenes
Games consist of multiple scenes, each containing game elements. The canvas shows one scene at a time.

### Ink Integration
- Elements can bind to Ink variables via `inkVariable` property (for dynamic content)
- Buttons can trigger Ink functions via `onClick` property
- The preview component executes Ink stories using `inkjs`

## Development Commands

```bash
# Start development server (frontend + backend)
npm run dev

# Type checking
npm run check

# Build for production
npm run build

# Run production build
npm start

# Push database schema changes
npm run db:push

# Tests (Vitest)
npm test                                        # run all once
npm run test:watch                              # watch mode
npx vitest run client/src/lib/ink-utils.test.ts # single file
npx vitest run -t "some test name"              # single test by name
```

`npm run check` is plain `tsc` (whole project, no emit). There is no linter.
The dev server needs `DATABASE_URL`, `APP_PASSWORD` and `SESSION_SECRET` set
(e.g. in `.env`) or it throws at boot.

## Architecture Notes

Things that span multiple files and aren't obvious from any one of them:

- **One process serves everything.** `server/index.ts` runs Express and, in
  development, mounts Vite as middleware (`server/vite.ts`); in production it
  serves `dist/`. The port is hardcoded to 5000.
- **Auth ordering matters.** `server/index.ts` registers `/api/auth/*`
  (`server/auth.ts`) *before* `app.use("/api", requireAuth)`, then calls
  `registerRoutes`. Every other `/api` route is therefore session-gated; a new
  public endpoint has to be registered before that `requireAuth` line. The
  client-side counterpart is `components/auth-gate.tsx`, which wraps the app in
  `App.tsx`.
- **Sessions are in-memory** (`memorystore`), so every server restart logs
  everyone out. `connect-pg-simple` and `passport` are installed but unused.
- **Startup recovery.** On boot `storage.recoverInterruptedExportJobs()` runs
  before routes are registered, to fix up zip export jobs left `processing` by
  a crash.
- **Export jobs are dual-path.** The client (`components/export/index.tsx`)
  generates every format's file content and POSTs it to `/api/exports`. For
  json/ink/html the server validates, stores base64 in `exportJobs`, and
  returns 201 already `completed`. For zip it validates filenames against
  `ALLOWED_ZIP_FILENAMES`, returns 202, and builds the archive in the
  background with `archiver`; the client polls `GET /api/exports/:id`. The
  JSON body limit is raised to 60mb in `server/index.ts` to fit this.
- **Canva OAuth state is in-memory.** `server/canva.ts` keeps PKCE
  verifiers in a process-local `Map` (10 min TTL), so an OAuth flow started
  before a restart can't complete. Tokens live in the single-row
  `canvaConnections` table.
- **`@shared/schema` is the contract.** Types, Zod insert schemas (via
  `drizzle-zod`) and Drizzle tables are all defined once in
  `shared/schema.ts` and imported by both client and server.

## API Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Body `{ password }`; sets `session.authenticated` (public) |
| POST | `/api/auth/logout` | Destroys the session (public) |
| GET | `/api/auth/status` | `{ authenticated }` (public) |
| GET | `/api/games` | List all games |
| GET | `/api/games/:id` | Get specific game |
| POST | `/api/games` | Create new game |
| PATCH | `/api/games/:id` | Update game |
| GET | `/api/elements` | Get game element library |
| POST | `/api/exports` | Create an export job (json/ink/html complete immediately, zip processes in the background) |
| GET | `/api/exports/:id` | Get export job status |
| GET | `/api/exports/:id/download` | Download a completed export's file |
| GET | `/api/games/:gameId/exports` | List export history for a game |
| GET | `/api/canva/status` | Whether the Canva integration is connected |
| GET | `/api/canva/oauth/start` | Redirects to Canva's OAuth consent screen |
| GET | `/api/canva/oauth/callback` | OAuth redirect target; exchanges the code for tokens |
| POST | `/api/canva/disconnect` | Clears the stored Canva connection |
| GET | `/api/canva/assets` | Browse a Canva folder for images (`?folder=root\|<folderId>`) |
| POST | `/api/canva/assets/:assetId/import` | Downloads a Canva asset and persists it locally |
| GET | `/api/canva/imported/:id` | Serves a previously imported Canva asset's image bytes |

## Database Schema

```typescript
// Games table
games {
  id: serial (primary key)
  name: text
  scenes: jsonb (Scene[])
  inkScript: text
}

// Game elements library table
gameElements {
  id: serial (primary key)
  type: text ("button" | "text" | "image")
  properties: jsonb (ElementProperties)
}

// Export jobs table (export history + async zip processing)
exportJobs {
  id: serial (primary key)
  gameId: integer (nullable)
  format: text ("json" | "ink" | "html" | "zip")
  status: text ("pending" | "processing" | "completed" | "failed")
  fileName: text
  mimeType: text
  fileData: text (base64, set once completed)
  errorMessage: text (nullable)
  createdAt: timestamp
  completedAt: timestamp (nullable)
}

// Canva OAuth connection (single row - no multi-user auth exists yet)
canvaConnections {
  id: serial (primary key)
  accessToken: text
  refreshToken: text
  scope: text
  expiresAt: timestamp
  canvaUserId: text (nullable)
  connectedAt: timestamp
}

// Imported Canva assets (downloaded once since Canva's thumbnail URLs
// expire after ~15 minutes; served back via /api/canva/imported/:id)
canvaAssets {
  id: serial (primary key)
  canvaAssetId: text
  name: text
  mimeType: text
  fileData: text (base64)
  importedAt: timestamp
}
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string (Neon) | Yes |
| `APP_PASSWORD` | Shared password gating access to the whole app (no per-user accounts exist) | Yes |
| `SESSION_SECRET` | Random string used to sign session cookies | Yes |
| `CANVA_CLIENT_ID` | Canva integration's Client ID (Developer Portal → your integration → Configuration) | Only for Canva asset import |
| `CANVA_CLIENT_SECRET` | Canva integration's Client Secret | Only for Canva asset import |
| `CANVA_REDIRECT_URI` | Overrides the auto-computed OAuth redirect URI (`<request origin>/api/canva/oauth/callback`). Set this if the app runs behind a proxy that changes the scheme/host Express sees. | No |

### Setting up the Canva integration
1. In the [Canva Developer Portal](https://www.canva.com/developers/), open your integration's **Configuration** and set scopes to `asset:read` and `folder:read`.
2. Under **Authentication**, add a redirect URI for each environment you'll use:
   - Local dev: `http://localhost:5000/api/canva/oauth/callback`
   - Production: `https://<your-deployed-domain>/api/canva/oauth/callback`
3. Copy the Client ID and Client Secret into `CANVA_CLIENT_ID` / `CANVA_CLIENT_SECRET` in your deployment's environment/secrets (not committed to the repo).
4. Click "Connect Canva" in the app header to start the OAuth flow.

## Code Conventions

### TypeScript
- Use strict mode (enabled in tsconfig)
- Prefer explicit types for function parameters
- Use Zod schemas for validation

### React Patterns
- Functional components with hooks
- TanStack Query for server state
- Local state with `useState` for UI state
- Custom hooks in `hooks/` directory

### Styling
- TailwindCSS utility classes
- `cn()` helper for conditional classes (`lib/utils.ts`)
- CSS variables for theming (defined in `index.css`)
- shadcn/ui components for consistent UI

### Path Aliases
- `@/*` → `client/src/*`
- `@shared/*` → `shared/*`

## Key Files to Understand

1. **`client/src/pages/workspace.tsx`**: Main application state management, orchestrates all panels
2. **`client/src/components/canvas/index.tsx`**: Drag-drop target, scene rendering
3. **`client/src/components/preview/index.tsx`**: Ink story execution and game preview
4. **`client/src/components/export/index.tsx`**: Multi-format export functionality
5. **`client/src/lib/ink-utils.ts`**: Ink script parsing and boilerplate generation
6. **`shared/schema.ts`**: All TypeScript types and database schema
7. **`server/storage.ts`**: Database operations interface

## Common Tasks

### Adding a New Game Element Type
1. Update `ElementProperties` type in `shared/schema.ts`
2. Add rendering logic in `canvas/index.tsx`
3. Add property controls in `properties/index.tsx`
4. Update preview rendering in `preview/index.tsx`
5. Update HTML export generation in `export/index.tsx`

### Adding a New API Endpoint
1. Add route handler in `server/routes.ts`
2. Add storage method in `server/storage.ts` if needed
3. Create mutation/query hook in the client component

### Modifying Ink Integration
1. `lib/ink-utils.ts` - Ink script parsing utilities
2. `lib/ink-language.ts` - Monaco editor language support
3. `components/editor/index.tsx` - Editor configuration
4. `components/preview/index.tsx` - Ink story execution

## Testing Approach
Tests use Vitest, configured in `vitest.config.ts`.

```bash
npm test          # run once
npm run test:watch
```

- Place `*.test.ts`/`*.test.tsx` files alongside the source they cover.
- Client component tests use `@testing-library/react` under the default `jsdom` environment.
- Server-side test files that don't touch the DOM should opt into the `node`
  environment with a `// @vitest-environment node` comment at the top of the
  file (see `server/canva.test.ts`) rather than adding more entries to a
  global environment-matching config.
- `storage.ts` isn't unit-tested yet — it imports the Neon `db` singleton
  directly rather than accepting an injectable database, so exercising it
  currently means pointing `DATABASE_URL` at a real (or local) Postgres
  instance, as was done manually to verify the export-jobs and Canva
  features. Making it testable in-process would mean refactoring
  `DatabaseStorage` to accept the drizzle instance via constructor
  injection (e.g. defaulting to the production singleton, overridable with
  an in-memory Postgres like `@electric-sql/pglite` in tests) — a real
  design decision, not done as a drive-by.
- Test Ink parsing utilities in isolation (see `client/src/lib/ink-utils.test.ts`).

## Security Considerations
- ZIP export validates filenames against allowlist
- HTML export escapes user content (`escapeHtml`, `escapeAttr` functions) and
  JSON-embeds the Ink script with `<` escaped so it can't break out of the
  `<script>` tag
- API input validation using Zod schemas (note: `PATCH /api/games/:id`
  currently passes `req.body` straight to `storage.updateGame` with no Zod
  check, unlike `POST /api/games`)
- The whole app is gated behind a single shared password (`APP_PASSWORD`,
  `server/auth.ts`) rather than per-user accounts - there is no multi-tenant
  isolation, so anyone with the password can see/edit all games and the
  single global Canva connection

## Build & Deployment
- Development: `npm run dev` runs both Vite and Express on port 5000
- Production: `npm run build` creates `dist/` with bundled frontend and server
- The server serves static files in production mode
- Database migrations via Drizzle Kit (`npm run db:push`)

## Notes for AI Assistants
- Always run `npm run check` after TypeScript changes
- The project uses ES modules (`"type": "module"` in package.json)
- Monaco editor is configured with custom Ink language support
- The inkjs library expects compiled Ink JSON, but this project compiles raw Ink scripts on the fly in the browser
- Export HTML includes an inline copy of inkjs from CDN for standalone playback
