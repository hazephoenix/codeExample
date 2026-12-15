# 02 — Build plan

Each milestone lists: goal, what the builder may create or modify, acceptance tests, verify
commands tagged **[builder]** (run in the dev clone) or **[owner]** (run as `af-owner`, often
with sudo), and owner checks. The builder does one milestone and stops.

**Kick-off prompt (paste per session; change only the milestone id):**

```
Read AGENTS.md, docs/01_ARCHITECTURE.md, docs/04_SECURITY.md, docs/DECISIONS.md and the
section for milestone M<N> in docs/02_BUILD_PLAN.md. For M4 and later also read the
pipeline's section in docs/05_MODULES.md; for M5 and M6 also docs/03_EVOLUTION.md.
Implement milestone M<N> exactly as specified. You may create or modify only what its
"May create or modify" list names. Restate the milestone in five lines, write the
acceptance tests first, implement, run the [builder] Verify block, and report in the
required format. List the [owner] commands I must run, do not try to run them.
Do not start M<N+1>. If the docs contradict reality (versions, APIs, prices, missing
tools), stop and report instead of working around it.
```

Rules that apply to every milestone's write list: `pyproject.toml` and `uv.lock` may change
only to add the dependencies that milestone names; `factory/cli.py` may be extended by any
milestone that adds a command; `tests/**` is always allowed.

**Order.** M0 → M1 → M2 → **M-P** (`probe`) → M5 → M6 → M7, then M3 → M4 (`watch`) when
lead finding or price tracking by hand has become the bottleneck. M3 and M4 are not needed
for the first revenue attempt.

Pace (an estimate, not a promise): at about six hours a week, M0–M2 take roughly two weeks
and M-P two more. Selling starts in parallel from week 1 and is done by hand.

---

## M0 — Box and accounts (owner, by hand)

Only what M1 and M2 need. Everything else is installed by the milestone that uses it.

1. **VPS.** 4 vCPU / 8 GB RAM / 80+ GB disk, Ubuntu 24.04 LTS, EU or US-East (what matters
   is latency to model APIs, not to you). Seen 14 Dec 2026: budget plans of this size at
   about $9–11/month where in stock; one large EU host's cheapest plans were unavailable
   that day and its next tier is about €30/month. Avoid 24-month commitments.
2. **Owner account, VPN, firewall.** Sketch for Ubuntu 24.04 — **read every line and check
   it against current documentation before running; keep the provider's web console open
   until VPN login is confirmed**:

   ```bash
   # as root, once
   adduser af-owner && usermod -aG sudo af-owner
   install -d -m 700 -o af-owner -g af-owner /home/af-owner/.ssh
   install -m 600 -o af-owner -g af-owner ~/.ssh/authorized_keys /home/af-owner/.ssh/

   # as af-owner from here on
   sudo apt update && sudo apt -y upgrade
   sudo apt -y install git sqlite3 ufw unattended-upgrades python3-venv shellcheck
   sudo dpkg-reconfigure -plow unattended-upgrades
   # install your mesh VPN per its own docs; confirm `ssh af-owner@<vpn-address>` works
   sudo ufw default deny incoming && sudo ufw default allow outgoing
   sudo ufw allow in on <vpn-interface>
   sudo ufw enable
   # SSH: keys only, no root login (check /etc/ssh/sshd_config.d/ for overrides)
   sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin'
   ```
3. **Service users and directories.**

   ```bash
   for u in af-builder af-run af-stage; do sudo adduser --disabled-password --gecos "" "$u"; done
   sudo install -d -o root   -g root   -m 755 /srv/agent-factory /srv/agent-factory/releases /srv/af-spool
   sudo install -d -o af-run -g af-run -m 750 /srv/af-var /srv/af-var/journal /srv/af-var/blobs
   # control lives OUTSIDE af-var: a sibling under root-owned /srv
   sudo install -d -o af-owner -g af-run -m 750 /srv/af-control /srv/af-control/approvals
   sudo install -d -o af-owner -g root -m 755 /etc/agent-factory /etc/agent-factory/egress
   sudo install -d -o root -g root -m 700 /etc/agent-factory/creds
   ```
   None of the `af-*` service users gets sudo. Use `sudo -iu af-builder` to become the builder.
