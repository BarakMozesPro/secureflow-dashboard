# SecureFlow Dashboard — AI-Powered Security Operations Interface

![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?logo=typescript)
![License](https://img.shields.io/badge/License-Apache%202.0-green)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)

An AI-powered security operations dashboard with streaming chat, a rich artifact system, and full-stack authentication — built for security analysts who need fast, intelligent tooling.

## Architecture

```mermaid
graph TD
  A[Security Analyst] --> B[Next.js App]
  B --> C[Chat Engine]
  C --> D[AI SDK v6]
  D --> E[LLM Provider]
  B --> F[Artifact System]
  F --> G[Code Editor]
  F --> H[Document Editor]
  B --> I[Auth / NextAuth]
  B --> J[PostgreSQL / Drizzle]
```

## Features

- **Next.js 16 + React 19** with App Router and server components
- **Streaming AI chat** powered by Vercel AI SDK v6 — real-time responses with tool calling
- **Artifact system** — code (CodeMirror), text (ProseMirror), image, and sheet editors
- **NextAuth v5** authentication with login and registration flows
- **PostgreSQL + Drizzle ORM** for persistent chat history and document storage
- **25 Radix UI primitives** for a consistent, accessible design system
- **AI visualization components** — canvas, chain-of-thought, prompt input, reasoning display

## Quick Start

```bash
pnpm install
pnpm dev
```

> Requires a PostgreSQL database and an `AUTH_SECRET` environment variable. Copy `.env.example` to `.env.local` and fill in your values.

## Usage Example

```typescript
// Streaming chat with tool calling
const response = await fetch('/api/chat', {
  method: 'POST',
  body: JSON.stringify({
    messages: [
      { role: 'user', content: 'Analyze this suspicious log entry: ...' }
    ],
    selectedChatModel: 'gpt-4o',
  }),
});

// Handle streaming response
const reader = response.body?.getReader();
```

## Project Structure

```
secureflow-dashboard/
├── app/
│   ├── (auth)/          # NextAuth login & registration
│   └── (chat)/
│       └── api/chat/    # Streaming chat API route
├── artifacts/
│   ├── code/            # CodeMirror editor (client + server)
│   ├── text/            # ProseMirror editor (client + server)
│   ├── image/           # Image artifact client
│   └── sheet/           # Spreadsheet artifact (client + server)
├── components/
│   ├── ai-elements/     # AI visualization primitives
│   ├── ui/              # 25 Radix-based design system components
│   ├── chat.tsx         # Main chat interface
│   ├── artifact.tsx     # Artifact panel controller
│   └── app-sidebar.tsx  # Navigation sidebar
└── lib/
    ├── ai/
    │   ├── models.ts    # LLM model registry
    │   ├── prompts.ts   # System prompts (security ops framed)
    │   ├── providers.ts # AI provider configuration
    │   └── tools/       # AI tool definitions
    └── db/
        ├── schema.ts    # Drizzle ORM schema
        ├── queries.ts   # Database query helpers
        └── migrations/  # SQL migration files
```

## What I Learned

Building this project deepened my understanding of:

- **Streaming data patterns** — how Next.js App Router handles streaming responses and how the AI SDK bridges server-sent events to React state
- **Artifact systems** — splitting editor logic into client/server boundaries while keeping a shared type contract
- **AI tool calling** — defining typed tools that the LLM can invoke, then rendering their results as structured artifacts
- **Full-stack TypeScript** — end-to-end type safety from the database schema through the API to the React components

## Credit

Built upon **[Vercel AI Chatbot](https://github.com/vercel/chatbot)** by [Vercel](https://vercel.com), licensed under the [Apache 2.0 License](LICENSE).

## License

[Apache 2.0](LICENSE) — see LICENSE file for details.
