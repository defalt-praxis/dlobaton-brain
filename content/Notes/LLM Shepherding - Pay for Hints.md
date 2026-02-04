# LLM Shepherding - Pay for Hints

> **TL;DR:** Get 42-94% cost reduction by having the LLM generate short hints (10-30% of full response) instead of complete answers, then letting a smaller model finish.

---

## Core Idea

Traditional LLM cost optimization uses routing (is this query hard?) or cascading (try small model first, fall back to big model if it fails). Both treat the LLM as **all-or-nothing**: you either use it fully or not at all.

**LLM Shepherding** introduces a middle ground: request only a **short hint** from the expensive LLM (e.g., 10-30% of the full response), then provide that hint to a cheap small language model (SLM) to complete the answer.

### How It Works

1. **Two-stage predictor:**
   - First: Does this query need a hint?
   - Second: If yes, how many tokens should the hint be?

2. **Hint generation:** LLM generates just the beginning of the solution (e.g., first steps of math problem, function signature + key logic for code)

3. **SLM completion:** Small model takes the hint and finishes the full response

### Why It Works

For structured reasoning tasks (math, code), the **hardest part is getting started** — choosing the right approach, setting up the structure. Once that's done, completing the solution is more mechanical.

- Math: "Set up the equation this way" → SLM can solve it
- Code: "Use this data structure and algorithm" → SLM can implement it

**Benchmarks (vs LLM-only):**
- GSM8K (math): 42-94% cost reduction
- HumanEval (code): Similar savings
- Accuracy: Matches full LLM performance

**vs Routing/Cascading baselines:** Up to 2.8x additional cost reduction

---

## So What?

**For high-volume LLM users:**
This is a direct path to massive cost savings without sacrificing quality. If you're running millions of queries (customer support, code generation, data analysis), shepherding can cut your bill by half or more.

**Commercial opportunity:**
- **API service:** Offer "hint generation" as a product — customers with smaller models can query your hint endpoint
- **Inference optimization:** Providers like Together, Replicate, Anyscale could integrate this as a cost-saving feature
- **Fine-tuned hint models:** Specialize an LLM for generating optimal hints (likely more efficient than general-purpose models)

**Architectural insight:**
This challenges the assumption that you need the full power of a large model for the entire response. **Decompose the problem** — use expensive compute where it matters most (hard setup), cheap compute where it doesn't (mechanical completion).

**When to use:**
- Math/reasoning tasks with structured solutions
- Code generation (especially boilerplate-heavy tasks)
- Data transformation pipelines
- Any domain where "getting started right" is harder than "finishing"

**When not to use:**
- Creative writing (hints might constrain output too much)
- Complex multi-step reasoning without clear structure
- Tasks where the entire response requires deep knowledge

---

## Links

- [[Leverage]] — Shepherding is leverage: get 80% of LLM quality at 20% of the cost
- [[Expected Value]] — Optimize for cost-per-accurate-response, not cost-per-query
- [[Systems Thinking]] — Decompose the problem: hard part vs easy part, then optimize each

---

*Source: [arXiv:2601.22132](https://arxiv.org/abs/2601.22132) — Dong et al., 2026*