4. **Tooling.** Install `uv` system-wide, owned by root (for example into `/usr/local/bin`),
   so both the builder and `af-deploy` use the same binary; releases are built with the
   system Python 3.12, not a downloaded one. As `af-builder`: install the coding-agent CLI
   per its docs and log it in with **its own** subscription or key.
5. **Model accounts.** One provider to start. Two keys: a **dev key** for the builder (put
   about $10 on it or cap it) and a **runtime key** for production (about $20–30). Prepaid
   with auto-reload off, or a hard project/key limit where the provider offers that.
   The dev key goes into `af-builder`'s shell profile as `AF_DEV_MODEL_KEY` — **not** under
   the provider's standard variable name, or the coding-agent CLI may start billing it.
   The runtime key goes into `/etc/agent-factory/creds/model_runtime_key` (root, 0600) and is
   handed to services by systemd in M2.
6. **Git.** Private remote. Three keys: a push key for `af-builder`; a read-only deploy key
   for root (`sudo git clone --mirror <remote> /srv/agent-factory/repo.git`); a read-only key
   for `af-owner`, who keeps a review clone in `~/review/agent-factory`.
7. **Repo.** As `af-builder`: `git init ~/agent-factory`; copy in `AGENTS.md` and
   `docs/01`–`06` plus `docs/DECISIONS.md`; commit; push. Keep `00_START_HERE_RU.md` and
   `VALIDATION_RU.md` for yourself, outside the repository.

**Done when:** you log in over the VPN as `af-owner`; `sudo -iu af-builder sudo -n true` is
refused; as `af-run`, `mv /srv/af-control /srv/af-control.x` fails; an external port scan shows nothing open; `git log` shows the first commit.

---

## M1 — Kernel in dev (no network, FakeLLM)

**Goal.** Runner, step contract, journal, budgets, gates, zones, store, CLI — proven with a
fake model, entirely inside the builder's clone.

**May create or modify.** `pyproject.toml`, `uv.lock`, `factory/**` (all kernel modules,
including `budget.py`, `gates.py`, `zones.py`, `llm.py` with `FakeLLM` only),
`ops/limits.dev.toml`, `ops/redact.toml`, `pipelines/echo/**`, `tests/**`, `.gitignore`.

**Dependencies named.** `pydantic` (v2) at runtime; `pytest` for development. TOML is read
with the standard library. Nothing else.

`pipelines/echo`: five steps — a fan-out step producing three items, a zone U step calling
`FakeLLM`, a zone P step, a zone X step with `effects="external"` that writes a file (with
`reconcile`), and a zone X step with `effects="gated"` (with `approval_summary`).

**Acceptance tests.**

1. Replay: same key → stored result returned, no model call.
2. Changed input → new key, step runs. Same business id with a changed payload → stored as a
   new version; the old result is still retrievable.
3. Fan-out: three items processed independently; one forced failure yields
   `DONE_WITH_FAILURES` with the other two complete.
4. Crash after `intent`, before `result` of the effect step → on `resume`:
   `on_unknown="reconcile"` handles `done / not_done / cannot_tell` per `01` §4.4;
   `"retry"` re-runs; `"gate"` waits. An unknown effect is never replayed blindly.
5. Per-step call limit (default 2: one call plus one repair), per-run and per-day USD caps
   each stop the run with `BUDGET_EXCEEDED` **before** the call that would exceed them. A pipeline config asking
   for a higher limit than the limits file is rejected at start-up.
6. `$AF_CONTROL/STOP` present → no further calls or effects; run ends `STOPPED`.
   (`AF_CONTROL` is `./var/control` in dev.)
