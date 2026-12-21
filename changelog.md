# Changelog

Newest first. Dates are publish dates.

| Date | What happened | Source |
|---|---|---|
| 21 Dec 2026 | Design: milestone 1 adds Cloudflare agent tracing (enable in Observability settings, add the `otlp` binding, pass it to the framework's `tracing` option) and the 24 h proactivity budget (one unsolicited message per 24 h, logged in a `proactivity` note first). Observe, Govern and Cost tables updated. | [Agent tracing](https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/) · 17 Dec 2026 · [LangChain patterns](https://www.langchain.com/blog/patterns-for-building-persistent-agents) · 19 Dec 2026 |
| 21 Dec 2026 | Pesto v0.1.0 (MIT, preview): self-hosted memory server — HTTP and MCP (add_memory, search_memory, dream), Postgres/pgvector and a local model in Docker; per-note receipts (who wrote it, what it replaced, why) and a manual dream pass that merges aging notes into a gist and soft-archives the sources after a replay check. Surfaced on Hacker News. | [pesto](https://github.com/junobustos/pesto) · repo and v0.1.0, 8 Dec 2026; [HN coverage](https://guthlabs.ai/news/story/pesto-showcases-self-hosted-agent-memory-with-receipts-2026-12-21) · 21 Dec 2026 |
| 20 Dec 2026 | OpenMausBot 0.1.213: Hindsight can be every bot's external memory (Settings → Features). | [release](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.213) |
| 20 Dec 2026 | Grok Bot: "Erase computer" in Settings wipes a Bot's computer so it starts fresh; the app warns before a Tailscale key expires. | [Grok Bot changelog](https://grok.com/product/bot/changelog) |
| 19 Dec 2026 | LangChain publishes Patterns for building persistent agents: watch mode, goals, skills, heartbeat, dreaming, agent swarms; a proactivity budget of at most one unsolicited offer per 24 h kept in a memory file; dreaming reads a notes buffer into AGENTS.md and topic files. | [patterns](https://www.langchain.com/blog/patterns-for-building-persistent-agents) |
| 19 Dec 2026 | OpenClaw 2026.12.16: memory index, forget and embedding fixes. 2026.12.15: Learn from Memory imports dated daily notes from /new and /reset into Knowledge and can be stopped and retried. | [2026.12.16](https://github.com/openclaw/openclaw/releases/tag/v2026.12.16) · [2026.12.15](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15) |
| 19 Dec 2026 | Hermes Agent v1.0.8 patch rollup (v1.0.5–v1.0.7 on 16–17 Dec); its notes say 416 PRs since v1.0.7, and curated notes come in v1.1.0. | [hermes-agent](https://github.com/NousResearch/hermes-agent/releases) |
| 18 Dec 2026 | Grok Bot: a skill can keep files that you can open, edit and Roll back, and the Bot can read one without turning its computer on; the Bot can save skills and notes from chat and its Library lists them. | [Grok Bot changelog](https://grok.com/product/bot/changelog) |
| 18 Dec 2026 | OpenMausBot MausBot SDK 0.2.0-rc.1 (preview): TypeScript client for a headless API, one bot per tenant, for embedded or self-hosted setups. | [release](https://github.com/milind-soni/OpenMausBot/releases/tag/mausbot-sdk-v0.2.0-rc.1) |
| 17 Dec 2026 | Cloudflare agent tracing: one trace per session across restarts, session replay and trace waterfall in the Agents dashboard, prompts and tool content recorded by default, OTel GenAI conventions and export; existing Workers-trace setups must add the `otlp` binding. | [changelog](https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/) |
| 17 Dec 2026 | Perplexity for Engineering: persistent Teammates with standing assignments, reachable in Perplexity and Slack, approval before consequential actions. Engineering is on Pro and Max; the 12 pre-built Teammates (18 Dec) are on Max and Enterprise. | [Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering) · [Teammates](https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work) |
| 16 Dec 2026 | LangChain raven-1: a model for evaluating agent trajectories. | [LangChain blog](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) |
| 15 Dec 2026 | Cloudflare agents 0.37.0 and @cloudflare/think 0.26.0: OTLP tracing for AI SDK and Think, content on by default, Think's old span names removed. | [agents 0.37.0](https://github.com/cloudflare/agents/releases/tag/agents%400.37.0) |
| 15 Dec 2026 | OpenAI: email rolls out for dots on Plus; on Plus, Pro and Business a dot can email other people on your behalf. | [ChatGPT release notes](https://help.openai.com/en/articles/6825453) |
| 14 Dec 2026 | LangChain rebuilds LangSmith Chat as a persistent agent: unified with Engine, a sandbox per conversation, scheduled jobs run as the person who asked, MCP tool search, evals built from real usage. | [LangChain blog](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent) |
| 14 Dec 2026 | Weekly brief. OpenClaw 2026.12.12-beta.3: persistent-reasoning fixes, permission fixes (workspace files kept out of rooms that deny reads; recurring commands stop when their creator's access is refused). | [OpenClaw release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.3) |
| 12 Dec 2026 | OpenAI details Codex Persistent Mode: keeps working toward a goal without repeated prompts, off by default, can use significantly more tokens (press). | [The Decoder](https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/) |
| 11 Dec 2026 | Grok Bot 1.11.1: the team audit log records when a guardrail or hook blocks or pauses an agent's action. | [Grok Bot changelog](https://grok.com/product/bot/changelog) |
| 10 Dec 2026 | Claude Duet out of research preview, no waitlist; not available in the EEA, UK or Switzerland. Team plans turn on 17 Dec. | [Claude changelog](https://claude.com/changelog/claude-duet-out-of-research-preview) |
| 10 Dec 2026 | Cloudflare Artifacts (versioned storage that speaks Git) generally available. Paid includes 10k operations and 1 GB a month. | [Cloudflare changelog](https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/) |
| 10 Dec 2026 | @cloudflare/think 0.25.2, a patch release. | [agents releases](https://github.com/cloudflare/agents/releases/tag/%40cloudflare/think%400.25.2) |
| 10 Dec 2026 | OpenAI testing outbound phone calls by Dots with a small group; each Dot says it is an AI (press). | [Quartz](https://qz.com/openai-testing-outbound-phone-calls-chatgpt-dots-121026) |
| 9 Dec 2026 | Google rolls out the Gemini agent globally for businesses in Workspace, with minis in preview. | [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent) |
| 8 Dec 2026 | ElevenLabs adds Memory and Routines to ElevenAgents. | [ElevenLabs blog](https://elevenlabs.io/blog/memory-and-routines) |
| 8 Dec 2026 | OpenAI gives Dots their own email addresses (Dotmail), Pro and Business first (press). | [9to5Mac](https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/) |
| 2 Dec 2026 | OpenAI brings Dots to ChatGPT Plus worldwide, including the EEA, UK and Switzerland. | [OpenAI](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) |
| 9 Dec 2026 | Page created. Deep Agents v0.7.47 released. | [deepagents](https://github.com/langchain-ai/deepagents) |
| 9 Dec 2026 | Design: milestone 2 added, background tasks while you chat (research Workflow started by the chat DO, built-in Agent↔Workflow callbacks). | [Agents: Run Workflows](https://developers.cloudflare.com/agents/agent-class/run-workflows/) |
| 9 Dec 2026 | Research added: how T3 Code reaches the outside world (MCP at /mcp over a T3 Connect cloudflared tunnel, OAuth with PKCE) and what we can reuse. | [outside-agents.md](https://github.com/pingdotgg/t3code/blob/590b24ce/docs/user/outside-agents.md) |
| 8 Dec 2026 | LangChain publishes Building Persistent Agents (designed / observed / governed; dreaming). | [LangChain blog](https://www.langchain.com/blog/building-persistent-agents) |
| 8 Dec 2026 | @cloudflare/think 0.25.1 on npm. OpenMausBot memory.md updated (archived facts return in recall). | [OpenMausBot](https://github.com/milind-soni/OpenMausBot) |
| 4 Dec 2026 | Cloudflare agents 0.35.0 and @cloudflare/think 0.25.0. | [agents releases](https://github.com/cloudflare/agents/releases) |
| 1 Dec 2026 | New Cloudflare Observability pricing takes effect (Paid: 50 GB ingest, 10 GB-month storage included). | [Observability pricing](https://developers.cloudflare.com/observability/pricing/) |
| 24 Nov 2026 | LangChain Persistent Agent template repo created. | [persistent-agent](https://github.com/langchain-samples/persistent-agent) |
| 21 Oct 2026 | Claude Duet research preview. | [Claude changelog](https://claude.com/changelog/claude-duet-research-preview) |
| 8 Oct 2026 | Hone launches Engines with a $60M seed. | [Hone blog](https://hone.com/blog/introducing-engines/) |
| 30 Sep 2026 | Cloudflare Sandbox SDK 1.0. | [Cloudflare changelog](https://developers.cloudflare.com/changelog/post/2026-09-30-sandbox-sdk-1-0/) |
| 29 Sep 2026 | OpenAI Dots at DevDay. | [The New Stack](https://thenewstack.io/openai-dots-gpt6-agents/) |
| 8 Sep 2026 | Meta Muse launches. | [Meta newsroom](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) |
| 11 Aug 2026 | Grok Bot launches. OpenMausBot repo created the same day. | [Grok news](https://grok.com/news/introducing-grok-bot) |
| 3 Aug 2026 | @cloudflare/computer early preview. | [Cloudflare changelog](https://developers.cloudflare.com/changelog/post/2026-08-03-cloudflare-computer/) |
| 13 May 2026 | LangSmith Context Hub introduced. | [Context Hub](https://www.langchain.com/blog/introducing-context-hub) |
| 17 Apr 2026 | Cloudflare Agent Memory private beta. | [Cloudflare blog](https://blog.cloudflare.com/introducing-agent-memory/) |

## 21 Dec 2026 (weekly brief)
- 19 Dec: LangChain, [Patterns for building persistent agents](https://www.langchain.com/blog/patterns-for-building-persistent-agents): watch mode, goals, skills, heartbeat, dreaming, agent swarms.
- 17 Dec: [Cloudflare Agent tracing](https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/) via an `otlp` binding; prompts recorded by default, `content: false` opts out. agents 0.37.0 / think 0.26.0 (15 Dec) support it.
- 16 Dec: [Federated credential bindings beta](https://developers.cloudflare.com/changelog/post/2026-12-16-federated-credential-bindings/): Anthropic/OpenAI/AWS/GCP with no stored key.
- 18 Dec: [OpenMausBot SDK v0.2.0-rc.3](https://github.com/milind-soni/OpenMausBot/releases/tag/mausbot-sdk-v0.2.0-rc.3) plus self-hosted server (staging only).
- 19 Dec: [OpenClaw v2026.12.18-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.2): scheduled work survives Gateway restarts.
- Design: Agent tracing may replace our own traces table (untested).

