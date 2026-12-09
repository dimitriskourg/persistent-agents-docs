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
- Workers Logs and Traces for errors and latency; AI Gateway logs every model call.
- Monday line: sessions this week and accuracy trend, against the target.
- LangSmith is optional: Developer plan is $0 for 1 seat and 5k traces a month if you want a trace UI later.

## Govern

- **Identity:** Cloudflare Access login, already set up for the coach; the DO name must match the signed-in email.
- **Actions:** v0 tools are read-only plus its own memory. Anything that leaves the app waits for an approve button, like the coach's quiz card.
- **Spend:** AI Gateway rate limit as the circuit breaker. Careful with the Workers spending limit: it can stop every Worker on the account, and Gymnasou production runs on Cloudflare too.
- **Kill switch:** a `PAUSED` variable checked on every turn and every dream, plus removing the Cron Trigger.
- **Secrets and audit:** secrets live in Worker secrets or AI Gateway keys, never in memory. Traces plus journal are our audit log (LangSmith's audit logs are Enterprise only).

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
| Browser Run | 10 h/month included, then $0.09/h | Not in v0 | $0 |

Total: about $0 a month on top of the $5 you already pay (estimate). Sources: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/), [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/), [AI Gateway pricing](https://developers.cloudflare.com/ai-gateway/reference/pricing/), [Observability pricing](https://developers.cloudflare.com/observability/pricing/).

## First milestone

1. New repo of yours (not agileactors) from the session 7 coach; Workers AI instead of the DeepSeek API.
2. Add the five tables: core, topics, events, traces, journal.
3. Add the Cron Trigger and `dream()` in dry-run mode (proposals only).
4. Add /admin with traces, journal and undo.
5. Use it for one week, then turn dry-run off.

**Done when:** a fresh chat after a week already knows last week's weak topic, and you would accept most of the dream's proposals.

## Open questions

- Goal: study coach (default), life admin and inbox, or Gymnasou ops?
- Surface during service: is the web app on your phone enough, or do you want a messaging surface later?
- Multiplayer: add Panos later? That means shared agent memory beside per-person memory.
- Move to Think once it leaves experimental?
- Ask for Agent Memory beta access? It is free in beta but an access program, so your decision.
- Pi 5 role: a nightly markdown export of memory as a backup (guess; not needed for v0).
- Same Cloudflare account as Gymnasou production, or a separate one?
