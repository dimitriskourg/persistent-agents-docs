# Design doc v0: our persistent agent

Five-minute read. Target: Cloudflare, Workers Paid plan. Built by Gymnasou Build or a T3 Code thread only when Dimitris decides.

## Goal

Proposal (your call): keep you learning backend and React during military service. One small task a day, track what sticks, adapt to what you miss.

| | |
|---|---|
| Target (guess) | 4 study sessions a week for 12 weeks |
| Metrics | Sessions done per week; accuracy per topic |
| Why this goal | It reuses your .NET coach almost as is, and the score is easy to measure |

## Shape

```
You (phone or Mac browser) --chat--> Worker (checks Cloudflare Access login)
    --same email only--> Agent DO (one per person, SQLite memory) --model calls--> AI Gateway -> Workers AI (DeepSeek V4.1 Flash)
Cron Trigger (nightly) --dream()--> Agent DO
```

Copy the session 7 pattern (agileactors/ai-trainings-chapter-web, branch cloudflare-ai-sessions, `src/session7-agent-dotnet-coach`): `AIChatAgent` Durable Object named by your Access email, Worker rejects any other name with 403. Swap the DeepSeek API for the Workers AI binding so the bill stays on Cloudflare. Keep the React/Vite chat UI; it doubles as React practice. Skip Think (experimental), Agent Memory (needs access) and Computer (preview) for now.

## Memory and dreaming

Five tables:

- **core**: a capped summary (about 60 lines / 2,000 chars) loaded every turn, as a note on your message so the system prompt stays cached, like the coach does today.
- **topics**: one note per subject, read with a `recall(topic)` tool only when relevant (OpenMausBot pattern).
- **events**: facts written by code, never by the model: sessions done, quiz results.
- **traces**: every turn's message, tool calls, reply, tokens and time.
- **journal**: every memory change with before and after, so any change can be undone.

Rule from OpenMausBot: keep a preference only if it can quote you; reject anything that looks like a secret.

Nightly dream:

1. **Cron fires.** `0 1 * * *` runs at 03:00 Athens in winter, 04:00 in summer (Cron Triggers run on UTC). CPU limit 15 min for hourly-or-slower crons.
2. **Read.** Worker `scheduled()` calls the DO's `dream()`: last 24 h of traces, the core summary and the topic list.
3. **Propose.** Cheap model returns JSON ops: add, update, archive, merge.
4. **Check in code.** Quote present, size cap kept, no secrets. Failing ops are dropped.
5. **Apply and tell.** Write ops plus journal rows; next chat opens with three lines on what changed. Run in dry-run mode for the first week.

## Observe

- An /admin page in the same app: last 50 traces, the memory journal, each night's dream diff, an undo button.
- Cloudflare agent tracing (17 Dec 2026): one trace per session that stays together across restarts, session replay and a trace waterfall in the Agents dashboard, OTel GenAI export. Prompts and tool output are recorded by default (`content: false` for metadata only). Needs an `otlp` binding (see milestone 1). Included on Workers Paid within the 50 GB ingest / 10 GB-month allowance (estimate).
- Workers Logs and Traces for errors and latency; AI Gateway logs every model call.
- Monday line: sessions this week and accuracy trend, against the target.
- LangSmith is optional: Developer plan is $0 for 1 seat and 5k traces a month if you want a trace UI later.

## Govern

