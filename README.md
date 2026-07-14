# Loopback

Reads your customer-support inbox and turns it into a product roadmap: prioritized bug tickets, feature requests, and a draft GitHub PR for the worst bug — each one citing the customers who reported it.

Built as an autonomous agent on [Tencent EdgeOne Makers](https://edgeone.ai/). One-click deploy, memory that survives across runs, and tools that actually execute.

## The problem

Customer intelligence dies in the support inbox. It's the same story at most product teams:

- A user hits a Safari-only login bug on Tuesday. Support replies "we're looking into it."
- Four more users hit the same bug that week. Each ticket is handled on its own.
- Nobody connects them. Engineering finds out on Friday, in a fire.
- The customer who wrote "this is our 5th ticket this week" quietly churns.

Tools like Zendesk, Intercom, and Jira Service Management are great at moving tickets around. They don't tell you what to build. Getting product signal out of ticket volume is still manual triage work, and most teams never get to it.

Loopback does that read-through for you.

## What it does

Loopback runs as a background agent. When new tickets arrive, it:

1. **Lists the inbox** and pulls the unread threads.
2. **Reads each email** one at a time, streaming its progress to the UI so you can watch it work.
3. **Clusters related complaints** using memory that persists across runs, so today's "Safari login broken" gets grouped with the same report from last week. This is the part a stateless chatbot can't do.
4. **Creates tickets** — one per cluster, tagged `bug`, `feature`, or `question`. Severity comes from cluster size (three or more reports makes it a P0), and each ticket cites its source emails.
5. **Drafts a GitHub PR** for the highest-severity bug, with proposed file changes linked back to the ticket.
6. **Writes a weekly report** — the top pain point in a sentence, plus counts.

A full run takes about 15 seconds on the seed data.

## Why EdgeOne Makers

A few things Loopback needs that a plain chat session can't provide:

- **Background execution.** The agent can run when mail arrives, not just when someone's typing at it. (Makers Agent Runtime)
- **Memory across runs.** Ticket history sticks around instead of resetting every session. (Blob-backed `context.store`)
- **Tool execution.** Opening issues and drafting PRs happens outside the conversation, in a sandbox.
- **One deploy, many users.** A deployed URL with per-user memory instead of a 1:1 chat.
- **Fast iteration.** `git push` and it's live in about 90 seconds.

## Architecture

**Frontend** — React + Vite + TypeScript. A two-panel dashboard with a live agent-activity card (spinner, current tool, elapsed timer, streaming narration), color-coded ticket cards, and a GitHub PR card.

**Backend** — OpenAI Agents SDK (TypeScript) on EdgeOne Makers Agent Runtime. Five tools: `list_inbox`, `read_email`, `create_ticket`, `create_github_pr`, `finalize_report`. Each call streams to the frontend over SSE, arguments included, so the UI can render what's happening.

**Memory** — `context.store.openaiSession(conversationId)` for per-run state and `context.store.appendMessage` for cross-run indexing, both on Makers Blob storage. No external database.

**Model** — `@makers/deepseek-v4-flash` via the EdgeOne Model Gateway. Swappable for any OpenAI-compatible provider through `AI_GATEWAY_BASE_URL`.

## Design

Editorial-meets-product: warm off-white background, near-black type, and a pastel palette for the taxonomy (pink for bugs, mint for features, yellow for questions, violet for weekly reports, charcoal for the PR card). Type is Inter with tight letter-spacing at display sizes. The rule is restraint — no gradients, no drop shadows on light surfaces. Tokens live in `DESIGN.md`.

## Layout

```
openai-agents-starter-node/
├── agents/
│   ├── _inbox.ts          # seed emails, clustered for the demo
│   ├── _tools.ts          # the 5 Loopback tools
│   ├── chat/index.ts      # POST /chat — SSE streaming
│   └── _sse.ts            # wire-format helpers
├── src/
│   ├── App.tsx            # dashboard + agent-activity + cards
│   ├── App.module.css     # design tokens
│   ├── inbox.ts           # frontend copy of the seed emails
│   └── api.ts             # SSE client
└── edgeone.json           # framework=openai-agents-sdk
```

## Running locally

```bash
npm install
npm run dev          # frontend
npm run dev:agents   # agents runtime (edgeone makers dev)
```

## Roadmap

- Real Gmail / Outlook / Slack ingestion over OAuth
- A real GitHub App (opened PRs, not drafts)
- The weekly digest as an actual email
- Multi-tenant deploys — one agent per team
- Taxonomy that adapts to each company's vocabulary, learned from PM edits

## Credits

Built at the Agent Forge Mini Hackathon in San Francisco (July 3, 2026, Digital Jungle SF), where it took **2nd place**.

**Source:** https://github.com/chuckabox/Loopback/
