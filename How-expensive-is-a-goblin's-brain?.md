# DevLog: How Much Does It Cost to Move a Goblin?

One of the goals of this project is to explore how AI agents can participate in tabletop combat encounters in real time. After implementing the full AI turn pipeline—board state export, backend orchestration, model decision-making, and automatic application of moves—the next question naturally emerged:

**How much does it actually cost to let an AI move a goblin?**

To answer this, a controlled benchmark was run using a simple combat scenario. A single goblin acting against a player character was evaluated across three OpenAI models. The prompt, board state, and statblock were identical for every run. The transmitted payload was approximately **1356 bytes**, corresponding to roughly **556–558 input tokens**.

## Benchmark Results

Results for the goblin decision benchmark were as follows:

* **gpt-4.1-mini**

  * Input tokens: 558
  * Output tokens: 48
  * Total tokens: 606
  * Latency: ~1.6 seconds
  * Estimated cost:

    * Input cost ≈ $0.000391
    * Output cost ≈ $0.000134
    * **Total cost ≈ $0.000525 per goblin turn**

* **gpt-4.1**

  * Input tokens: 558
  * Output tokens: 58
  * Total tokens: 616
  * Latency: ~2.5 seconds
  * Estimated cost:

    * Input cost ≈ $0.001953
    * Output cost ≈ $0.000812
    * **Total cost ≈ $0.002765 per goblin turn**

* **gpt-5**

  * Input tokens: 556
  * Output tokens: 2330
  * Total tokens: 2886
  * Latency: ~36 seconds
  * Estimated cost:

    * Input cost ≈ $0.001390
    * Output cost ≈ $0.046600
    * **Total cost ≈ $0.047990 per goblin turn**

## What Happened?

Two models behaved exactly as expected. Both **gpt-4.1-mini** and **gpt-4.1** produced compact JSON responses describing the goblin’s move, with output lengths under 60 tokens. The latency was low enough that the AI decision felt nearly instantaneous during testing.

The third model, **gpt-5**, behaved very differently. Despite the strict instruction to return only JSON, the model generated **over 2300 output tokens**, dramatically increasing both the response time and the cost of the turn.

The majority of the 36-second latency was spent generating this long response.

## What This Means for AI-Driven Combat

These results highlight an important architectural insight: the VTT system itself introduces almost no overhead. Board state serialization, network transmissio
