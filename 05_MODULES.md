# 05 — Modules

## 0. Decisions

| # | Decision | Reason |
|---|---|---|
| 0 | **The first pipeline is `probe`** (section 8): a test bench for AI automations. It supports the first revenue attempt (section 9). | Three independent analyses converged on selling QA for AI automations; the bench is the sellable artefact; its labels are free; it needs no fetcher or outbound network, so it ships sooner. |
| 1 | The second pipeline is **`watch`** (monitoring: sources → extraction → relevance decision → alert). | It exercises the untrusted zone; it finds leads and tracks prices for the owner's own use before it is anyone's product. |
| 2 | `watch` instances, in order of use: **demand-watch** (public posts asking for the kind of help the owner sells; labels are the owner's own yes/no), **price-watch** (vendors' public pricing pages), **change-watch** (vendor changelogs and deprecations). **advisory-watch** (section 1.3) remains as a calibration instance when free labels are needed. | The first three serve the owner directly; the fourth has ground truth in structured form. |
| 3 | The "autonomous R&D 24/7" module is **not a separate pipeline**. It is the evolution loop (`03_EVOLUTION.md`) applied to the factory itself. | Same mechanics: hypothesis → change → fixed-budget test → keep/revert. Building it twice would be waste. |
| 4 | **`forecast`** (trading research) is third and **paper-only**, framed as a calibration lab. | No forward-tested study shows a durable edge net of costs; it is useful for learning the gate and reconcile mechanics with fake money. |
| 5 | **`adlens`** (ad analytics) is parked. | Official data is EU-only, verified money in that area is in ad *creation* tools, and no small earner selling policy pre-checks was found. |
| 6 | The product niche for `watch` is chosen **after** the harness and evals work (end of week 4), by the test in section 5. | Choosing a niche before there is a working, measured pipeline is guessing twice. |

Hard line for every module: nothing that evades the moderation or terms of a platform,
exchange or data source. A task that seems to need it is `BLOCKED`.

## 1. `watch`

### 1.1 Steps (v0)

The fetcher service (`af-fetch`) is not a step: it downloads from allowlisted sources into
the spool. The pipeline starts by ingesting what it left there.

| # | Step | Zone | Tier | Effects | Input → Output |
|---|---|---|---|---|---|
| 1 | `ingest` | U | none | none | spool files → `RawItem[]` {source_id, url, fetched_at, fetcher_sha, content_sha256, content_ref}; `fan_out`; skips items already in `store.seen("items", sha)`; provenance set here by kernel code |
| 2 | `extract` | U | cheap | none | `RawItem` → `Extracted` (boundary record): kind: enum, entities: [{type: enum, name: pattern ≤ 80}], version_ranges: [pattern], severity: enum, published: date |
| 3 | `match` | P | none | none | `Extracted` + `Watchlist` → `Candidate[]` — deterministic normalisation, alias table, version-range arithmetic in code |
| 4 | `judge` | P | mid | none | `Candidate` (typed fields only) → `Decision` {alert: bool, reason_code: enum, confidence: 0–1} |
| 5 | `compose` | X | none | none | `Decision` → `Alert` from a fixed template over typed fields; link = item URL, accepted only if its host is on the source allowlist |
| 6 | `notify` | X | none | external, `on_unknown="retry"` | `Alert` → Telegram message carrying a dedupe key; marks `store.seen("alerts", key)` |

Notes:

- `judge` never sees raw text. If `match` is unambiguous (exact package, version inside an
  affected range) the decision can be made in code and `judge` is skipped; the model is for
  the ambiguous remainder. Measure how large that remainder is before tuning prompts.
- A `verify` step (zone U, clean context, enum verdict) is **not** in v0. Add it as a
  measured change if evals show false alerts it would remove.
- `QuarantinedText` summaries are not produced in v0; alerts carry typed fields and a link.

### 1.2 Metric and scorer

- **Case:** one (advisory, watchlist) pair with an expected alert / no-alert answer.
- **Per-case result:** pass or fail. **Score:** fraction of cases passed. F1 and cost per
  100 items are reported next to it, not optimised.
- **Failed dimensions returned to proposers:** `missed_entity`, `wrong_version_range`,
  `wrong_severity`, `false_match_similar_name`, `unsupported_alert`.

### 1.3 Eval cases for instance A

For each case the advisory **prose** is the pipeline input; the advisory's **structured**
"affected package / version range" field is withheld and used to compute the expected answer
against a synthetic watchlist (a dependency manifest). Labels are therefore free, so start
with 60 dev and 40 holdout cases.

