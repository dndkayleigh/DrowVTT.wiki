# GPT-5 Packet Benchmark

> A consolidated benchmark summary for GPT-5 packet latency testing in the DrowVTT combat controller.

## Overview

This benchmark evaluates how different AI turn-packet formats affect GPT-5 response latency in the VTT combat system.

The core question was simple: which packet format gives the best response speed without assuming that smaller packets are always better?

The benchmark compared one full verbose packet against several compact variants that:

- compress token and board context
- limit legal move candidates
- limit legal attack windows
- summarize the active token statblock

The result is a mixed but actionable picture: compaction usually helps, but not uniformly. The strongest production default candidate is `compact_moves5`.

## Executive Summary

- **Best default:** `compact_moves5`
- **Fastest overall mean latency:** `compact_moves5_attacks6`
- **Why not use the fastest variant as the default?** Its edge over `compact_moves5` was tiny, while `compact_moves5` was the more stable choice overall.
- **Best fallback/baseline:** `full`
- **Do not use as default:** `compact_summary`

In practice:

- `compact_moves5_attacks6` had the best mean TAT at **40.35s**
- `compact_moves5` was essentially tied at **40.55s**
- `full` averaged **47.64s**
- `compact_summary` averaged **48.51s** and had the worst variance

## Benchmark Design

### Model

- `gpt-5`

### Metric

- Turn-around time (`TAT`) in milliseconds
- Measured around the `responses.create()` API call

### Test Matrix

- 6 combat scenarios
- 8 packet variants
- 3 runs per scenario/variant pair
- 144 API calls total

### Data Artifacts

The benchmark artifacts live in the repository under:

