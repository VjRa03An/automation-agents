# Agentic PMO Suite: backlog

Work in progress. Source: CPO feedback on the hosted demo, plus open design decisions. Status is stated honestly: nothing here is built unless marked Done.

## A. First-run polish (feedback: "first run feels unfinished")
| # | Item | Status |
|---|------|--------|
| A1 | Storage error logged on every click (hosted copy has no `window.storage`): fall back to browser `localStorage`, wrapped so it never throws | Done |
| A2 | Quarterly Plan opens with an empty roster: load the clearly labeled sample roster on first run | Done |
| A3 | Two unscored "Sample Project" placeholders in the ranking: removed (existing copies removed only if never scored) | Done |

## B. Scoring and ranking (feedback: "not enough separation")
| # | Item | Status |
|---|------|--------|
| B1 | Atlas maxes out at 23/23 (Nova and Helix tying at 13 is handled by B2). Add score spread so top programs do not cap out; dollar value within the top band is one option | Open |
| B2 | Tiebreaker for equal scores, by likely business value: dollar value, then value per size point, then risk status, then end date. The ranking shows the reason | Done |

## C. Making the AI visible (feedback: "AI is invisible in the hosted demo")
| # | Item | Status |
|---|------|--------|
| C1 | Pre-generated sample agent outputs for Atlas (charter, plan, status, risk register, dependency tracker, OKR report, prioritization read), labeled "pre-generated sample, not live output". Not covered yet: landing page, gate readiness memo, change-impact memo | Done |
| C2 | Rigor meter moved to the front: second step of the tour, first item and lead card on Getting Started, second in the navigation | Done |

## D. Focus and positioning (feedback: "breadth over depth")
| # | Item | Status |
|---|------|--------|
| D1 | Settle the one job. Working candidate: "Should we do this, now, with this team, and can we defend why?" | Open, needs decision |
| D2 | Decide what to de-emphasize in the demo so the one job leads | Open |

## E. Two tracks on one core (opportunity)
| # | Item | Status |
|---|------|--------|
| E1 | Free startup decision mode: goal check, capacity check, one-page decision memo; data stays in the browser. Same code, stripped-down mode | Open |
| E2 | AI cost control for the free mode: rules-only, or bring-your-own-key | Open |
| E3 | Consulting-engagement version of the full suite | Open |
| E4 | Channel plan (PMI network, accelerators, investors) | Open |
| E5 | Target: 50 active users and three consulting conversations by end of Q1 2027. Needs a decision on privacy-respecting analytics | Open |

## F. Product risk (feedback: "crowded market")
| # | Item | Status |
|---|------|--------|
| F1 | Integration architecture to a credible standard (Jira, Confluence, identity), which is what would make it acquirable. See PRODUCT_GAPS and Path-to-Product doc | Open |

## G. Earlier deferred follow-ups
| # | Item | Status |
|---|------|--------|
| G1 | Bi-weekly views | Open |
| G2 | Executive override | Open |

Keep in sync: README, the one-page docs and the in-app roadmap (about 61%; do not inflate).