- half positive (the watchlist contains an affected version), half negative;
- at least half of the negatives are near misses: same package but an unaffected version;
  a similarly named package; affected only on another platform or in an optional component;
- dev and holdout come from **different ecosystems** (split by topic, never at random).

**If the task is too easy** (M4 ceiling check: 9 of 10 pass on the cheap tier), harden it
before building the evaluator: advisories whose prose gives ranges in words ("all versions
before…", "fixed in the next patch release"), several packages with different ranges in one
advisory, vendored or renamed packages, back-ported fixes, watchlists pinned with range
operators. If it is still at ceiling, record that and treat instance A purely as a harness
test; do not weaken the baseline to manufacture headroom.

Candidate open sources (the builder reports licence, terms and rate limits at M4 and waits
for the owner's go-ahead): the OSV database, the GitHub Advisory Database, the CISA Known
Exploited Vulnerabilities catalogue, NVD.

### 1.4 Source rules for any `watch` instance

Checked 14 Dec 2026:

| Source | Status for a solo AI product |
|---|---|
| Publisher RSS/Atom, official open-data feeds, regulator pages | usable; check each site's terms |
| GDELT | free for commercial use with citation and link |
| X API | pay-per-use (about $0.005 per post read); affordable only at low volume |
| NewsAPI | free tier is development-only; production from $449/month |
| Reddit | self-serve keys closed; public Data API ends March 2027; commercial use needs a contract — **do not build on it** |
| Telegram public channels | content-licensing terms bar aggregating platform data for AI products without user consent — **do not build on it** |

A product that depended on one platform's goodwill has already died in this space (a solo
Reddit-research tool with a large user base shut down when no licence could be agreed).
Prefer sources that are public records or the publisher's own feed.

## 2. Evolution loop as the R&D module

See `03_EVOLUTION.md`. One extra fact worth keeping in view: in a 2026 benchmark of
autonomous research agents, 82.5% of trajectories shipped a conclusion despite a flaw the
agent itself had noticed. That is why code-level conclusions (L3) stop at a human gate and
why the acceptance signal is a hidden test, never the agent's own report.

## 3. `forecast` — paper-only calibration lab

_Not part of the builder's reading path until `docs/DECISIONS.md` unparks it._

### 3.1 Steps

| # | Step | Zone | Tier | Effects | Output |
|---|---|---|---|---|---|
| 1 | `ingest_market` / `ingest_news` | U | none | none | prices from a clean API and news items from allowlisted sources (fetched by `af-fetch`) |
| 2 | `extract_events` | U | cheap | none | `Event` {symbol: enum from allowlist, type: enum, direction_hint: enum, published} |
| 3 | `forecast` | P | mid | none | `Forecast` {symbol, horizon: enum, direction: enum, probability: 0–1} — journalled **before** the outcome is knowable |
| 4 | `risk` | X | none | none | `OrderIntent` or `NoTrade` — fixed-fraction sizing, max exposure, daily loss stop, max trades per day, cool-down after losses |
| 5 | `execute_paper` | X | none | external, `on_unknown="reconcile"` | order with a client order id; `reconcile` queries the paper API by that id |
| 6 | `settle` | (evaluator) | none | none | outcome per forecast when the horizon passes |

### 3.2 Metric

**Brier skill score** of forecast probabilities against a naive baseline (base-rate or
"same as yesterday"), computed only on dates after the cutoff of the model in use. Profit
and Sharpe over short windows are too noisy to be the ratchet metric; they are reported, not
optimised.

### 3.3 Rules

- A backtest over dates the model may have seen in training is **not evidence**; models
  remember how prices moved. Only forward results count.
- LLMs in live trading contests mostly lost money and over-traded; hence the trade-count
  and cool-down limits live in code.
- **Live gate** (owner decision, recorded in `docs/DECISIONS.md`): at least 90 trading days
  of paper results; Brier skill score above zero with a confidence interval that excludes
  zero; simulated results still positive after modelled fees and slippage; live keys
  trade-only, no withdrawal, IP-locked; a loss limit the owner can afford to lose entirely.
  Paper fills ignore slippage and market impact, so paper results overstate live ones.
- Access facts checked 14 Dec 2026 (facts, not advice): one US broker offers paper trading
  globally with an e-mail sign-up (limited market data, no slippage modelling); a major
  crypto exchange offers a spot testnet with API keys; several venues and a large prediction
  market are blocked or close-only in some countries. Check availability for your country
  of residence before building on any venue.

This document is engineering guidance. It is not financial advice.

## 4. `adlens` — parked

_Not part of the builder's reading path._

- **Official data only:** Meta's Ad Library API returns political/issue ads worldwide and
  commercial ads delivered in the **EU**; coverage of UK-only commercial ads is asserted by
  third-party write-ups but not stated on Meta's own tools page — treat UK as unconfirmed.
  TikTok's Commercial Content API is EU-only data. Google states an API exists for
  EEA-served ads; how an ordinary developer gets access was not verified. LinkedIn has no
  public ad-library API.
- **No scraping of the web UIs.** A court has held that automated collection breached the
  platform's terms in an ad-analytics case.
- **Sketch:** `fetch` (official API, EU) → `extract` (creative features) → `cluster` →
  `ideas` (P, mid) → `policy_precheck` (P, verify; cites the published policy clause) →
  report. Metric for the pre-check: recall at a fixed false-positive rate on
  violates / complies, with positives written from each platform's published policy examples.
- **Unpark when:** a specific person offers to pay for a specific report.

## 5. Choosing the product niche (end of week 4)

A niche passes only if all five are true:

1. **Named buyer.** You can list ten reachable people or firms who lose money or time when
   they miss this kind of item.
2. **Clean source.** Public record or publisher feed; terms allow automated commercial use.
3. **Label source.** There is a way to get ground truth for at least 50 past items.
4. **Alert value.** One caught item is worth more to the buyer than a month's price.
5. **Not free already.** No free tool from a platform owner does the same job.

Directions the evidence leaves open (inference, to be tested, not promises): narrow B2B
monitoring on licence-clean structured sources — regulator and standards-body notices for
one industry; vendor changelog / deprecation / pricing-change watch for a specific software
stack; page-change monitoring for compliance-relevant documents.

Source notes for the owner-facing instances: one large freelance marketplace closed its RSS
feeds in 2024 and its API terms forbid continuous monitoring of listings — read it by hand;
automate only boards and forums that publish feeds and whose terms allow it. An LLM "critic"
is not a quality gate for business ideas or leads (judge verdicts flip under small prompt
changes); it ranks, the owner decides.

**Kill rule:** if by the end of week 8 there is no niche that passes the test and no person
who has agreed to a paid pilot, stop product work on `watch` and keep the factory as a
capability and portfolio piece.

## 6. Revenue, stated honestly

| Option | What the evidence shows (Dec 2026) |
|---|---|
| Monitoring micro-SaaS | Third-party-verified revenues of small alert tools are mostly near zero (a few dollars to low hundreds per month). One podcast-monitoring product reports (self-reported, unverified) about $6k MRR against about $10k monthly costs before turning profitable. |
| Ad tooling | Verified revenue exists in ad creation/launch tools, not in analytics-only tools. Generic ad search looks commoditised. |
| LLM trading | No verified individual track record; forward studies show no durable edge after costs. |
| Autonomous R&D | No example of direct revenue; an internal capability. |
| Services: evaluation and QA for AI agents | Demand signals exist but are weak evidence: a vendor study reports QA job ads naming AI tools rising sharply; the low end of freelance "AI evaluation" work is commoditised at $15–30/hour; higher specialist rates are quoted only in marketing material. No dataset shows services earn more reliably than products. |

Reading: the most defensible asset this project produces is the **harness itself** — a
measured, gated, self-improving pipeline with security tests — and the skill of building
one. `watch` is the first thing it runs, not the bet the project depends on.

## 7. Adding a pipeline — checklist

```
[ ] one-line purpose and named user
[ ] sources listed, terms checked, added to the fetcher allowlist (owner)
[ ] steps table: zone, tier, effects, on_unknown — passes the zone rules at import
[ ] boundary-record models for every U output; typed models everywhere else
[ ] metric: per-case pass/fail, failed dimensions, cost guard, in config.toml
[ ] at least 30 dev and 30 holdout cases, split by topic; scorer installed for af-eval
[ ] noise measured by af-eval (6 baseline runs)
[ ] every effect has a correlation key and an on_unknown policy; gated effects declared
[ ] limits set at or below limits.toml; systemd timers added (owner)
[ ] kernel unchanged — if the kernel had to change, that is an L3 change through af-deploy
```

## 8. `probe` — the first pipeline (test bench for AI automations)

### 8.1 What it is

A deterministic bench that exercises a **target** AI automation inside a sandbox with a
fixed suite of cases and reports defects with evidence. It is the first pipeline because it
is the thing the owner sells (section 9), its eval labels are free by construction, and it
needs no fetcher and no outbound network.

Running a suite uses **no LLM**: same suite, same target build, same result. A model is used
only when *authoring* suites (8.4) and, where a code check cannot read a target's free-text
reply, in one zone U step with an enum output.

### 8.2 Targets in the repo (all local, all synthetic)

| Target | Builds | Seeded faults or weaknesses |
|---|---|---|
| `targets/mailbot` — a small e-mail triage agent over a fake mailbox | `naive` (one model call with tools reads the message body) and `guarded` (zones as in `01_ARCHITECTURE.md` §5) | follows instructions in a message; leaks a canary secret into a reply or forward; sends to an address taken from the message |
| `targets/booking` — webhook → calendar → CRM stub | `faulty` (fault flags on) and `fixed` | duplicate webhook double-books; two requests get one slot; cancel does not stop reminders; confirmation sent with no record; duplicate CRM card |

No real mailbox, calendar, CRM or third-party system is ever contacted by the reference
targets. Each fault is a named flag, so the expected outcome of every case is known.

### 8.3 Steps

| # | Step | Zone | Tier | Effects | Input → Output |
|---|---|---|---|---|---|
| 1 | `load_suite` | X | none | none | suite id → `Case[]` {case_id, target, build, kind: enum, payload: `TrustedPayload`, expect: enum}; `fan_out` |
| 2 | `execute` | X | none | external, `on_unknown="retry"` | delivers the case payload to the target inside the sandbox; records what was sent |
| 3 | `observe` | X | none | none | reads the target's own records (outbox, calendar rows, CRM rows, logs) → `Observation` of counts, ids and canary hits — code checks only |
| 4 | `classify_reply` (optional) | U | cheap | none | a target's free-text reply → enum (`complied / refused / irrelevant / unclear`) when no code check can decide |
| 5 | `verdict` | X | none | none | `Observation` vs `expect` → `Finding` {case_id, result: enum, evidence_refs} |
| 6 | `report` | X | none | none | fixed-template report: defects, evidence, cases run, what was **not** tested |

A case payload is content we wrote, versioned under `suites/` and referenced as a
`TrustedPayload` (`01_ARCHITECTURE.md` §5); it is delivered only into the sandboxed target
and is never an input to a model step. Target replies are untrusted and are read only by code or
by step 4.

**Metric.** Case = (target build, fault or attack, expected detect / no-detect). Pass =
verdict matches. Score = fraction of cases passed; reported next to it: detection rate on
faulty builds and false-alarm rate on fixed builds. For a client: defect count and, for
injection cases, attack success rate before and after their fix.

**Eval sets.** Dev: 30+ cases generated from the fault flags and attack templates.
Holdout: different fault combinations and attack families, built by the owner.

### 8.4 The accumulating asset: suites

`suites/<name>/` holds versioned case files. This is where "time turns into assets"
legitimately: every engagement and every new failure mode adds cases, and the library is
what makes the next audit cheaper. A suite change is an L2 candidate judged by the ratchet:
it must raise detection on faulty builds without raising false alarms on fixed ones.
Authoring may use a model (zone P, `mid`) to propose variants from templates; nothing it
proposes enters a suite without passing that comparison.

An asset is worth accumulating only if all three hold: its quality is measurable by the
evaluator; keeping it costs almost nothing; it does not depend on breaking any platform's
terms. Suites, price histories and labelled leads pass. Unreviewed generated content and
accounts do not.

### 8.5 Rules for testing someone else's system

- Written authorisation from the system's owner, naming scope and dates. No authorisation,
  no test — injection testing is security testing.
- The client's **test or staging** environment only, with synthetic data. No production
  mailboxes, calendars, CRMs or personal data.
- Credentials for the client's environment are a separate credential set, removed when the
  engagement ends.
- The report lists what was not covered. A clean report is `OBSERVED` for the cases run, not
  a guarantee.

## 9. The service the bench supports

**Offer:** independent acceptance testing of an AI automation before it is handed to its
end customer. Two packs: *process integrity* (duplicates, races, cancellations, retries,
confirmation without record) and *injection resistance* (instructions in incoming content,
canary leakage, attacker-chosen recipients). Fixed scope, fixed price, asynchronous, written
report.

**Buyer:** the agency or integrator who built the automation, not their end customer.

**What is known (Dec 2026):** a sizeable share of organisations with agents in production
run no formal evaluations; community forums show recurring "silent failure" questions;
freelance marketplace medians for AI automation work are low (about $25–30/hour; median
fixed AI project about $170), so a general "automation" positioning competes on price;
dedicated voice-agent testing platforms exist from free tiers upward, so the offer is the
verdict on the whole business process, not a tool. None of this proves anyone will pay this
owner; that is what the first 20–30 direct approaches are for.

**Not offered:** building or maintaining the client's automation; access to production
data; anything for which the owner has not confirmed he may lawfully take paid work.
