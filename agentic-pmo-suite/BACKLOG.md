# Portfolio Northstar: backlog

Work in progress. Source: CPO feedback on the hosted demo, plus open design decisions. Status is stated honestly: nothing here is built unless marked Done.

Naming (26 December 2026): the product is now **Portfolio Northstar**, an AI-enabled PMO, with the line "Rules decide. AI prepares the evidence. People approve." The repo folder, the app file name (`pmo-agent-suite.html`) and the hosted link are unchanged so that shared links keep working.

Demo order and value (26 December 2026): the narrated demo and the rail now follow input and AI drafts, fixed rubrics, rules decide, then value after launch. Value Realization is built (3 and 6 month readings, new customers, revenue and CSAT, a portfolio page, one launched sample program). Benefits Realization stays Partial in the roadmap: readings are typed in, there is no link to billing, CRM or survey tools, and no scheduled reminders. Next: use the realized share to calibrate intake estimates, and reminders for due readings.

## A. First-run polish (feedback: "first run feels unfinished")
| # | Item | Status |
|---|------|--------|
| A1 | Storage error logged on every click (hosted copy has no `window.storage`): fall back to browser `localStorage`, wrapped so it never throws | Done |
| A2 | Quarterly Plan opens with an empty roster: load the clearly labeled sample roster on first run | Done |
| A3 | Two unscored "Sample Project" placeholders in the ranking: removed (existing copies removed only if never scored) | Done |

## B. Scoring and ranking (feedback: "not enough separation")
| # | Item | Status |
|---|------|--------|
| B1 | Score spread at the top: programs within 2 points of the maximum get up to +2 ranking points by dollar value, with the reason shown. Only Atlas is in that band in the sample portfolio, so the effect shows only when a second program reaches it | Done |
| B2 | Tiebreaker for equal scores, by likely business value: dollar value, then value per size point, then risk status, then end date. The ranking shows the reason | Done |

## C. Making the AI visible (feedback: "AI is invisible in the hosted demo")
| # | Item | Status |
|---|------|--------|
| C1 | Pre-generated sample agent outputs for Atlas (charter, plan, status, risk register, dependency tracker, OKR report, prioritization read), labeled "pre-generated sample, not live output". Not covered yet: landing page, gate readiness memo, change-impact memo | Done |
| C2 | Rigor meter moved to the front: second step of the tour, first item and lead card on Getting Started, second in the navigation | Done |

## D. Focus and positioning (feedback: "breadth over depth")
| # | Item | Status |
|---|------|--------|
| D1 | Settle the one job. Working candidate: "Should we do this, now, with this team, and can we defend why?" | Done: the one job is Portfolio Diagnosis (rules only, a person approves) |
| D2 | Decide what to de-emphasize in the demo so the one job leads | Done: tour, Getting Started and the rail now lead with Portfolio Diagnosis; Quick Start guide added |

## E. Two tracks on one core (opportunity)
| # | Item | Status |
|---|------|--------|
| E1 | Free decision mode (the Decision Check tab, or `#decision-check`): goal check, capacity check, ranking and cut line, one-page decision memo; data stays in the browser. Same rubric and tiebreaker as the full suite | Done (prototype; example data, no login) |
| E2 | AI cost control: rules-only chosen. The mode makes no AI calls. Bring-your-own-key is not built | Done (rules-only) |
| E3 | Consulting-engagement version of the full suite | Open |
| E4 | Channel plan (PMI network, accelerators, investors) | Baseline stated 21 Dec 2026: no active users, only the builder and tester. Proposed first channel: direct demos to PMO leaders in the builder's own network (the CPO, the 5 Jan 2027 PMO leader, then others). Awaiting confirmation. Other channels only after demos show interest |
| E5 | Target: 50 active users and three consulting conversations by end of Q1 2027. Built: an on-device usage page and a copyable summary, with an active user defined as someone who completes a decision memo. Not built: automatic counting, which needs a server | Partly done |

## F. Product risk (feedback: "crowded market")
| # | Item | Status |
|---|------|--------|
| F1 | Integration architecture to a credible standard (Jira, Confluence, identity), which is what would make it acquirable. See PRODUCT_GAPS and Path-to-Product doc | Open |

## G. Earlier deferred follow-ups
| # | Item | Status |
|---|------|--------|
| G1 | Bi-weekly views | Open |
| G2 | Executive override | Open |
| H2 | Rebalance Report: one page joining the rebalance record, Decision Check and decision log, with a copy button and a marked preview before anything is recorded | Done (prototype). Whether smaller companies want it is untested |
| H1 | Onboarding: Ask the Guide (26 fixed topics, rules only) and a narrated demo with browser voice and captions | Done (prototype). Not a recorded video; the voice depends on the viewer's browser |

| H3 | Capacity truth: non-project load per TPM, skills tags, scarce people with booked-until dates, ready-to-start check and key-person flag on the Portfolio Diagnosis, and a "waiting on a decision" signal | Done (prototype). Hand-entered, not read from an HR or resource tool; no program-to-project hierarchy (a program is a funded initiative) |
| H4 | Import an existing portfolio (spreadsheet) and group projects under programs | Open. Not tested at 60-project scale |

Keep in sync: README, the one-page docs and the in-app roadmap (about 61%; do not inflate).
