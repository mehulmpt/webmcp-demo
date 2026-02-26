# WebMCP Demo

A demo application showcasing how AI models can interact with web applications through the [WebMCP](https://anthropic.com) (Web Model Context Protocol) API. Includes two todo list implementations — one client-side only, and one with full OAuth 2.1 authentication via [ScaleKit](https://scalekit.com).

## Prerequisites

- [Bun](https://bun.sh) runtime
- [Chrome Canary](https://www.google.com/chrome/canary/) with the WebMCP flag enabled (`chrome://flags/#web-mcp`)
- ScaleKit account (only for the authenticated demo)

## Quick Start

```bash
# Install dependencies
bun install

# Start the dev server
bun run dev
```

Open `http://localhost:3000` in Chrome Canary.

## Demos

### Simple WebMCP (`/simple.html`)

Client-side only — no backend or authentication required. Todos are stored in memory in the browser. WebMCP tools are registered directly via `navigator.modelContext.provideContext()`.

### WebMCP + ScaleKit Auth (`/scalekit.html`)

Full-stack demo with OAuth 2.1 (PKCE) authentication powered by ScaleKit. Todos are stored on the server and accessed through authenticated API endpoints. WebMCP tools call the backend API with Bearer token authorization.

Requires environment setup:

```bash
cp .env.example .env
```

Then fill in your ScaleKit credentials in `.env`:

```
SCALEKIT_ENVIRONMENT_URL=https://your-env.scalekit.com
SCALEKIT_CLIENT_ID=skc_...
SCALEKIT_CLIENT_SECRET=sk_...
SCALEKIT_RESOURCE_ID=res_...
```

## WebMCP Tools

Both demos register four tools that the AI can discover and call:

| Tool | Description |
|------|-------------|
| `listTodos` | List all todos |
| `addTodo` | Add a new todo (requires `title`) |
| `toggleTodo` | Toggle a todo's completion status (requires `id`) |
| `deleteTodo` | Delete a todo (requires `id`) |

## Project Structure

```
├── server.ts          # Bun HTTP server (OAuth flow, API routes, static files)
├── public/
│   ├── index.html     # Landing page
│   ├── simple.html    # Client-side WebMCP demo
│   ├── scalekit.html  # Authenticated WebMCP demo
│   ├── app.js         # ScaleKit demo logic (auth, API client, WebMCP)
│   └── style.css      # Shared dark theme styles
├── .env.example       # Environment variable template
├── package.json
├── tsconfig.json
└── eslint.config.js
```

## Scripts

```bash
bun run dev            # Start the dev server
bun run lint           # Run ESLint
bun run lint:fix       # Fix lint issues
bun run format         # Format with Prettier
bun run format:check   # Check formatting
bun run typecheck      # TypeScript type checking
```

## Tech Stack

- **Runtime:** Bun
- **Language:** TypeScript (strict mode)
- **Server:** Bun.serve() native HTTP
- **Auth:** OAuth 2.1 with PKCE via ScaleKit
- **Validation:** Zod
- **Frontend:** Vanilla HTML/CSS/JS
- **WebMCP:** `navigator.modelContext` API