- `backend/benchmark-results/packet-latency-2026-03-28-runs3.summary.json`
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.overall.csv`
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.runs.csv`
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.raw.log`

## Scenarios

### `duel-goblin-vs-acolyte`

A minimal 1v1 melee case with a short statblock.

### `ranged-bandit-crossfire`

A spread-out ranged skirmish with several 1x1 tokens.

### `crowded-ogre-frontline`

A dense melee board with a large creature and tight occupancy pressure.

### `air-elemental-flank`

A mobile large-creature case with repositioning pressure.

### `boss-dragon-vs-party`

A boss-turn scenario with a large statblock and clustered targets.

### `aboleth-control-web`

A controller-style scenario with a long statblock and several anchor units.

## Packet Variants

### `full`

The full verbose packet.

Includes:

- full rules section
- full token descriptions
- occupied-space listing
- full active-token statblock

This is the baseline variant.

### `compact_base`

A shorter packet that compresses board and token information while keeping compact legal guidance.

### `compact_moves5`

Compact packet with legal move candidates limited to 5.

### `compact_attacks6`

Compact packet with legal attack opportunities limited to 6.

### `compact_summary`

Compact packet using a summarized active-token statblock instead of the full statblock.

### `compact_moves5_attacks6`

Compact packet with:

- move candidates limited to 5
- attack opportunities limited to 6

### `compact_moves5_summary`

Compact packet with:

- move candidates limited to 5
- summarized statblock

### `compact_moves5_attacks6_summary`

Compact packet with:

- move candidates limited to 5
- attack opportunities limited to 6
- summarized statblock

## Overall Results

### Mean Latency Ranking

| Rank | Variant | Mean TAT | Median TAT | Stddev | Faster Than `full` |
|---|---|---:|---:|---:|---:|
| 1 | `compact_moves5_attacks6` | 40.35s | 39.14s | 12.10s | 15.29% |
| 2 | `compact_moves5` | 40.55s | 38.43s | 10.60s | 14.89% |
| 3 | `compact_moves5_summary` | 41.93s | 39.70s | 13.68s | 11.97% |
| 4 | `compact_attacks6` | 42.34s | 42.05s | 12.26s | 11.11% |
| 5 | `compact_base` | 43.76s | 44.00s | 11.02s | 8.13% |
| 6 | `compact_moves5_attacks6_summary` | 45.01s | 40.91s | 16.57s | 5.51% |
| 7 | `full` | 47.64s | 45.66s | 12.87s | 0% |
| 8 | `compact_summary` | 48.51s | 39.65s | 24.29s | -1.83% |

### Key Statistical Takeaways

- `compact_moves5_attacks6` had the best overall mean latency.
- `compact_moves5` was only about **193 ms** slower on mean TAT.
- `compact_moves5` had better stability than the fastest variant and a stronger practical case as the default.
- `compact_summary` had the largest spread by far and the worst tail behavior.

## How To Read “Latency Performer”

A “latency performer” is a packet variant judged by its response speed and consistency.

For practical use, the variants fall into four groups:

### Top Performers

These had the best overall mean latency.

- `compact_moves5_attacks6`
- `compact_moves5`

### Strong Performers

These were clearly faster than `full`, but not the fastest overall.

- `compact_moves5_summary`
- `compact_attacks6`
- `compact_base`

### Mixed Performers

These sometimes performed well, but were too inconsistent to recommend as defaults.

- `compact_moves5_attacks6_summary`

### Poor Default Performers

These are not good default choices despite occasional wins.

- `compact_summary`
- in one important scenario family, `full` also beat most compact alternatives

## Interpretation

### 1. Smaller Packets Usually Help, But Not Always

Most compact variants beat `full` overall, but not in every scenario. The benchmark clearly disproves the idea that shrinking the packet automatically improves latency.

### 2. Move Pruning Was the Most Consistently Useful Optimization

Variants using `moves5` repeatedly landed near the top. That suggests constraining legal move candidates is a stronger optimization than simply compressing text.

### 3. Summarized Statblocks Are High-Risk

`compact_summary` won some simple scenarios, but it also produced the worst overall mean and the highest variance. It is not a reliable production default.

### 4. Scenario Shape Matters

The winning variant changed depending on the board:

- simple duel: aggressive compact forms won
- ranged spread: summary-heavy variants did well
- dense melee congestion: `full` won
- mobile and boss turns: move-pruned compact variants won

## Recommendation

### Best Production Default

- `compact_moves5`

Why:

- nearly tied for fastest overall
- better stability than the absolute fastest variant
- strong performance across multiple scenario types

### Fastest Raw Performer

- `compact_moves5_attacks6`

Why not default to it automatically:

- its mean advantage over `compact_moves5` was tiny
- the practical gain was too small to clearly justify the extra aggression

### Best Baseline / Fallback

- `full`

Why:

- still wins in at least one dense, high-congestion scenario family
- remains useful as a baseline and fallback path

### Not Recommended As Default

- `compact_summary`

Why:

- slower than `full` overall
- worst variance
- poor tail behavior on harder scenarios

## Scenario Gallery

Representative benchmark boards with scenario-specific latency takeaways.

Each screenshot below shows one benchmark scenario from the GPT-5 packet latency test suite. The caption under each image summarizes which packet variant won that scenario and how far ahead it finished compared with the `full` baseline.

### `duel-goblin-vs-acolyte`

![duel-goblin-vs-acolyte](scenario-screenshots/duel-goblin-vs-acolyte.png)

**Winner:** `compact_moves5_attacks6_summary` at **23.31s** average TAT.

**Delta vs `full`:** **17.08s faster** than `full` (40.39s).

**Runner-up:** `compact_summary` at **26.35s** average TAT.

**Finding:** Small duel scenario. Compact variants were dramatically faster here; the best run class cut average TAT by roughly 17 seconds versus `full`.

**Prompt in plain language:** "You are controlling a goblin in a tiny one-on-one fight. Here is where the goblin and the acolyte are standing, how far the goblin can move, and what actions are legal. Pick one legal turn."

**What happened in the archived turn:** "The goblin held position at (4,4) and took the Dodge action because the compact legal windows presented no valid attack this turn."

**Archived model summary:** "Goblin holds position and Dodges, since no legal attack windows are available while adjacent to the Acolyte."

### `ranged-bandit-crossfire`

![ranged-bandit-crossfire](scenario-screenshots/ranged-bandit-crossfire.png)

**Winner:** `compact_summary` at **25.48s** average TAT.

**Delta vs `full`:** **5.34s faster** than `full` (30.82s).

**Runner-up:** `compact_moves5_summary` at **25.84s** average TAT.

**Finding:** Spread-out ranged skirmish. Summarized compact packets performed best here, suggesting lighter token context can help when the board is simple but not crowded.

**Prompt in plain language:** "You are controlling a bandit on a wider battlefield with several combatants spread across lanes. Here are the token positions, legal movement options, and available attack windows. Choose the best legal turn."

**What happened in the archived turn:** "The bandit moved along the diagonal lane to (6,6), setting up pressure on the Acolyte, then took Dodge because no legal attack windows were available from the listed compact options."

**Archived model summary:** "Bandit repositions to (6,6) to threaten the Acolyte next round and takes the Dodge action to stay safe, since no legal attacks are available from the listed moves."

### `crowded-ogre-frontline`

![crowded-ogre-frontline](scenario-screenshots/crowded-ogre-frontline.png)

**Winner:** `full` at **47.58s** average TAT.

**Delta vs `full`:** `full` was the fastest variant here at **47.58s**.

**Runner-up:** `compact_moves5_attacks6` at **49.43s** average TAT.

**Finding:** Dense melee congestion case. This was the clearest counterexample to “smaller packet is always faster”: `full` was the fastest average performer.

**Prompt in plain language:** "You are controlling an ogre in a cramped melee scrum. Multiple creatures are packed together, occupied spaces matter, and illegal movement is easy to make. Choose a legal and competent turn."

**What happened in the archived turn:** "The ogre advanced to (7,4), pushing into the back line, then swung its greatclub at the Acolyte for a legal melee attack."

**Archived model summary:** "The ogre lumbers right, skirting the knight, then crashes its greatclub toward the acolyte, planting itself amid the melee to threaten the backline."

### `air-elemental-flank`

![air-elemental-flank](scenario-screenshots/air-elemental-flank.png)

**Winner:** `compact_moves5` at **44.50s** average TAT.

**Delta vs `full`:** **18.67s faster** than `full` (63.17s).

**Runner-up:** `compact_moves5_attacks6` at **47.10s** average TAT.

**Finding:** High-mobility flanking board. `compact_moves5` was the best average latency performer here, beating `full` by about 18.7 seconds.

**Prompt in plain language:** "You are controlling an air elemental with strong mobility. Here is the board, the nearby enemies, and the legal moves and attacks. Pick the best legal reposition-and-attack turn."

**What happened in the archived turn:** "The air elemental repositioned diagonally to (7,5) to pressure multiple enemies, then took Dodge because no legal attack windows were available from the listed compact moves."

**Archived model summary:** "Air Elemental repositions diagonally to pressure the Knight and Acolyte, but no legal attack windows are available this turn, so it takes the Dodge action."

### `boss-dragon-vs-party`

![boss-dragon-vs-party](scenario-screenshots/boss-dragon-vs-party.png)

**Winner:** `compact_moves5_attacks6` at **37.41s** average TAT.

**Delta vs `full`:** **18.43s faster** than `full` (55.84s).

**Runner-up:** `compact_moves5_summary` at **40.48s** average TAT.

**Finding:** Boss-turn stress case with a large statblock. `compact_moves5_attacks6` won this scenario on latency, showing that tighter legal move and attack windows can help on heavyweight turns.

**Prompt in plain language:** "You are controlling a dragon on a boss turn. Here is a bigger statblock, the clustered party, and the legal movement and attack choices. Pick one strong legal boss action."

**What happened in the archived turn:** "The dragon moved left to (6,4) and used Fire Breath in a west-facing cone to catch the Knight, Acolyte, Bandit, and Ogre Ally in one area attack."

**Archived model summary:** "The Adult Red Dragon lumbers left to (6,4) and unleashes its Fire Breath in a 60-ft cone to the west, engulfing the Knight, Acolyte, Bandit, and Ogre Ally."

### `aboleth-control-web`

![aboleth-control-web](scenario-screenshots/aboleth-control-web.png)

**Winner:** `compact_moves5` at **34.94s** average TAT.

**Delta vs `full`:** **13.08s faster** than `full` (48.02s).

**Runner-up:** `compact_summary` at **39.81s** average TAT.

**Finding:** Controller-style scenario with a long statblock. `compact_moves5` was clearly best here, implying move pruning can matter more than extra attack-window detail in control-heavy turns.

**Prompt in plain language:** "You are controlling an aboleth in a control-oriented encounter. Here are the unit positions, legal moves, and the aboleth's attack/control options. Choose a legal turn that pressures the enemy effectively."

**What happened in the archived turn:** "The aboleth slid east to (10,6) and then used Enslave on the Air Elemental to turn the most dangerous mobile threat into a control target."

**Archived model summary:** "Aboleth repositions to the east, then uses Enslave on the Air Elemental to turn the heavy hitter against its allies."

## Accuracy Note

A legality-focused accuracy harness was added after the latency benchmark so we could stop using latency as a proxy for quality.

Repository files:

- `backend/measure-packet-accuracy.mjs`
- `backend/ai-turn-eval-utils.mjs`

The focused accuracy sweep was interrupted by an OpenAI quota error before full completion, so the accuracy findings are still partial.

What we know so far:

- compact variants did not immediately show worse legal-turn behavior than `full`
- `full` itself produced at least one illegal turn in the partial sweep
- legality should be measured directly rather than inferred from packet size or verbosity

## Final Takeaway

The benchmark supports using `compact_moves5` as the best production default for GPT-5 packet generation.

It is:

- substantially faster than `full`
- effectively tied with the fastest mean-latency variant
- more stable than more aggressive compact strategies
- less risky than summary-heavy approaches

`compact_moves5_attacks6` remains the raw speed leader. `compact_moves5` remains the better default choice for production.