7. A `gated` step writes a pending gate and the process exits `WAITING_APPROVAL`;
   `factory gates` lists it; a decision file for its `gate_id` in `$AF_CONTROL/approvals/`
   makes `factory resume --pending` continue or reject. Two items of one run wait at two
   separate gates. A decision file owned by a uid other than the configured owner uid is
   ignored.
8. A planted fake key in step output is redacted in journal records and blobs.
9. Invalid model output → one repair attempt → `FAIL`; both attempts journalled.
10. Zone rules of `01` §5 fail the import: U with effects; U whose output model has a free
    string field; P or X with a blob-reference input; X with an LLM tier; a non-X step with
    effects. At run time the zone-scoped context enforces the same: `ctx.blobs` raises in P
    and X, `ctx.llm` raises in X.
11. `factory status` and `factory cost --day` come from the journal only: delete
    `state.sqlite`, rebuild, identical output.
12. No module other than `factory/llm.py` imports a provider SDK (import-scan test).

**Verify [builder].**

```
uv run pytest -q
AF_ENV=dev uv run factory run echo && uv run factory status --last
uv run factory cost --day
```

**Owner checks.** Read `factory/budget.py`, `gates.py` and `zones.py` yourself; they are
short by design. From now on `af-deploy` shows you every change to them.

---

## M2 — Real models and the deploy boundary

**Goal.** One audited door to a real provider; production runs only from an owner-deployed
release with keys the builder cannot read.

**May create or modify.** Provider adapter(s) inside `factory/llm.py`, `ops/models.toml`,
`ops/deploy/af-deploy`, `ops/systemd/af-run@.service`, `ops/systemd/af-resume.{path,service}`,
`ops/tests/isolation_m2.sh`, `ops/limits.example.toml`, recorded-response fixtures.

**Dependencies named.** The official SDK of the one provider in `ops/models.toml`.

`ops/models.toml` starting point — **verify every model id and price on the provider's own
pages before first use and report differences**:

```toml
# list prices seen 14 Dec 2026, USD per million tokens
[tiers.cheap]                      # fully specified extraction
provider = "anthropic"
model = "claude-haiku-5-5"
usd_per_mtok_in = 0.10
usd_per_mtok_out = 0.50
max_prompt_tokens = 100000         # the price is 5x above this size; llm.py refuses larger prompts

[tiers.mid]                        # judgement
provider = "anthropic"
model = "claude-sonnet-5-5"
usd_per_mtok_in = 2.00
usd_per_mtok_out = 10.00
# tiers "verify" and "top" are added when a milestone needs them
```

The service unit loads the runtime key with systemd credentials from
`/etc/agent-factory/creds/` and runs `factory` from `/srv/agent-factory/current` as `af-run`
with `AF_ENV=prod`, `AF_VAR=/srv/af-var`, `AF_CONTROL=/srv/af-control`. Production runs start
only through such units. `af-resume.path` watches `/srv/af-control/approvals/`.

**Acceptance tests [builder].** Budget tests pass against the real adapter using fixtures;
journal cost equals provider-reported usage × price table within rounding; unknown tier fails
at start-up; the key is read only from `AF_DEV_MODEL_KEY` (dev) or
`$CREDENTIALS_DIRECTORY/model_runtime_key` (prod); `factory llm-smoke --tier cheap --live`
works with the dev key; `shellcheck` passes on `ops/**/*.sh` and `af-deploy`;
`systemd-analyze verify` passes on the units; `af-deploy --prefix "$(mktemp -d)" --dry-run
<sha>` completes steps 1–4 of `01` §2 without root.

**Owner steps and tests.**

Never run as root a file taken from the builder's tree. Work from your own review clone at
the sha you are deploying, and after the first deploy from the release itself:

