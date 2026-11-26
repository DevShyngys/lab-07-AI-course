# DECOMPOSITION — the task in named parts, before any code

**The task:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value
iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes,
and recommend one route in writing.

Notation used below: `S = capacity + 1 = 11` stock levels (0..10), `A = 11` order sizes (0..10),
`γ = 0.95`, `SEEDS = 0..9`. An order `a` at stock `s` is *legal* only if `s + a ≤ capacity`.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | **Shop specification** | Fixes the one shop every route works on: capacity, prices, costs, demand distribution, start stock, horizon and the delivery fee `K`. Produces the legal-action mask. |
| S2 | **Model construction** | Turns the shop's day-by-day rules into the transition table `P[a, s, s']` and the expected reward `R[s, a]`. Only value iteration and the scorer may read it. |
| S3 | **Scoring rule** | Given any policy, returns its exact expected discounted return from stock 5 in the endless shop. The single judge of every route; regret = optimum − score. |
| S4 | **Route A: order-up-to sweep** | Simulates each "top up to level L" rule (L = 0..10) for a budget of days and keeps the level with the best *simulated* return. Uses the simulator only. |
| S5 | **Route B: value iteration** | Repeats the Bellman optimality backup `Q = R + γ P V`, `V = max_a Q` over the whole table until `V` stops moving; returns the greedy policy. Uses the model only, no days. |
| S6 | **Route C: Q-learning** | Lives in the simulator one day at a time: ε-greedy choice among legal orders, one sampled update of `Q(s, a)` per day; returns the greedy policy. Uses days only, no model. |
| S7 | **Controlled comparison** | Runs S4–S6 on the same shop, γ, scoring rule and seeds; collects score, regret, spread across seeds and cost (days, backups, seconds). |
| S8 | **Condition change and budget study** | Repeats S7 on the shop with a delivery fee `K > 0`, and reruns S4 and S6 at equal day budgets (1k–100k). |
| S9 | **Recording and justification** | Writes all numbers to `results.json` and turns them into a recommendation, with the conditions that reverse it and the limits of the evidence. |

**Completeness check.** Each phrase of the task maps to exactly one subproblem: "the shop" → S1 (and S2 for
its model form); "three routes" → S4, S5, S6; "score by one rule" → S3; "all three" side by side → S7;
"one condition changes" → S8; "recommend in writing" → S9. A reader can check there is no overlap by the
rule *each subproblem owns one artefact*: S1 the params, S2 `(P, R)`, S3 the score function, S4–S6 one policy
each, S7 a comparison table, S8 the fee and budget tables, S9 the two files.

**Why not fewer.** S2 and S3 could be merged into "the model", but S3 is used on *every* route's output while
S2 is an *input* to only one route (S5). Keeping them apart makes it visible that the scorer uses the model
while Q-learning and the sweep must not. S7 and S8 could be one "experiment" step, but S8 changes the shop
(S1) and the budget, so it is a second run of S7 under a different condition, not part of the first.

## 2. Inputs, outputs and data flow

| # | Inputs (name: type, shape) | Outputs (name: type, shape) | When the input is wrong / the result unusable |
|---|---|---|---|
| S1 | numbers from the task: `capacity`, `price`, `unit_cost`, `holding_cost`, `shortage_cost`, `demand_probs` (float, sums to 1), `start_stock`, `horizon`, `K ≥ 0` | `shop: ShopParams`; `mask: bool (S, A)` | reject negative costs or demand that does not sum to 1 (raise, do not continue) |
| S2 | `shop` | `P: float (A, S, S)`, each row sums to 1 for legal `(s, a)`; `R: float (S, A)` | assert row sums; illegal entries are left at 0 and masked downstream |
| S3 | `shop`, `policy: float (S, A)` (rows sum to 1, zero on illegal orders), `γ` | `score: float` (tenge); regret = `optimum − score` | reject a policy that puts probability on an illegal order |
| S4 | `shop`, `γ`, `episodes` (days = episodes × 11 × 100), `seed` | `policy (S, A)` of the best level `L*`, `env_steps: int` | if two levels tie, take the lower one; always legal by construction |
| S5 | `P`, `R`, `mask`, `γ`, tolerance | `V: float (S,)`, `Q: float (S, A)`, greedy `policy (S, A)`, `sweeps`, `backups` | stop after a maximum number of sweeps and report non-convergence; Q on illegal orders is ignored by the max |
| S6 | `shop`, `mask`, `γ`, `days`, `seed`, `α` (decaying with visit count), `ε` | `Q: float (S, A)` (`-inf` on illegal), greedy `policy (S, A)`, `env_steps`, `backups` | if a state was never visited, its greedy action is still taken over legal orders only; a policy with an illegal action is rejected by S3 |
| S7 | `shop`, `γ`, `SEEDS`, the three route functions | per route: mean / sd / min / max score and regret, env steps, backups, sec/run | a route that fails a check is reported as missing, not silently scored |
| S8 | the fee `K`, budgets `(1000, 3000, 10000, 30000, 100000)` | fee table, budget table (regret mean / sd / max per budget) | if the sweep cannot run within a budget (needs ≥ 2 episodes = 2,200 days), report the days it actually used |
| S9 | outputs of S7 and S8 | `results.json`, `JUSTIFICATION.md` | every quoted number must appear in `results.json`; otherwise it is removed |

**Data flow (in order):**

1. S1 → `shop`, `mask`.
2. `shop` → S2 → `(P, R)`.
3. `(P, R)` → S3 (scorer) and → S5 (value iteration). **Nothing else receives `(P, R)`.**
4. `shop` (as a simulator) → S4 and → S6.
5. S5's policy → S3 → `optimum` (the reference for regret).
6. S4's and S6's policies (one per seed) → S3 → scores → regret against step 5.
7. Steps 1–6 for `K = 0` and for the chosen `K > 0` → S7 tables; S4 and S6 at equal budgets → S8 table.
8. S7 + S8 → S9 → `results.json`, then `JUSTIFICATION.md`.

Each row of the table is enough to implement that subproblem alone: for example S5 needs only `(P, R, mask, γ)`
and the convention that it returns a `(S, A)` policy that S3 accepts.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**

- *Information each route may use:* S4 and S6 may only call the simulator (reset / step); S5 may only read
  `(P, R)`. This is the whole point of comparing them, so it is enforced by the data flow above.
- *Held identical across routes (S7, S8):* same `shop`, same `γ = 0.95`, same scorer S3, same start stock,
  same ten seeds for the two random routes. What is **not** identical, and must be reported: the number of
  days each route uses (VI uses 0) and the kind of backup (expected vs sampled).
- *Legality:* every policy must order only `a ≤ capacity − s` (S3, S5, S6).
- *Scoring:* S3 must have no simulation noise, so that regret differences come from the routes, not from the judge.

**Assumptions, and where they matter.**

- A1: the shop is stationary and the demand distribution is known exactly (matters for S2 and S5: VI's
  "optimal" is optimal only for this model).
- A2: zero lead time and lost sales (S2, S4, S6 all share the same day rule).
- A3: the endless discounted shop is the right objective, so the 100-day calendar cut is truncation, not
  termination (matters for S6's last-day update and for S3).
- A4: ten seeds are enough to see whether a difference is bigger than the run-to-run spread (S7, S9).
- A5: Q-learning's defaults (α = 0.5 decaying with half-life 50, ε = 0.2) are reasonable and not tuned per shop (S6).

**Why this split.** It is split by *what each route is allowed to know*, with one shared judge (S3) outside all
three routes. That makes the fairness of the comparison a property of the structure, not of discipline: no route
can be scored by its own estimate.

**Alternative considered and rejected:** splitting *by route*, i.e. three self-contained pipelines
"sweep → its own evaluation", "VI → its own V", "Q-learning → its own Q table", each reporting its own value.
Rejected because each route would then judge itself by a different yardstick (a noisy simulated return, an exact
V, and a biased learned max Q), and the comparison would mix route quality with estimator error. It would also
duplicate the shop and the evaluation three times.

**The assumption that would hurt most if wrong:** A1. If the real demand distribution differs from the model,
VI's policy is "optimal" for the wrong shop and the scorer S3 — which uses the same model — would not notice;
the whole regret scale would be measured against a wrong optimum.
