# The Code Factory Playbook

A written guide to running several AI coding agents ("lanes") in parallel: one orchestrator
session, headless worker lanes started by an operating system timer, and plain files as the
message bus. It aims to avoid collisions on shared files, agents grading their own work, and
piles of open pull requests.

![Fleet architecture](fleet_diagram.png)

## Status

**Complete as a written guide. There is no runnable code here.** Checked on 1 January 2027 at
commit `0570643`.

- The repo holds two files: this README and `fleet_diagram.png`. It has no tests, CI, releases or
  deployment. Last commit: 29 November 2026 (UTC).
- The guide describes the author's own setup. The cost figures and incidents are the author's own
  record. Nothing in this repo lets you check them.
- The scripts below are examples to adapt. They were not run in this check, and the PowerShell
  wrapper has [known gaps](#known-gaps-in-this-script).
- `lane-tick.sh`, `watchdog.sh`, the lane prompt files and the grader are described here but not
  included.
- The guide was written with up to 12 lanes in mind. The only per-lane cost figure in it is for 5.

---

## Architecture

```text
                    ┌──────────────────────────────┐
                    │  ORCHESTRATOR (one session)  │  keeps its own clock
                    │  reads reports, reads diffs, │  (in-session cron / wake-up)
                    │  writes orders, merges       │
                    └───────┬──────────────▲───────┘
            writes          │              │  reads
   ORDERS_STANDING_<LANE>.md│              │REPORT_<LANE>_<HHMM>Z_*.md
                            ▼              │
                    ┌──────────────────────┴───────┐
                    │      ops/ folder (files)     │  one writer per file
                    └───────┬──────────────▲───────┘
         wrapper pastes     │              │  lane writes a new report
         newest order       ▼              │  at the end of every run
   ┌──────────────┬─────────┴────┬─────────┴────┬──────────────┐
   │  UI lane     │  API lane    │  Test lane   │  Kernel lane │   headless, one-shot,
   └──────────────┴──────────────┴──────────────┴──────────────┘   fired by Task Scheduler / cron
                            │
                            ▼
                    ┌──────────────────────────────┐
                    │  BLIND GRADER (separate lane,│◄── blind test set
                    │  separate model, real browser│    (outside every worker checkout)
                    └───────┬──────────────────────┘
                PASS → merge │ FAIL → patch the existing PR
```

---

## The 10 rules

### 1. Architect first, no code yet

Argue edge cases with a high-reasoning model in plain chat until you have a rigid blueprint.
No coding lane starts before it exists.

**Fail closed.** If a financial value (tax, fee, rate) is not in the brief, the code errors out:

| Condition | Status |
| --- | --- |
| Client omitted a required financial field | `422 Unprocessable Entity` |
| Server config is missing a required rate | `500 Internal Server Error` |
| A dependency (rates service, etc.) is down | `503 Service Unavailable` |

Never a default.

### 2. Orchestrator ≠ swarm

- **One orchestrator** (an interactive Claude Code session on a strong model) splits the
  blueprint into lane tasks, writes orders, reads every diff and merges. It never writes grunt code.
- **Worker lanes** (headless Claude or DeepSeek) each own one area — UI, API, tests,
  formulas/kernels, RAG — in their **own clone**. Two lanes never share a working tree.

### 3. The OS is the clock, not the model

A headless run (`claude -p`, `codewhale exec`, any CLI agent) does one job and exits. It cannot
"wait two minutes and come back". So every lane is a **one-shot run fired by the OS scheduler**:

| Lane size | Cadence | How |
| --- | --- | --- |
| Busy lane, short tasks | every 15 min | one trigger repeating every 15 min |
| Normal lane | every 30 min | one trigger repeating every 30 min |
| Quiet lane / long tasks | hourly | one trigger repeating every hour |

The orchestrator is the only thing that keeps its own clock — it is a live session, so it can
schedule its own wake-ups (in-session cron, or "wake me when this deploy should be done").

> **Gotcha:** in-session cron can jitter by up to half its period (a `:00/:30` job once fired at
> `:15`). Where the minute matters, use a one-shot sleep to the exact mark and re-arm it after
> each check.

### 4. Report at :14, order at :15, execute at :16

One cycle is three steps, spread over two minutes:

| Minute | Who | What |
| --- | --- | --- |
| **:14 / :29 / :44 / :59** | Lane (run 1) | Writes `REPORT_<LANE>_<HHMM>Z_<subject>.md` and exits. No new work. |
| **:15 / :30 / :45 / :00** | Orchestrator | Reads the new reports, checks claims against `git`/`gh`, appends the next order to `ORDERS_STANDING_<LANE>.md`. |
| **:16 / :31 / :46 / :01** | Lane (run 2) | A **new** headless run. The wrapper script pastes the newest order into its prompt, verbatim. The lane executes it. |

The second run never has to find its order — the wrapper reads the file and hands it over
before the model starts. To keep continuity, the wrapper also pastes the lane's last 3 reports
(or resumes the same session id).

> **Cheaper variant:** drop the separate report run. Each run ends by writing its report, and the
> orchestrator checks a few minutes before the next run. One model call per cycle instead of two.

### 5. One writer per file, so no locks

| File | Only writer | Readers |
| --- | --- | --- |
| `ORDERS_STANDING_<LANE>.md` | Orchestrator — appends `## Advisor update <HH:MMZ>` in place | Wrapper (pastes the last section) |
| `REPORT_<LANE>_<HHMM>Z_<subject>.md` | That lane — a **new file** every run | Orchestrator |
| `GRADE_<PR>_<HHMM>Z.md` | Grader | Orchestrator |

No file ever has two writers, so there is nothing to lock and nothing to merge. Files are the
memory: a fresh session per run, with the orders and reports as the state.

**Sample order** (`ORDERS_STANDING_API.md`, last section):

```markdown
## Advisor update 12:30Z (29 Nov)
PR #42 failed `test_missing_tax_returns_422`: returned 200 with 0.0 tax.
Patch on the existing branch `feat/billing-engine-core` — no new PR.
Blueprint 4.2: 422 when the client omits tax_rate, 500 when server config lacks it,
503 only when the rates service is down. Report ready_for_diff_read when CI is green.
```

**Sample report** (`REPORT_API_1244Z_tax_guard.md`):

```markdown
acting on Advisor update 12:30Z
- PR #42 head 3f1c9ab: fail-closed guard in src/api/routes/invoice.py (+38 −4)
- verified: pytest tests/api -k tax → 6 passed (command + output below)
- CI: all checks green
- status: ready_for_diff_read #42
- blockers: none
```

### 6. The chef never tastes their own food (blind grader)

A model that writes its own acceptance tests will code to pass them.

- The blind test set lives **outside every worker's checkout** and is never pasted into a
  worker prompt. On Linux, also make it unreadable to the worker user.
- A **separate grader lane, on a separate model,** boots the live app and drives a real headless
  browser (Playwright / Chrome DevTools) through the set: rendered DOM, real clicks, network
  payloads, console errors, and the fail-closed states (`422` / `500` / `503`).
- Failures come back as a `GRADE_*.md` with diagnostics and traces — never the hidden script.
- Rotate the set: a fresh set after a pass, and no set used more than twice.

### 7. No new PR

When a build fails, the lane goes back to the **existing** branch, reads the failure log and
patches in place. No new branch, no new PR.

Also: **no self-merge.** All-green is not enough — the orchestrator reads the diff first. CI
workflows, thresholds and gates are frozen inside feature PRs.

### 8. A watchdog, not a kill switch

A small scheduled script (every 5–15 min) checks each lane's newest report:

- report older than its grace (35 min for 30-min lanes, 65 for hourly) **and** the lane's task is
  not running → start the task once and leave a `NUDGE_<LANE>_<HHMM>Z.md`.
- A lane still running is never killed. The only stop is the wrapper refusing to stack a
  second run of the same lane on top of the first. The sample wrapper below does not do this yet;
  see its known gaps.

### 9. The product owner loop

1. **Fire:** hand the locked blueprint to the orchestrator.
2. **Monitor:** read the reports, not the chat.
3. **Grade:** read the grader's `GRADE_*.md`.
4. **Merge:** only on a blind PASS and a clean diff read.

### 10. Fix the factory, not the widget

If a build takes 90 minutes and fails, **do not hit rerun**. Look for CPU starvation (twelve test
suites on a 2-CPU laptop turned a 20-minute build into 94 minutes — run the swarm on 8+ vCPU /
32 GB), a missing blueprint constraint, or a blind-grader failure. The AI is a fast typist.
You are the architect.

---

## Cost

The author's own figures from their session history, with token counts priced at published API
rates at the time. The logs are not in this repo, and the figures were not checked again for this
README:

| What | Measured | Cost |
| --- | --- | --- |
| 5 DeepSeek headless lanes | one day, 10 PRs merged | ~$45/day, ~$4.50 per merged PR |
| Claude orchestrator sessions, November | 27M output, 123M cache-write, 7.7B cache-read tokens | ~$4.6–5.3k API-equivalent (~$160–185/day) |
| What was actually paid for Claude | flat $200/mo subscription | still hit the weekly ceiling |
| Claude headless lanes | not recorded (`--no-session-persistence`) | not measured |

**Where the money goes:** not writing code. Cache reads were the biggest line, because a long
orchestrator session re-reads its entire history on every turn. On one model, cache reads were
$1.3k of a $1.6k month.

**The fix:** rotate the orchestrator session. Watch the context meter: as it nears 100%, before
the first compaction, have the orchestrator write its state (open PRs, each lane's position,
pending decisions) to the ops folder, then start a fresh session that reads that file first.
Lanes are already cheap on this axis: every run is a fresh session with a short prompt.

---

## The wrapper (one per run)

An example for Windows / PowerShell, run by Task Scheduler as
`powershell -NoProfile -File lane-tick.ps1 -Lane API`. Read the
[known gaps](#known-gaps-in-this-script) before you use it:

```powershell
param([Parameter(Mandatory)][string]$Lane)
$base = "$PSScriptRoot"
$ops  = "D:\fleet\ops"
$cfg  = (Get-Content -Raw "$base\lanes.json" | ConvertFrom-Json)
$cfgLane = $cfg.$Lane        # NOT $lane: PowerShell names are case-insensitive and it would overwrite $Lane

# 1. meant to stop two runs of one lane stacking up (does not work as written: see known gaps)
Get-CimInstance Win32_Process |
  Where-Object { $_.CommandLine -match "FLEET TICK $Lane lane" } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force }

# 2. static parts first (prompt cache), changing parts last
$role   = Get-Content -Raw "$base\$Lane-execute.txt"
$orders = Get-Content -Raw "$ops\ORDERS_STANDING_$Lane.md"
$order  = $orders.Substring($orders.LastIndexOf('## Advisor update'))
$recent = Get-ChildItem $ops -Filter "REPORT_${Lane}_*.md" |
          Sort-Object LastWriteTime -Descending | Select-Object -First 3 |
          ForEach-Object { "----- $($_.Name) -----`n" + (Get-Content -Raw $_.FullName) }
$utc    = (Get-Date).ToUniversalTime().ToString('HH:mm')

$prompt = @"
FLEET TICK $Lane lane. Fresh session; your memory is this prompt.
Repo: $($cfgLane.repo). End the run by writing REPORT_${Lane}_<HHMM>Z_<subject>.md in $ops.
$role

NEWEST ORDER (verbatim; do exactly this; start with 'acting on <its header>'):
$order

YOUR LAST 3 REPORTS:
$($recent -join "`n")

CURRENT UTC TIME: ${utc}Z
"@

# 3. one-shot headless run; prompt via stdin (long prompts break the command line)
Set-Location $cfgLane.repo
$prompt | claude -p --model $cfgLane.model --no-session-persistence 2>&1 |
  Add-Content "$base\logs\$Lane.log"
"=== exit $LASTEXITCODE $utc" | Add-Content "$base\logs\$Lane.log"
```

### Known gaps in this script

- **Step 1 does not prevent stacked runs.** It looks for the prompt text in the command line of
  running processes, but step 3 sends the prompt on stdin, so there is nothing to find. If it did
  find a run, it would stop it, which goes against rule 8. Replace it with a lock file or a named
  mutex, and exit when another run holds it.
- **The orders file must contain at least one `## Advisor update` heading.** Without one, the
  script fails at the `Substring` call.
- **It expects files that you create:** `lanes.json` (below), one `<LANE>-execute.txt` role prompt
  per lane and a `logs` folder, all next to the script, plus the ops folder at the path in `$ops`.

### Linux

A cron schedule with the same timing. You have to write `lane-tick.sh` and `watchdog.sh` yourself:

```cron
# API lane every 15 min, orchestrator checks a minute earlier
16,31,46,1 * * * *  /opt/fleet/lane-tick.sh API
1,31       * * * *  /opt/fleet/lane-tick.sh UI      # 30-min lane
1          * * * *  /opt/fleet/lane-tick.sh DOCS    # hourly lane
*/5        * * * *  /opt/fleet/watchdog.sh
```

### `lanes.json`

```json
{
  "API":  { "repo": "D:\\fleet\\clones\\api",  "model": "sonnet" },
  "UI":   { "repo": "D:\\fleet\\clones\\ui",   "model": "sonnet" },
  "TEST": { "repo": "D:\\fleet\\clones\\test", "model": "opus" }
}
```

---

## Gotchas we hit (so you don't)

| Symptom | Cause | Fix |
| --- | --- | --- |
| Lane ticks exit with an error for an hour, unseen | `$lane = $cfg.$Lane` overwrote the `$Lane` param (PowerShell is case-insensitive) | Use a different name; log every exit code and read it on every check |
| "All lanes offline" after unplugging the laptop | Windows scheduled tasks default to *don't start / stop on battery* | Create every task with `-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries` |
| "The command line is too long" once reports are pasted in | `cmd.exe` 8,191-character limit through the `.cmd` shim | Call the CLI's `node` entry directly, or pipe the prompt on stdin |
| Orders checked after the lanes already ran | In-session cron jitter | One-shot sleep to the exact minute; or put the check a few minutes before the run |
| Lanes ignore new orders and follow their own plan | Order lived only in a file the lane "should" read | Wrapper pastes the newest order into the prompt; lane must quote its header |
| A report claims work the diff doesn't show | Self-reporting | Orchestrator checks every claim against `git`/`gh`; a claim without a commit or verified fact is a failed run |

---

## Quick reference

| Concern | Answer |
| --- | --- |
| Clock | OS scheduler for lanes; the orchestrator's own session for itself |
| Cadence | 15 / 30 / 60 min per lane, by task size |
| Order delivery | Wrapper pastes the newest order into the prompt, verbatim |
| Concurrency | One writer per file; no shared state, no locks |
| Continuity | Last 3 reports in every prompt (or resume one session id) |
| Stalled lane | Watchdog starts it once after grace; never kills a live run |
| Missing client field / server config / dependency | `422` / `500` / `503` |
| Self-grading | Forbidden: blind set outside worker checkouts, separate grader model |
| Failed build | Patch the existing branch; no new PR; no self-merge |
| Hardware | 8+ vCPU / 32 GB for the swarm; the laptop only watches |

---

## Licence

There is no licence file in this repo.