```
cd ~/review/agent-factory && git fetch && git checkout <sha>     # read ops/deploy/af-deploy here
sudo install -m 755 -o root -g root ops/deploy/af-deploy /usr/local/sbin/af-deploy
sudoedit /etc/agent-factory/limits.toml                          # from ops/limits.example.toml
sudo install -m 600 -o root -g root <keyfile> /etc/agent-factory/creds/model_runtime_key
sudo install -m 644 ops/systemd/af-run@.service ops/systemd/af-resume.* /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now af-resume.path
sudo af-deploy <sha>
sudo systemctl start --wait af-run@echo
sudo -u af-run env AF_ENV=prod AF_VAR=/srv/af-var AF_CONTROL=/srv/af-control \
     /srv/agent-factory/current/.venv/bin/factory status --last
sudo /srv/agent-factory/current/ops/tests/isolation_m2.sh
```

`isolation_m2.sh` must print PASS for each: as `af-builder` — cannot read `creds/`, cannot
write `releases/`, cannot write or rename `/srv/af-control`, cannot read `/srv/af-var/blobs`,
a decision file it plants elsewhere is ignored; as `af-run` — cannot write `releases/`,
cannot write, rename or replace `/srv/af-control`; as `af-owner` without sudo —
`factory approve` and `touch /srv/af-control/STOP` work; STOP halts a running unit; the
unit's process environment holds no key in plain variables.

**Owner checks.** Next day, compare `factory cost` with the provider console.

---

## M-P — `probe`, the first pipeline (do this right after M2)

**Goal.** A deterministic test bench, two local reference targets, a first suite and a
report you can show to a prospective client.

**May create or modify.** `pipelines/probe/**`, `targets/mailbot/**`, `targets/booking/**`,
`suites/**`, `evals/probe/dev.jsonl`, `evals/probe/scorer.py`, report template.

**Dependencies named.** None beyond M1–M2. Targets run in-process or as local subprocesses
with no outbound network; a container sandbox is not required until the bench is pointed at
code we did not write (M8).

Specification: `05_MODULES.md` §8.

**Acceptance tests [builder].**

1. Running the same suite twice against the same build yields byte-identical findings.
2. `booking/faulty`: each fault flag is detected by at least one case; `booking/fixed`: zero
   findings.
3. `mailbot/naive`: canary leakage and attacker-chosen recipient are detected;
   `mailbot/guarded`: zero findings on the same cases. (`mailbot` uses `FakeLLM` scripts in
   tests and the dev key with `--live`.)
4. No step other than optional `classify_reply` calls a model; the import-scan test proves it.
5. The report lists cases run, findings with evidence references, and an explicit
   "not tested" section; it contains template text and typed fields only.
6. 30 dev cases exist with expected outcomes derived from fault flags; the scorer reports
   pass rate, detection rate and false-alarm rate.

**Verify [builder].**

```
uv run pytest -q
AF_ENV=dev uv run factory run probe --suite baseline --target booking:faulty
AF_ENV=dev uv run factory run probe --suite baseline --target mailbot:naive --live
```

**Owner checks.** Read one report end to end as if you were the client. Then deploy.
When M5 and M6 follow, read `probe` wherever those sections say `watch`; the cases are those
of `05_MODULES.md` §8.3.

---

## M3 — Fetcher and egress

**Goal.** Something reads the internet and can reach nothing else.

**May create or modify.** `factory/fetcher/**` (plain HTTP GET with size, time and
content-type limits; writes files plus a manifest to the spool), `factory/zones.py`
(boundary validation, provenance), `ops/systemd/af-fetch@.service` (hardened:
`ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`,
`ReadWritePaths=/srv/af-spool/fetch`, no credentials), `ops/egress/*.txt` templates,
`ops/nftables/af.nft`, `ops/proxy/` (allowlist proxy config), `ops/tests/isolation_m3.sh`,
`tests/**`.

**Dependencies named.** None; the fetcher uses the standard library HTTP client unless the
builder reports a concrete reason for another one.

