# Decisions

Owner decisions, recorded once with date and scope. The builder may not cancel, loosen or
tighten them. New decisions are appended; superseded ones are struck through, not deleted.

| # | Date | Decision | Scope |
|---|---|---|---|
| D1 | 2026-12-14 | The kernel is plain Python with typed, idempotent steps and a journal. No agent framework in the kernel. | architecture |
| D2 | 2026-12-14 | Budgets, limits, gates, risk rules, order execution and scoring are code, never prompts. | all pipelines |
| D3 | 2026-12-14 | No component combines untrusted input, secret/private access and external state change. No "sanitizer" model is relied on. | security |
| D4 | 2026-12-14 | Scorers, holdout sets and the accept/reject decision belong to a separate user (`af-eval`) that neither the builder nor the runtime can access. | evals, evolution |
| D5 | 2026-12-14 | Prompts, skills and lessons may change automatically through the ratchet; everything else needs the owner's deploy. | evolution |
| D6 | 2026-12-14 | ~~First pipeline: `watch`, instance advisory-watch.~~ Superseded by D13–D14 the same day. Kill rule stays: no paid pilot and no buyer conversation by the end of week 8 → stop product work, keep the factory as a capability. | product |
| D7 | 2026-12-14 | Trading is paper-only until the live gate in `05_MODULES.md` §3.3 is passed and recorded here. `forecast` and `adlens` are parked: the builder does not work on them until a row here says so. | `forecast`, `adlens` |
| D8 | 2026-12-14 | No evasion of platform moderation or terms: no cloaking, anti-detect browsers, account or phone-number farming, engagement boosting, mass unsolicited messaging, scraping behind logins or against a site's terms, or "grey" resale schemes. | everything |
| D9 | 2026-12-14 | Monthly LLM cap 100 USD total, of which evolution at most 30%. Raised only by a new row here. | spend |
| D10 | 2026-12-14 | The project runs on its own VPS with its own accounts and keys. Nothing from an employer's systems, repositories, credentials or data is used; only general working methods. | separation |
| D11 | 2026-12-14 | One weekly review. No daily review rituals. Incidents add a regression case, not a global rule. | process |
| D12 | 2026-12-14 | Production runs only from releases deployed by the owner with `af-deploy`. Only the owner account can approve gates, stop runs and change limits. Automatic deploy is allowed solely for evaluator-accepted changes confined to prompts, skills and lessons. | deploy, authority |
| D13 | 2026-12-14 | First revenue attempt: independent acceptance testing of AI automations (process integrity and injection resistance), sold to the builders of such automations, fixed scope, asynchronous, test environments and synthetic data only, with the system owner's written authorisation. | product |
| D14 | 2026-12-14 | First pipeline: `probe` (`05_MODULES.md` §8). `watch` is second; its first instances serve the owner (demand, prices, vendor changes). | product |
| D15 | 2026-12-14 | At most two active experiments. Each has a dated prediction, a probability and a falsification criterion, reviewed weekly; the log of predictions and outcomes is kept. | process |
| D16 | 2026-12-14 | One system. Idea and lead collection is a `watch` instance plus the decision log, not a separate organisation of agents. An LLM ranks; it never decides which idea or lead is pursued. | architecture |
| D17 | 2026-12-14 | Parked until a new row says otherwise: personality-type coaching, relocation media, AI companions, adult content, meeting or interview prompters, character and content channels. Characters that are or appear to be minors are excluded permanently. | scope |
| D18 | 2026-12-14 | Paid work is taken only where the owner has confirmed he may lawfully do it (residence and work status, employment contract, client's country). This is the owner's check, not the builder's. | legal |

_These were proposed on 2026-12-14 as the starting set. The owner confirms them by
committing this file; until then they are proposals._
