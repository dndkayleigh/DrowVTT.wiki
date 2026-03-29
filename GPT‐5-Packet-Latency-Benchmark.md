## Overview

This benchmark measures how different AI turn-packet formats affect GPT-5 response latency in the VTT combat system.

The goal was to identify which packet format offers the best speed without overfitting to a single board state. We tested both a full verbose packet and several compact packet variants that reduce board context, limit legal move candidates, limit legal attack windows, or summarize the active token's statblock.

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

## How To Read “Latency Performer”

A “latency performer” is simply a packet variant evaluated by response speed.

For practical interpretation, the variants fall into four groups:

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
- in at least one scenario family, `full` also outperformed most compact alternatives

## Overall Latency Results

Average TAT across all runs:

| Variant | Mean TAT |
|---|---:|
| `compact_moves5_attacks6` | 40.35s |
| `compact_moves5` | 40.55s |
| `compact_moves5_summary` | 41.93s |
| `compact_attacks6` | 42.34s |
| `compact_base` | 43.76s |
| `compact_moves5_attacks6_summary` | 45.01s |
| `full` | 47.64s |
| `compact_summary` | 48.51s |

### Relative To `full`
- `compact_moves5_attacks6` was about `15.3%` faster
- `compact_moves5` was about `14.9%` faster
- the difference between those two was only about `193 ms` on mean latency

## Variant Behavior Summary

### `compact_moves5_attacks6`
- Fastest overall on mean latency
- Best pure speed performer

### `compact_moves5`
- Nearly tied for fastest overall
- More stable than the absolute fastest variant
- Best default candidate

### `compact_moves5_summary`
- Generally strong
- Faster than `full`
- Less dependable than `compact_moves5`

### `compact_attacks6`
- Solid improvement over `full`
- Not as strong as limiting moves

### `compact_base`
- Better than `full` overall
- Outclassed by stronger compact variants

### `compact_moves5_attacks6_summary`
- Sometimes good
- Too uneven for default use

### `compact_summary`
- Most volatile variant
- Won some easy cases
- Regressed badly in harder scenarios
- Not recommended as a default

### `full`
- Best treated as a baseline and fallback
- Not the fastest
- Still won at least one important scenario family

## Scenario Winners

Best average latency by scenario:

| Scenario | Fastest Variant |
|---|---|
| `duel-goblin-vs-acolyte` | `compact_moves5_attacks6_summary` |
| `ranged-bandit-crossfire` | `compact_summary` |
| `crowded-ogre-frontline` | `full` |
| `air-elemental-flank` | `compact_moves5` |
| `boss-dragon-vs-party` | `compact_moves5_attacks6` |
| `aboleth-control-web` | `compact_moves5` |

## Key Findings

### 1. Smaller Packets Often Help, But Not Always
Reducing packet size improved latency overall, but not in every scenario.

### 2. Limiting Move Candidates Appears Especially Effective
Variants using `moves5` consistently performed near the top.

### 3. Statblock Summarization Is Risky
`compact_summary` reduced input size substantially, but showed unstable latency and strong regressions in harder scenarios.

### 4. There Is No Universal Winner
Different scenario types favor different packet shapes.

## Recommendation

### Best Default
- `compact_moves5`

Why:
- nearly the fastest overall
- more stable than `compact_moves5_attacks6`
- strong across multiple scenario types

### Fastest Raw Performer
- `compact_moves5_attacks6`

Why not the default:
- only marginally faster than `compact_moves5`
- less compelling as a stable production default

### Best Baseline / Fallback
- `full`

Why:
- still wins some dense, complex scenarios
- useful as a comparison baseline and fallback path

### Not Recommended As Default
- `compact_summary`

Why:
- highest volatility
- slower than `full` overall
- poor tail behavior on harder scenarios

## Accuracy Note

A later legality-focused accuracy harness was added, but the full focused accuracy sweep was interrupted by an OpenAI quota error before completion.

What we know so far:
- compact variants did not immediately show worse legal-turn behavior than `full`
- `full` itself produced at least one illegal turn during the partial accuracy sweep
- legality should be evaluated directly rather than assuming `full` is the gold standard

## Artifacts

### Summary Data
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.summary.json`

### Overall CSV
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.overall.csv`

### Raw Runs CSV
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.runs.csv`

### Raw Log
- `backend/benchmark-results/packet-latency-2026-03-28-runs3.raw.log`

## Final Takeaway

The benchmark supports using `compact_moves5` as the best production default for GPT-5 packet generation.

It is:
- substantially faster than `full`
- effectively tied with the fastest variant
- more stable than more aggressive compact strategies
- less risky than summary-heavy approaches

`compact_moves5_attacks6` remains the speed leader, but `compact_moves5` is the better default choice for production.