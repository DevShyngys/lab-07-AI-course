# JUSTIFICATION — which route, and why
All the numbers here are from my own run of lab07_three_routes.ipynb and they are also in results.json. Setup for everything below unless I say otherwise: γ = 0.95, scoring with score_policy (exact discounted return from stock 5, endless shop), seeds 0–9. For Q-learning I kept the default settings (α = 0.5 decaying as α / (1 + n/50), ε = 0.2) and 100,000 days. The sweep used 30 episodes per level, which is 33,000 days.

Two rules for the whole document:

- **Every number you quote must be one your own notebook printed** (it is also in your `results.json`).
  Give the shop, the fee, the number of seeds and the number of days it comes from.
- **Argue from the measurements and from the principles underneath them together.** A number with no
  reason behind it, or a reason with no number, is half an argument.

The guiding questions are prompts, not a form.

## 1. What was held identical

I wrote three functions: bellman_backup for value iteration (Q = R + γ·P·V, and −∞ for orders that don't fit on the shelf), and epsilon_greedy and q_update for Q-learning. The choice picks a random legal order with probability ε and the best legal one otherwise. The update moves Q(s,a) a step α towards r + γ·max Q(s',a'), where the max is only over legal orders. Everything else (the shop, the drivers, the sweep, the scoring, compare_strategies) was given and I didn't change it.

Both checks passed: check_bellman_backup: all three tests passed and check_q_learning: all tests passed. The backup check tries V = 0 (then Q has to equal R), a constant V (this catches a wrong discount) and an uneven V compared with values computed straight from day_outcome (this catches summing over the wrong axis of P). The Q-learning check tests the greedy choice at ε = 0, that ε = 1 only gives legal orders and spreads them out, how often the greedy order comes up at ε = 0.2, and one update by hand (10 → 18.7) that must not touch any other cell. The checks don't show that Q-learning actually converges, or how ties are broken. I can only see convergence from the scores.

What was the same: one shop object, one γ = 0.95, one scoring function for all three routes, and the same ten seeds for the two routes that use randomness. All of this is set in cell 3 (GAMMA, SEEDS, SHOP) and compare_strategies uses it for every route in Part 3 and Part 4b.

What was not the same, and this matters a lot: what each route knows and how many days it uses. Value iteration used 0 days but it reads the whole transition table. The sweep used 33,000 simulated days and Q-learning used 100,000. The backups are also different kinds: value iteration did 25,476 expected backups (386 sweeps) on the lecture shop and 24,882 at K = 200, while Q-learning did 100,000 sampled ones. In 4c the days are made equal, except that at 1,000 and 3,000 days the sweep still needed 2,200 days because it needs at least two episodes.

## 2. Why each route behaves as it does

Order-up-to sweep. This route can only give back a rule like "fill the shelf up to S every day". So it can never be better than the best rule of that type. In the lecture shop that's fine: value iteration's policy is "order up to 4 when stock ≤ 3", which is just order-up-to-4, and the sweep found it on all ten seeds (regret 0.0). With a delivery fee the best policy changes. At K = 200 it becomes "order up to 6 when stock ≤ 2": order less often, but more at once, so you pay the fee fewer times. The sweep can't express that, so it gets stuck on level 4 with regret 983.3. More days don't help: it was 983.3 at both 29,700 and 99,000 days. More samples only fix the error of estimating which level is best. They can't fix the fact that the right answer isn't in the list. This route stops working whenever the best policy isn't order-up-to, for example with fixed costs, delivery delays or several products.

Value iteration. The Bellman optimality backup is a contraction with factor γ. Every sweep shrinks the error in V by at least γ, so V goes to V* and the greedy policy from V* is optimal. That's why its score is the optimum (8,460.2 on the lecture shop, 6,065.5 at K = 200), and why it found the "order up to 6 when stock ≤ 2" shape without being told. With γ = 0.95 it needs quite a lot of sweeps (386), but each one is cheap and the whole thing took 0.02–0.03 s. The weak point is that it needs P and R. If the demand distribution is unknown or wrong, it will be exactly optimal for the wrong shop. It also needs a table small enough to sweep. Here it's 11 × 11, but with many products the number of states blows up.

Q-learning. It solves the same Bellman equation, but from samples: every day gives one noisy sample of the backup. If every pair keeps getting visited and the step size goes down, Q goes to Q*. So I expected it to get close to the optimum with enough days, to vary between seeds, and, unlike the sweep, to be able to learn the "order rarely but more" shape. That's what happened. At K = 200 with 100,000 days its mean regret is 86.2, against 983.3 for the sweep, and on seed 0 in the lecture shop it found exactly the optimal policy. But it's noisy: sd 108.2, and the worst seed had regret 373.9. It stops being useful when days are expensive or few. At 1,000 days the mean regret is 641.8 and the worst seed is 1,424.8. With a constant step size the policy keeps jumping around (the README shows this), and if the shop changes over time, old days give wrong information.

## 3. What was measured

Everything was run with the settings from the top of this file. Running the notebook from top to bottom gives the same numbers.

Lecture shop, no fee (Part 3). Optimum 8,460.2.

Sweep: regret 0.0 on all 10 seeds (sd 0.0), 33,000 days, chose level 4 every time.
Value iteration: regret 0.0 (it defines the optimum), 0 days, 25,476 backups, 0.02 s.
Q-learning, 100,000 days: mean score 8,421.0, sd 41.5, min 8,341.5, max 8,460.2, so mean regret 39.2. 4.67 s per run.

Fee K = 200 (Part 4b). Optimum 6,065.5.

Sweep: 5,082.2 on all 10 seeds, regret 983.3, 33,000 days.
Value iteration: regret 0.0, 0 days, 24,882 backups, 0.03 s, policy "order up to 6 when stock ≤ 2".
Q-learning, 100,000 days: mean 5,979.3, sd 108.2, min 5,691.6, max 6,044.3, so mean regret 86.2.

Why I chose K = 200. In the 4a table the sweep's regret grows with the fee: 54.3 at 50, 352.1 at 100, 983.3 at 200, 1,896.2 at 300. At 50 the difference is too small to tell routes apart well. At 200 it's big, about 16 % of the optimum, and the optimal policy clearly has a different shape. 200 tenge is also the margin on one unit, so it's a realistic fee and not an extreme one. And the README has the instructor's numbers at 200, so I could compare with them.

Same number of days (Part 4c, K = 200, 10 seeds). Regret, mean ± sd (worst seed):

days	Q-learning	sweep (days it actually used)
1,000	641.8 ± 355.3 (1,424.8)	1,004.2 (1,192.5), 2,200 days
3,000	351.4 ± 221.3 (747.6)	1,004.2 (1,192.5), 2,200 days
10,000	204.6 ± 203.2 (687.3)	1,004.2 (1,192.5), 9,900 days
30,000	46.2 ± 40.5 (135.5)	983.3 (983.3), 29,700 days
100,000	86.2 ± 108.2 (373.9)	983.3 (983.3), 99,000 days

Q-learning has the lower mean regret at every budget. Two things to be careful about. At 1,000 days Q-learning's worst seed (1,424.8) is worse than the sweep's worst (1,192.5), so on a bad run it can lose. And the jump from 46.2 at 30,000 days to 86.2 at 100,000 is smaller than the spread (sd 40.5 and 108.2), so I can't say that more days made it worse.

Why regret and the same seeds. With a fee all scores drop (the optimum goes from 8,460.2 to 6,065.5), so raw scores from different shops can't be compared. Regret is "how far from the best possible in this shop", in tenge, and it still makes sense when scores are low or negative, unlike a percentage. Using the same seeds means both random routes see the same demand, so a difference between them comes from the route and not from luck. The spread over the ten seeds shows which differences are bigger than the noise.

## 4. The choice, and what would reverse it

I recommend value iteration, for a manager who knows the demand distribution or can estimate it. For example, someone with a few months of sales records who can count how often customers ask for 0, 1, … 6 units. Then they have P and R. For this manager a real day of experience costs a real day of profit. Value iteration costs zero days and 0.03 s of computing, and it gives the exact optimum.

Compared with the other two at K = 200:

vs the sweep: 983.3 tenge better, and the sweep can't catch up with more days (983.3 at both 29,700 and 99,000 days).
vs Q-learning: 86.2 better on average and 373.9 better on the worst seed. And Q-learning needed 100,000 days, which is about 274 years of a real shop. Even its best result in 4c, regret 46.2 at 30,000 days, is about 82 years.

When I would choose differently.

No fee and the manager wants a simple rule: the sweep is just as good here (regret 0.0 on every seed), "fill up to 4" is easy to explain, and no model is needed.
No reliable model, but a good simulator: Q-learning. At K = 200 it beats the sweep at every budget I tried because it can learn the "order rarely but more" shape. It needs around 30,000 simulated days to get close (regret 46.2).
No model and no simulator, only real days: none of the three is good. After 1,000 real days (almost 3 years) Q-learning still has mean regret 641.8 and 1,424.8 on the worst seed. It's better to estimate demand from those days and run value iteration on the estimate.
A much bigger problem (many products, delivery delays): a full table becomes too big, and you would need function approximation. That's outside this lab.

## 5. What this comparison cannot settle

It's one shop with one demand distribution and one γ. I only changed the fee: six values in 4a, and the full comparison only at K = 200. I didn't change demand, capacity, delays or γ.
Ten seeds are enough to see that 983.3 (sweep) vs 86.2 (Q-learning) is way bigger than the spread (sd 108.2). They're not enough to rank Q-learning's budgets above 10,000 days: 10,000 (204.6 ± 203.2), 30,000 (46.2) and 100,000 (86.2) overlap within one sd.
I didn't change Q-learning's settings (α = 0.5, half-life 50, ε = 0.2). Other settings could change the 4c curve, and the README shows that a constant α can make it much worse. So "about 30,000 days" is true only for these settings.
The scoring uses the same model as value iteration. If real demand is different from demand_probs, value iteration's "regret 0" isn't real, and my comparison can't see it because every score comes from that model. This is the biggest limit of my recommendation: it only holds if the manager's demand estimate is right.
What I would run next: more seeds (around 50) for 4c; a test where value iteration uses a demand distribution estimated from N simulated days and is scored on the true one, to see how much data the recommended route really needs; and a small search over α and ε.

So my conclusion in section 4 is really "value iteration is the right choice if the model is right". The numbers show how much it wins when that's true, not how well it holds up when it's not.

## 6. AI-use declaration

I used Claude (Anthropic) as an occasional assistant while working on this lab.

- **DECOMPOSITION.md:** I asked Claude for suggestions on how to structure the document and organize the main ideas. I reviewed the content myself.
- **Notebook:** I asked Claude for help with implementing the three functions (`bellman_backup`, `epsilon_greedy`, `q_update`). Claude provided code suggestions, which I used in Google Colab. I ran the notebook myself, checked the results, and verified that both checks passed.
- **JUSTIFICATION.md:** I used Claude to get suggestions on how to explain my results and make the text clearer. The numerical results and conclusions are based on my notebook output and `results.json`.

I mainly used Claude as an assistant to get advice, clarify concepts, and improve my understanding of the assignment. I reviewed the work and can explain the main concepts, including Bellman backup, value iteration convergence, Q-learning, exploration, decreasing learning rates, and why a simple order-up-to policy cannot represent the optimal policy in this problem.