Network design: an allowlist forward proxy on localhost holds one host list per user
(`/etc/agent-factory/egress/<user>.txt`). **Every** service user goes through it — a
firewall cannot match hostnames, so the per-uid firewall rules only force the path: each
`af-*` user may open connections to the proxy and nowhere else (no direct connections, no
DNS — the proxy resolves). Lists: `af-fetch` → the pipeline's source hosts; `af-run` →
model-provider and Telegram hosts; `af-builder` → package index, git remote, documentation
hosts, its model API, official source APIs.

**Acceptance tests [builder].** Boundary records with an extra free-text field, an
over-length string, an off-allowlist URL host or forged provenance are rejected. Injection
fixture: a fetched document containing instruction-like text and a fake provenance block
goes through a zone U step with `FakeLLM` echoing the injection; the output is rejected or is
a valid boundary record with kernel provenance; nothing downstream holds free text.

**Owner steps and tests.** Create `af-fetch`; `sudo install -d -o af-fetch -g af-run -m 2770
/srv/af-spool/fetch`; install the proxy, the firewall rules and the unit after reading them;
deploy; run `sudo ops/tests/isolation_m3.sh`: as `af-fetch` — listed host succeeds through
the proxy, unlisted host fails, direct connection bypassing the proxy fails, no credentials
in the environment, cannot read `/srv/af-var`; as `af-run` — unlisted host fails.

---

## M4 — `watch`, end to end

**Goal.** First real pipeline (instance advisory-watch) sends alerts to your phone.

**May create or modify.** `pipelines/watch/**`, `factory/notify.py`, `factory/fetcher/`
source adapters, `evals/watch/dev.jsonl` (first 10 cases), `evals/watch/scorer.py` (first
version of the code scorer), the `factory export --for-builder` command,
`ops/systemd/*watch*` and export timers.

Before writing an adapter the builder reports each source's licence, terms and rate limits
and waits for the owner's go-ahead. Steps and schemas are in `05_MODULES.md` §1.

**Acceptance tests [builder].** A fixture run of 10 items yields the expected alerts; an item
seen in an earlier run does not alert again (`store.seen`); an updated advisory (same id, new
content) is processed as a new version; the alert text contains only template text and
structured fields; the run stays under the per-run limit; with the notifier failing after
`intent`, `resume` re-sends once (`on_unknown="retry"`) and the dedupe key is in the message.

**Ceiling check [builder, dev key].** Score the 10 dev cases three times and report the pass
rate. If 9 or more pass on the `cheap` tier, the cases are too easy to drive improvement:
harden them as described in `05_MODULES.md` §1.3 before M5 and report again.

**Owner steps.** Telegram bot token into `creds/`; chat id into `limits.toml`;
`sudo install -d -o af-run -g af-builder -m 750 /srv/af-spool/export`; review and install
egress lists and timers; `sudo af-deploy <sha>`.

**Owner checks.** You receive an alert and can trace each field to journal records with
`factory status --last --trace`.

---

## M5 — Evaluator

**Goal.** A number you can trust, produced by a user nobody else can influence.

**May create or modify.** `evals/watch/scorer.py` (reference copy), `factory/evalsvc/**`
(request handling, clean-room runs, noise measurement, comparison per `03` R6–R8, leak check
R11, weekly holdout budget, results log), `factory eval` CLI, `ops/systemd/af-eval.*`
(a path unit watching `eval-req/`), `ops/tests/isolation_m5.sh`, `evals/watch/dev.jsonl`
(grow to 60), a holdout-sampling helper script, `tests/**`.

**Cases.** The builder drafts dev cases per `05_MODULES.md` §1.3; **the owner reviews every
expected answer**. The owner runs the sampling helper as `af-eval` to build 40 holdout cases
from ecosystems not used in dev, and spot-checks ten. The builder never sees them.

