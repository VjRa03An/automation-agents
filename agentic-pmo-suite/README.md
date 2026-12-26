# Portfolio Northstar

[![Try the app](https://img.shields.io/badge/Try_the_app-live_demo-2ea44f?style=for-the-badge)](https://vjra03an.github.io/automation-agents/agentic-pmo-suite/pmo-agent-suite.html)

**Rules decide. AI prepares the evidence. People approve.** The diagnosis, ranking and rebalance rules are fixed and traceable; AI suggests scoring inputs and drafts supporting documents; a named person makes every decision.

**The flow:** people give the input and AI drafts the documents; fixed rubrics score the work; rules decide and a named person approves; and 3 to 6 months after launch, the value delivered is checked against what was promised.

*Work in progress. Opens with sample data; the "Generate with AI" buttons need the Claude API and will not run in the hosted version.*

## Start here

| | What it is | Read time |
|---|---|---|
| 🚀 **[Quick Start (PDF)](Portfolio-Northstar-Quick-Start.pdf)** | One page: your first 15 minutes, in order, starting with the Portfolio Diagnosis, with what you should see at each step | 2 min |
| 🎬 **[Demo video (MP4)](Portfolio-Northstar-Demo.mp4)** | About 6 minutes, sample data, with a synthetic voice-over and captions. The same walkthrough plays inside the app under Ask the Guide | 4 min |
| 📄 **[Overview (PDF)](Portfolio-Northstar-Overview.pdf)** | One page: what the suite does, capability by capability, and why each matters | 2 min |
| 🗺️ **[PfMO Function Map (PDF)](PfMO-Function-Map.pdf)** | One page: the 14 standard Portfolio Management Office functions, mapped against what this prototype covers today | 2 min |
| 🧭 **[Path to Product (PDF)](Portfolio-Northstar-Path-to-Product.pdf)** | One page: the seven gaps between this prototype and a production tool, and a phased plan with exit gates | 2 min |
| 👤 **[Role-Based User Guide (PDF)](Portfolio-Northstar-Role-Based-User-Guide.pdf)** | Where to click and what you decide, for requesters, TPMs, PMO leads and executives | 5 min |
| ▶️ **[Try the app](https://vjra03an.github.io/automation-agents/agentic-pmo-suite/pmo-agent-suite.html)** | Click through the portfolio tracker, priority ranking, **rigor meter**, intake and TPM capacity views with sample data | 5 min |
| 💻 **[Source (`pmo-agent-suite.html`)](pmo-agent-suite.html)** | The full single-file app | — |

> **Status:** work in progress, a personal prototype. In the hosted version the screens, scoring and overrides all work; the "Generate with AI" buttons need the Claude API and won't run there (see *Known limitation* below). The `.docx` versions of both one-pagers are also in this folder if you'd like to edit or comment on them.

## Putting it in place: two starting points

This is a prototype, so these are recommended adoption routes, not built features. The phased plan is in the [Path to Product](Portfolio-Northstar-Path-to-Product.pdf) one-pager.

**A new PMO, starting fresh**
1. Set the rules first: OKRs, TPM roster and capacities, scoring weights, the capacity guardrail.
2. Agree AI ground rules: what data may go to a model, who reviews drafts, cost limits.
3. Open intake: requesters submit, agents triage and propose scores, the PMO lead approves and allocates.
4. Run programs in it: artifacts, stage gates, change control.
5. Report from it: tracker, OKR, capacity and financial views, with executives making the gate calls.

**An existing PMO, already running**
1. Map what exists: the artifacts, the tools they live in, and where the team loses time. Do not rebuild what works.
2. Start with one workflow in shadow mode: agents draft status reports, charters or risk registers beside the official process, which stays the source of truth.
3. Calibrate to your rules: load your OKRs, roster and capacities, then back-test the scoring on last quarter's real funding decisions.
4. Pilot a quarter on two or three live programs; measure time saved, draft completeness and active use.
5. Connect later: read from Jira and Tempo first, write back only once it has proven its value.

Not built yet for either route: login and roles, a shared database, an admin screen for the rules (they are in the code today), importing an existing portfolio, and real Jira or Confluence connections. People keep making the decisions; the agents draft and propose.

## Quick tour (5 minutes)

New here? The app opens with a short first-run tour, and the **Getting Started** tab has a checklist of things to try and what is real versus sample. You can replay the tour from there.

[Open the app](https://vjra03an.github.io/automation-agents/agentic-pmo-suite/pmo-agent-suite.html). It loads with sample programs, TPMs and intake requests, so you can click around right away. Changes are kept in your browser only (local storage), so they stay on that browser and device; clearing site data resets it.

- **Rebalance Report.** One page that joins the rebalance record, the Decision Check and the decision log; copy it as text. Before a rebalance is recorded it shows a marked preview.
- **New here? Open Ask the Guide.** It plays a narrated demo (about 7 minutes, in the order the suite works, using your browser's built-in voice, or captions only) and answers onboarding questions from 23 fixed topics. It is rules only, with no AI call, and says so when it does not know.
1. **Submit a request.** Go to **Intake** and fill in **Submit New Request**: a name, a short description, the sponsor, a rough budget, and the rigor questions (complexity, integration, stack layers, release type). You can also paste a meeting transcript and let the Intake Agent fill the form. The AI drafts and suggests; a person reviews. The request is scored right away by a fixed rubric.
2. **Review it like a PMO lead.** Click any request in the Intake list to see its score breakdown. Override a score if you disagree; the override is badged and can always be reverted.
3. **Approve it, then open the program.** Click **approve** and assign a TPM. The app warns you if an assignment would put a TPM above 80% capacity and asks you to confirm (check **TPM Team** to see why); confirmed exceptions are logged in the Audit Log. The approved request becomes a program and **keeps its rigor level**. Open **Programs**, then **Atlas**, to see the documents the AI drafts from the program record (the Atlas samples are pre-generated and labeled).
4. **Then the Rigor Meter.** Each program is scored on complexity, integration, the parts of the stack it touches and release type, and the score recommends a light, standard or high-rigor process. Move a slider to override it; the override is badged and reversible. It is rule-based arithmetic, not an AI guess.
5. **See the portfolio.** Start on **Portfolio Tracker** for status, budget and TPM allocation across all programs. Then open **Priority Ranking** to see every program and request ranked by the same scoring rubric, with the cut line set by TPM capacity.
6. **Now the Portfolio Diagnosis.** This is the one job: it reads the portfolio, lists the programs to focus on first (red or amber status, cost or schedule signals, a held gate) and proposes at most 3 programs to stop and 3 to start, only where a waiting program beats an in-flight one by at least 3 score points. It is rules only, with no AI call. Nothing changes until a named approver records it in the Quarterly Plan. A challenger held at a stage gate is never proposed as a start. The sample data produces one swap you can take to the record.
7. **Check the value after launch.** Open **Value Realization** to see what launched programs promised against what was measured 3 and 6 months later (net new revenue, new customers, NPS, CSAT). Open the sample program **Harbor** and its Benefits tab for the detail. Readings are typed in by people, and the launched program is a sample.
8. **Check the trail.** Open **Audit Log**: every score, override, approval and rigor change is recorded with who made it (set your name under **Acting as**).

**Decision Check (free mode).** Open the **Decision Check** tab, or add `#decision-check` to the page address to open only that tool. List your goals, your capacity (in size points) and your candidate initiatives. It checks that each initiative is tied to a goal, ranks them with the same rubric and tiebreaker, draws the cut line at your capacity, flags goals with no funded initiative, and writes a one-page decision memo you can copy. You can overrule any result with a reason, and the memo records it. It is rules only: no AI calls, and your data stays in your browser. It loads with made-up example data that you can clear. Value is read from a dollar figure and customer reach only, so the score tops out at 20 in this mode.

**Usage (this device).** The **Usage** tab shows counts this browser has recorded (days active, initiatives added, memos completed) and a plain-text summary you can choose to share. Nothing is sent anywhere, so users cannot be counted automatically; a count exists only if someone sends the summary on.

**Want more?** Open any program from **Programs** to see the seven document agents (charter, plan, status report, risk register and more). The **Atlas** sample program ships with pre-generated sample outputs (charter, plan, status report, risk register, dependency tracker, OKR report and a prioritization read), each clearly labeled "pre-generated sample, not live output" and never logged as an agent run, so you can see what the agents produce without running them. The **Generate with AI** buttons need the Claude API, so they don't run in this hosted version; see *Known limitation* below.

---

A single-file, agentic Program/Project Management Office (PMO) tool. Instead of one generic chatbot, it uses a set of purpose-built, named AI agents — each with its own system prompt — to draft every standard PMO artifact for a program, and to run intake triage and prioritization scoring.

Built as a working tool and as a demonstration of agentic-AI PMO/TPM tooling design.

## What it does

- **Program Tracker** — a portfolio view of all active programs, their RAG status, phase, budget, and TPM (Technical Program Manager) allocations.
- **Intake** — a lightweight submission form (name, description, Executive Sponsor, rough budget — the only fields a human must supply) that an **Intake Agent** triages: it drafts the problem statement, checks value-proposition quality, assesses OKR alignment, and drafts the fuller charter-feeding content (requirements, success criteria, scope, constraints, known risks) for a human reviewer to accept or override.
- **Prioritization scoring** — every intake request and program is scored by a **Prioritization Agent** against a fixed rubric:
  - **OKR tie is a hard gate** — if a request isn't tied to a company OKR, it scores 0 regardless of size or complexity.
  - **Tiebreaker for equal scores** — programs with the same score are ordered by likely business value: higher dollar value first (net new revenue for Product, revenue at risk for Platform), then higher value per size point, then red before amber before green, then earlier end date. The ranking shows the reason. Dollar figures are self-reported at intake, so the order is only as good as the entries.
  - **Top-band spread** — when two or more programs score within 2 points of the maximum, each gets up to +2 ranking points in proportion to its dollar value against the largest in that band, so the score cap does not hide differences. The score, the threshold and the recommendations do not change; only the order. In the sample portfolio only Atlas reaches that band, so you will not see it until a second program does.
  - Size (S–XXL), team spread (with a global bonus), and complexity.
  - A 9-point value/quality component that branches by initiative type:
    - **Product** initiatives are scored on customer impact %, new customers, and net-new revenue.
    - **Platform** initiatives are scored on existing-customer coverage %, customers at risk of churn, and revenue at risk — so infrastructure/reliability work isn't structurally penalized just because it doesn't generate new revenue directly.
  - Every agent-generated score can be overridden by a PMO/engineering leader, with the override clearly badged and always revertible back to the agent's original assessment — the system never silently overwrites a human decision.
- **TPM capacity governance** — allocating a TPM above 80% of their stated capacity triggers a warning and needs explicit confirmation (it warns rather than hard-blocks); both the Intake approval flow and manual allocation changes are checked, and confirmed exceptions are logged.
- **Change control** — a program's schedule, budget, TPM allocation or scope can only change through a change request. Plain rules check it against the capacity heat map and financial metrics, an optional advisory agent drafts an impact memo, and a named approver approves, returns or rejects. Each program keeps a full change log (requests, discussion notes, resubmissions, decisions) next to its other recorded edits; scope changes are recorded but not applied to the charter or plan. Baseline versioning and notifications are not built.
- **Leadership roster** — a named list of leaders, and a prerequisite on the Quarterly Plan. Each business line needs one top product leader and one top engineering leader, who must be different people; executives can be listed too. A quarter commit is a shared commitment: anyone can propose it, and it is committed only when the top product leader and the top engineering leader of the business line both approve (the proposal freezes the funded set as it stood). A full replan needs the same two approvals. Each program (and intake request) carries a business line, and a quarter is committed per business line: only that line's programs are frozen in its baseline. The cut line, TPM capacity and warnings stay portfolio-wide because TPMs are shared. Programs without a business line are not in any commit. There is no login, so anyone using the app can edit the roster; edits are logged with the name given. OKR entry is not built yet, so nothing gates it.
- **Quarterly Plan** — a planning wrapper: pick a quarter, review inputs and demand, draw the cut line, and have a named approver commit the funded set. Committing (once both leaders approve) saves a versioned baseline (end date, budget, TPM allocation); re-baselining needs a rationale. A run view compares the baseline with today, and change requests show their effect against it. Nothing is cancelled or defunded. A quarter-end review lists each committed program's outcome (delivered, in flight, past its committed end), end-date and budget drift and benefits against promise, and records the reviewer's lessons. Bi-weekly views are not built yet.
- **Rebalance meter** — on the Quarterly Plan. Rule-based signals (a stronger request than an in-flight program, drift from the committed baseline, cost or schedule trend, a held gate, a blocking program in trouble, an OKR with nothing committed, sustained over-capacity, benefits well below promise) set the light to Hold steady or Review for rebalance. A signal only opens the question; acknowledging one needs a named person and a reason. Decisions are recorded with a trigger, a cause tag and what was stopped, and the last 12 months are counted (planned, unplanned, knowable at planning, reversed). Thresholds are unvalidated defaults. A person can declare mandatory work or a strategic shift, which sets the meter to Rebalance required until it is resolved. An exploration reserve (up to 10% of each TPM's capped capacity) is a planning guideline that warns and does not block. A rebalance record covers at most 3 programs out and 3 in, and shows the TPMs affected. Past a threshold of programs touched in a quarter (default 10, editable) the meter recommends a full replan instead. A full replan needs approval from the top product leader and the top engineering leader of its business line (two different people, taken from the roster); it is recorded and restarts the counter, but the tool does not pause any program, and names are self-declared. Product/platform mix drift and stale programs are not covered yet.
- **Cut-line scenarios** — on Priority Ranking, slide the funding line and see what funding fewer programs would free (TPM capacity, unspent budget) and cost (OKRs left uncovered, blocked work, revenue forgone or exposed). You can protect a program below the line and save scenarios to compare. It is a what-if: no program changes, and saving only writes to the Audit Log.
- **Capacity truth** — the TPM Team page takes a non-project load per TPM (coaching, support) that reduces the cap, skills tags, and a list of scarce people outside the PMO with booked-until dates. The Portfolio Diagnosis then says whether each proposed start is ready now or when it could realistically begin, flags key-person risk, and counts a decision that has waited 7 days or more as a signal. Everything is typed in by people; nothing is read from an HR or resource tool. In this prototype a program means any funded initiative; there is no program-to-project hierarchy yet.
- **Benefits and Value Realization** — each program has a Benefits tab that compares the value promised at intake (customer impact, new customers and revenue, or for platform work coverage, churn risk and revenue protected, plus an NPS and CSAT promise entered there) with readings people record 3 and 6 months after launch. The **Value Realization** page rolls this up across the portfolio, rates each program against its promise, shows how much of the promised value was realized on average and flags readings that are due. Readings are entered by hand and kept as an append-only series; there is no connection to billing, CRM or survey tools and no scheduled reminders. Harbor (launched) and the Atlas interim reading are labeled samples.
- **Jira and Confluence integration mock-ups** — each program has an *Integrations (mock)* tab showing the Jira project, epics (from the requirements) and stage-gate tasks, and the Confluence page tree, that a hand-off would create, plus the request payload. A simulated sync shows how updates would behave (existing issues kept, new ones created, unmatched ones flagged). **It is a mock-up: nothing connects to Atlassian and no data leaves the page.** Tooling & System Integration stays Not Yet on the roadmap.
- **Rigor meter (right-sized process)** — one method doesn't fit every program. Each program is scored on four parameters: complexity, integration (none, internal teams, or an external partner), the parts of the stack it touches (front end, back end, middleware, data, reporting), and release type (maintenance, enhancement, new build). The 0–8 score sets a rigor level, and each level comes with a recommended process:
  - **High** (score 6–8): stage gates with formal sign-off, a steering committee, a full RAID log, formal change control, weekly executive status.
  - **Medium** (3–5): milestone reviews, RAID-lite, bi-weekly status, a change log decided at Director level.
  - **Low** (0–2): short iterations that ship early and learn ("go ugly early"), team-level tracking, status in the team channel.

  The rigor profile is **captured at intake**: every request is scored when it's submitted, shown in the intake list and on a pipeline view, and **inherited by the program on approval**, so programs enter execution with their process already decided.

  A leader can move a slider to override the level; like score overrides, it is badged, always revertible, and recorded in the Audit Log. The approach comes from a rigor meter I first built as Director of Quality & Process at Genesys, where 3-week maintenance releases carried waterfall overhead and long-running work ran full waterfall when it should have iterated.
- **Seven grounded artifact agents**, one per program, each generating from a shared program-context object (objective, value proposition, requirements, success criteria, scope, constraints, known risks, quantified impact metrics) rather than inventing content from scratch:
  1. Charter
  2. Project Plan
  3. Status Report
  4. Risk Register
  5. Dependency Tracker
  6. OKR Report
  7. Program Landing Page

  Each artifact type is generated against a **fixed section template** (see `ARTIFACT_TEMPLATES` in the source) — the agent is instructed to use the exact section headers, in order, so output is structurally consistent and checkable run over run, not freeform markdown that varies each time.

- **Voice/transcript intake** — an intake submitter can paste a meeting transcript (or use best-effort live browser dictation) and a **Transcript Parser Agent** fills the intake form fields directly.
- **Structural, non-agent guardrail**: an OKR-vs-metrics consistency check flags when a program's named OKR (e.g. a cost-reduction objective) doesn't actually match the category of metric it's tracking (e.g. churn-risk/coverage figures) — catching a real data-quality gap the system should catch itself rather than relying on an agent to notice it inconsistently.

## Architecture

This is intentionally a **single self-contained HTML file** (`pmo-agent-suite.html`) — plain JS, a small client-side state object, and direct calls to the Anthropic Messages API. Each "agent" (`charter-agent-v1`, `intake-agent-v1`, `prioritization-agent-v1`, `transcript-parser-agent-v1`, etc.) is a differently-prompted call to the same model, not a separate service — the separation is in the prompt design and the structured output contract (fenced blocks like ` ```score ``` ` / ` ```draft ``` ` that get parsed back into state), not in infrastructure.

## Known limitation — running this outside Claude.ai

The `fetch()` calls to `https://api.anthropic.com/v1/messages` work when this file is opened as a Claude.ai artifact, which injects API access into that sandboxed context. **Opened as a plain HTML file anywhere else (including from this repo), the "Generate with AI" buttons will not work** — there's no API key in this file (a real key can't safely ship in client-side JS anyway).

To actually run the AI generation outside of Claude.ai, you'd need to add:
1. A backend proxy (a small serverless function or server) that holds a real `ANTHROPIC_API_KEY` and forwards requests
2. A change to the `fetch()` calls in this file to hit that proxy instead of the Anthropic API directly

That restructuring (splitting this into `index.html` / `app.js` / a backend function, plus a deploy target) is a planned follow-up, not yet done here.

## State / persistence

All state (programs, TPMs, intake queue, generated artifacts) lives in `window.storage` when run as a Claude.ai artifact. When run as a plain page (for example the hosted copy), it falls back to the browser's `localStorage`, so it persists on that browser and device only; clearing site data resets it. On a first run the app loads a clearly labeled sample roster so the Quarterly Plan is usable straight away.

Open work is tracked in [BACKLOG.md](BACKLOG.md).