- **Identity:** Cloudflare Access login, already set up for the coach; the DO name must match the signed-in email.
- **Actions:** v0 tools are read-only plus its own memory. Anything that leaves the app waits for an approve button, like the coach's quiz card.
- **Proactivity budget:** quiet by default. Any unsolicited message (none in v0) is capped at one per 24 h, written to a `proactivity` note before it is sent, waits 7 days after an unanswered offer, and stays quiet when unsure. Source: [LangChain patterns](https://www.langchain.com/blog/patterns-for-building-persistent-agents) · 19 Dec 2026. A heartbeat that nudges you is not in v0; the nightly Cron only dreams.
- **Spend:** AI Gateway rate limit as the circuit breaker. Careful with the Workers spending limit: it can stop every Worker on the account, and Gymnasou production runs on Cloudflare too.
- **Kill switch:** a `PAUSED` variable checked on every turn and every dream, plus removing the Cron Trigger.
- **Secrets and audit:** secrets live in Worker secrets or AI Gateway keys, never in memory. Traces plus journal are our audit log (LangSmith's audit logs are Enterprise only). Agent tracing records prompts and tool content by default, so keep secrets out of prompts too (or set `content: false`).

## Cost

Estimate assumes 30 turns a day at 8k input tokens (70% cached) and 500 output, plus a nightly dream of 30k in and 2k out.

| Piece | Price (Cloudflare docs, 9 Dec 2026) | Our use | Extra cost |
|---|---|---|---|
| Workers Paid subscription | $5/month minimum | Already paying | $0 extra |
| Worker requests + CPU | 10M requests, 30M CPU ms included | About 1k requests/month | $0 |
| Agent Durable Object (SQLite) | 1M requests, 400k GB-s, 5 GB-month included | About 2.3k GB-s/month | $0 |
| Cron Trigger (dreaming) | Included; up to 1,000 per account on Paid | 1 trigger | $0 |
| Workers AI, DeepSeek V4.1 Flash | 10k Neurons/day free, then $0.011 per 1k Neurons ($0.30/M in, $0.006/M cached, $1.20/M out) | About 4.7k Neurons/day | $0 (estimate; about $1.56/month without the free allowance) |
| AI Gateway | Core features free (analytics, caching, rate limits) | All model calls | $0 |
| Workers Logs + Traces | Paid: 50 GB ingest + 10 GB-month storage included | A few MB | $0 |
| Agent tracing (Agents dashboard) | Included in Workers observability on Paid (50 GB ingest, 10 GB-month); rates beyond not checked | Same volume as logs | $0 (estimate) |
| Browser Run | 10 h/month included, then $0.09/h | Not in v0 | $0 |

Total: about $0 a month on top of the $5 you already pay (estimate). Sources: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/), [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/), [AI Gateway pricing](https://developers.cloudflare.com/ai-gateway/reference/pricing/), [Observability pricing](https://developers.cloudflare.com/observability/pricing/), [Agent tracing](https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/) (17 Dec 2026).

## How it reaches the outside world (fetch, Browser Run, MCP, T3 Code)

Researched 9 Dec 2026. T3 Code source read at commit [590b24ce](https://github.com/pingdotgg/t3code/commit/590b24ce4dd309d8a2711f0da2fe1fa88aa3ba50) (9 Dec 2026), [pingdotgg/t3code](https://github.com/pingdotgg/t3code) (MIT).

| Way | What it is | Use for | Cost (docs, 9 Dec 2026) |
|---|---|---|---|
| `fetch()` in the Worker | Plain outbound HTTP from the agent's Worker or Durable Object. | APIs, feeds, webhooks | Counted in Workers requests and CPU (10M requests included): [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) |
| Browser Run | Headless browser the agent drives. | Sites with no API | 10 h/month included on Paid, then $0.09/h: [Browser Run pricing](https://developers.cloudflare.com/browser-run/pricing/) |
| MCP client | `addMcpServer(name, url, { transport })` connects the agent to a remote MCP server: `streamable-http` or `sse`, custom headers, OAuth supported. Headers are stored as plain text in the DO's SQLite. | Tools that live elsewhere (T3 Code, GitHub, ...) | SDK is free: [MCP client API](https://developers.cloudflare.com/agents/model-context-protocol/apis/client-api/) |
| T3 Code over MCP | T3 Code's own MCP server, reached through its tunnel. Details below. | Start and follow coding threads on the Mac | See options below |

### How T3 Code does it

- Open source, MIT. The MCP server is plain HTTP at `/mcp` on the T3 server (default port 3773): [config.ts](https://github.com/pingdotgg/t3code/blob/590b24ce/apps/server/src/config.ts) and [docs/user/outside-agents.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/outside-agents.md). The docs add clients with `--transport http`, so it is Streamable HTTP (guess; the doc does not use that word).
- It reaches the internet through **T3 Connect**: the host runs a managed `cloudflared` tunnel (outbound only, no open port) to a hostname Cloudflare allocates for it. T3's relay is a Cloudflare Worker that only brokers sign-in and tunnel setup; normal traffic goes straight from client to tunnel. See [06_t3-connect.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/internals/06_t3-connect.md), [ManagedEndpointRuntime.ts](https://github.com/pingdotgg/t3code/blob/590b24ce/apps/server/src/cloud/ManagedEndpointRuntime.ts), [alchemy.run.ts](https://github.com/pingdotgg/t3code/blob/590b24ce/infra/relay/alchemy.run.ts).
- Other routes it supports: LAN, Tailscale HTTPS, your own public URL, SSH ([remote-access.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/remote-access.md)). OAuth needs https or localhost, so plain-http LAN or Tailscale addresses cannot sign in.
- Auth: OAuth with PKCE (S256) on `/mcp`, stateless client registration, 60 s authorization codes. A human approves each new client (T3 Connect account, an authorized browser, or a one-time pairing code). The grant is Read only or a mode ceiling (Supervised, Full access); sign-ins last 30 days and can be revoked. An MCP client can reach only `/mcp`. Sources: [outside-agents.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/outside-agents.md), [McpOAuth.ts](https://github.com/pingdotgg/t3code/blob/590b24ce/apps/server/src/auth/McpOAuth.ts), [SECURITY.md](https://github.com/pingdotgg/t3code/blob/590b24ce/SECURITY.md).
- Cloud assistants need T3 Connect switched on for that machine. The host must stay awake; the background service (`t3 up`) keeps it running ([background-service.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/background-service.md)).
- **Grok Bot side:** the connector `t3code` shows as http transport, 62 tools, connected (connector status, 9 Dec 2026). I could not see its URL or login, and did not open the connector's secret files. Guess: it uses the T3 Connect address with OAuth, since the docs say cloud clients need T3 Connect.

### Options for our agent

| Option | How | Cost | Notes |
|---|---|---|---|
| 1. T3 Connect address + OAuth (smallest) | `addMcpServer("t3", "https://<address>/mcp")`; the agent returns an auth URL, you approve once. | Free Connect account links up to 3 hosts ([remote-access.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/remote-access.md)). Model calls as in the cost table. | Whether the Agents SDK OAuth flow completes against T3's approval page is untested (guess it works). Grant Read only first. |
| 2. Own tunnel + Access service token | cloudflared on the Mac to a hostname on your Cloudflare domain; Access app with a Service Auth policy; pass `CF-Access-Client-Id` and `-Secret` as `transport.headers`. | Tunnel free; Access free up to 50 users ([plans](https://www.cloudflare.com/plans/zero-trust-services/)). | Needs a domain on your account. T3 still wants its own OAuth on /mcp, so you stack two logins (guess: awkward). You cannot put Access in front of T3 Connect's hostname because T3 manages it (guess). |
| 3. Tailscale | Tailnet between Mac, Pi and other devices. | Personal plan free, up to 6 users ([pricing](https://tailscale.com/pricing)). | A Cloudflare Worker cannot join a tailnet (guess; not checked). Useful only if the agent itself runs on the Pi. |
| 4. T3 server on the Pi | Run `t3 up` headless on kourgiaPI so it is always on. | Free software; the Pi is already yours. | Guess: provider CLIs (Claude, Codex) must be installed and signed in on the Pi. Not tested. |

**Careful:** a T3 grant at Full access can run commands on the host without asking. Give our agent Read only or Supervised, and keep it out of v0 until the study-coach loop works.

Unverified: the Grok Bot connector's URL and login; that the Mac runs T3 Code; that an Agents SDK client can finish T3's OAuth approval; Tailscale from a Worker; the Pi option.

## Milestone 1: basic chat + memory

1. New repo of yours (not agileactors) from the session 7 coach; Workers AI instead of the DeepSeek API.
2. Add the five tables: core, topics, events, traces, journal.
3. Add the Cron Trigger and `dream()` in dry-run mode (proposals only).
4. Add /admin with traces, journal and undo.
5. Turn on agent tracing: enable it in Observability settings, add the `otlp` binding to the Worker and pass it to the framework's `tracing` option (agents 0.37.0, 17 Dec 2026; check that `AIChatAgent` takes it — guess it goes through AI SDK). Keep /admin for the journal and dream diffs.
6. Quiet by default: if a scheduled nudge is ever added, at most one unsolicited message per 24 h, logged in a `proactivity` note before sending (LangChain patterns, 19 Dec 2026). v0 sends none.
7. Use it for one week, then turn dry-run off.

**Done when:** a fresh chat after a week already knows last week's weak topic, you would accept most of the dream's proposals, and one session shows up as a single trace in the Agents dashboard. Sources: [Agent tracing changelog](https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/) · 17 Dec 2026 · [agents 0.37.0](https://github.com/cloudflare/agents/releases/tag/agents%400.37.0) · 15 Dec 2026 · [LangChain patterns](https://www.langchain.com/blog/patterns-for-building-persistent-agents) · 19 Dec 2026.

## Milestone 2: background tasks while you chat

Approved by Dimitris, 9 Dec 2026. Docs checked 9 Dec 2026.

1. **Chat DO replies at once.** The chat agent uses `AIChatAgent`, which persists messages in SQLite and broadcasts them over the WebSocket. A `start_research` tool adds a row to `tasks` and calls `this.runWorkflow("RESEARCH_WORKFLOW", { taskId, question })`, then the chat answers "started".
2. **Workflow runs the long work.** One research Workflow extending `AgentWorkflow`. Each `step.do` is durable and retries with exponential backoff by default. Steps can pause with `step.waitForEvent` (default 24 h).
3. **Result goes back to the chat DO.** Finish with `step.reportComplete(result)`: the chat DO's `onWorkflowComplete` runs, saves the result in `tasks`, and adds an assistant message with `persistMessages()` (saved and pushed, no model turn). If you are away, it waits in the chat history.
4. **Status and redirect.** The SDK already tracks each instance it started in `cf_agents_workflows` (queued, running, waiting, paused, complete, errored, terminated); `tasks` only adds our result. For redirect, send an event with `sendWorkflowEvent` that the Workflow checks between steps; stop it with `terminateWorkflow`.

| Piece | Price (Paid plan) | Our use (estimate) | Extra cost |
|---|---|---|---|
| Workflows steps | 500,000 steps/month included, then $0.80 per 100,000 | About 150 tasks/month × 6 steps = 900 | $0 |
| Workflows storage | 1 GB-month included, then $0.20/GB-month; state kept 7 days by default (up to 30) | Small results | $0 |
| Workflows requests + CPU | Shared with Workers: 10M requests, 30M CPU ms included | A few hundred | $0 |
| Chat DO | 1M requests, 400k GB-s, 5 GB-month SQLite included | Same DO as milestone 1 | $0 |
| Workers AI for research | 10k Neurons/day free, then $0.011 per 1k Neurons | About 5 tasks/day (estimate) | $0, shared daily free allowance (estimate) |

- Copy the finished result into `tasks`: Workflow instance state is deleted after the retention window (7 days on Paid by default).
- Smaller alternative: `startFiber()` runs background work inside the chat DO itself and survives eviction. The docs point to Workflows for work that should run on its own with per-step retries.
- **Done when:** you start a research task, keep chatting, and the result shows up in the chat, even if you closed the tab.
- Sources: [Agents: Run Workflows](https://developers.cloudflare.com/agents/agent-class/run-workflows/) · [Chat agents](https://developers.cloudflare.com/agents/agent-class/communication-channels/chat/chat-agents/) · [Fibers](https://developers.cloudflare.com/agents/agent-class/durable-execution/) · [Workflows pricing](https://developers.cloudflare.com/workflows/reference/pricing/) · [Workflows limits](https://developers.cloudflare.com/workflows/reference/limits/) · [Sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/)

## Open questions

- Goal: study coach (default), life admin and inbox, or Gymnasou ops?
- Surface during service: is the web app on your phone enough, or do you want a messaging surface later?
- Multiplayer: add Panos later? That means shared agent memory beside per-person memory.
- Move to Think once it leaves experimental?
- Ask for Agent Memory beta access? It is free in beta but an access program, so your decision.
- Pi 5 role: a nightly markdown export of memory as a backup (guess; not needed for v0).
- Memory history in Cloudflare Artifacts? Guess, not tested: after each nightly dream, save the memory files to an Artifacts repo, so every change has a git diff you can review or roll back. Should cost about $0 within the included tier (Paid includes 10k operations and 1 GB a month). Durable Object memory stays as it is. Not needed for v0. [Artifacts GA](https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/) · 10 Dec 2026
- Same Cloudflare account as Gymnasou production, or a separate one?