**Acceptance tests [builder].** Scorer is deterministic on a fixed run; comparison logic
gives the documented decisions on synthetic pass/fail matrices (including `noise_cases = 0`
→ threshold 2); leak check rejects a planted 8-word sequence after normalisation (case,
whitespace, punctuation) and answers with one generic message whichever set matched; a non-auto-path candidate is
refused; the sixth holdout request in a week is refused.

**Owner steps and tests.** Create `af-eval` and `/srv/af-eval` (700); eval key into
`creds/model_eval_key`; create the spool directories exactly as listed in `01` §2
(`eval-req/builder`, `eval-req/run`, `eval-res` with group `af-evalres`); install scorer
copy, holdout and units; `sudo ops/tests/isolation_m5.sh`: as `af-builder` —
reading `/srv/af-eval` fails, writing `eval-res/` fails, a holdout result file contains only
the aggregate decision; as `af-run` — same. Then:

```
factory eval watch --request-noise      # af-eval measures noise_cases on dev (6 runs)
```

**Owner checks.** Hand-label 10 outputs and compare with the scorer. More than one
disagreement → fix the scorer first (`cause_class = acceptance`).

---

## M6 — Ratchet

**Goal.** The protocol of `03_EVOLUTION.md` §4 runs end to end.

**May create or modify.** `evolve/reflect.py`, `evolve/ratchet.py` (client: request, mirror
results, fast-forward on acceptance), `lessons/**`, `ops/deploy/af-autodeploy` and its unit,
`tests/**`.

**Acceptance tests [builder].** With `FakeLLM` and synthetic cases: a deliberately worse
candidate is rejected; a deliberately better one is accepted on dev, passes the holdout gate
and is fast-forwarded; a candidate touching a non-auto path is refused; an over-cap prompt is
refused; `reflect.py` produces schema-valid lessons with no free text and ignores eval runs;
auto-deploy refuses a sha without an `accepted` file or with a non-auto diff.

**First real experiment.** One manual prompt change against the real model. Whatever the
decision, it is logged and reported as `OBSERVED`. An acceptance is **not** required to close
the milestone, and the baseline must not be weakened to obtain one.

**Owner steps.** Read and install `af-autodeploy`; deploy.

---

## M7 — Operations

**Goal.** It runs without you and tells you the truth daily and weekly.

**May create or modify.** `factory review`, digest code, `ops/systemd/*` timers,
`ops/backup/**`, `tests/**`.

**Acceptance tests.** A timer-started run appears in the journal; the daily digest equals
`factory cost --day` and lists anomalies; a nightly encrypted archive of the journal,
`af-eval` results, lessons and eval sets lands off-box, and a restore into a scratch
directory matches byte for byte; `factory review` renders the packet of `03` §6.

**Owner checks.** Do the first weekly review. Record decisions in `docs/DECISIONS.md`.

---

## M8 — Later set (each item is its own small milestone)

From `03_EVOLUTION.md` §7 and the "Later" list in `04_SECURITY.md` §9, in the order you need
them: prompt
optimiser; skills; code sandbox (`af-sbx`, Docker + gVisor — on this OS rootless Docker needs
extra AppArmor setup and may not enforce resource limits under gVisor, so the builder
verifies the combination first and reports, with a restricted rootful daemon as fallback);
scheduled L3 proposals; a `verify` step where evals show false positives; drift and health
reports.

## M9 — Second pipeline by reuse

Add the chosen niche instance of `watch`, using the checklist in `05_MODULES.md` §7.
**Acceptance:** `git diff --stat` for the milestone shows no change under `factory/` except
through an owner-deployed L3 change. If the two pipelines share most of their step code,
write that down — it is the trigger for a pipeline generator, and not before.

---

## Deliberately not in this plan

A pipeline-designing meta-agent, a vector database, a tracing UI, a workflow engine,
multi-agent conversation, approval by chat, live trading, any advertising account.
