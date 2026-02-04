# LLMs as Venture Forecasters

> **TL;DR:** LLMs dramatically outperform humans at predicting startup success — rank correlation 0.74 vs 0.04-0.45 for experienced investors and managers.

---

## Core Idea

Researchers ran a **fully prospective venture tournament** where they asked LLMs, experienced business managers, and MBA-level investors to evaluate real startups and predict which would succeed. Then they waited to see actual outcomes.

**The results were shocking:**

| Evaluator | Rank Correlation with Actual Outcomes |
|-----------|--------------------------------------|
| Gemini 2.5 Pro | **0.74** |
| Experienced managers | 0.04-0.18 |
| MBA investors | 0.24-0.45 |
| Random guessing | ~0 |

**Key findings:**
1. Human evaluators (even experienced ones) barely beat random chance
2. The best LLM was **dramatically better** than the best humans
3. Human-AI hybrid teams did NOT outperform the standalone LLM
4. This was a prospective study — no cherry-picking, no hindsight bias

### Why LLMs Win

The paper suggests LLMs excel at pattern recognition across thousands of venture cases they've seen in training. They're less susceptible to:
- Recency bias (weighting recent failures too heavily)
- Narrative fallacy (getting swept up in a good story)
- Social signaling (being impressed by pedigree/credentials)
- Anchoring (fixating on one metric)

They evaluate based on **aggregate patterns** rather than gut feel or memorable anecdotes.

---

## So What?

**For venture capital:**
This is a paradigm shift. If LLMs can predict startup success better than experienced investors, then:
- Due diligence tools powered by LLMs have massive value
- Automated deal screening/scoring becomes viable
- Smaller funds can compete with large ones (democratization of expertise)

**Product opportunity:**
Build a "startup scoring API" that:
- Takes pitch deck, financials, founder profiles
- Returns probability of success + key risk factors
- Uses RAG over historical venture outcomes for calibration

**Why this works now:**
- LLMs have seen enough venture data in training
- They don't need explicit feature engineering — they extract patterns from unstructured data
- Retrieval-augmented generation lets you incorporate proprietary deal flow data

**Limitations to consider:**
- LLMs are trained on public data — they might miss private information that experienced VCs have
- Market conditions change — patterns from 2010-2020 might not apply to 2026
- Alpha decays as more people use the same tools
- Defensibility requires proprietary data/retrieval corpus

**Broader implication:**
This is evidence that LLMs can outperform humans at **strategic foresight** in domains with large training datasets. Beyond venture, this applies to:
- M&A target identification
- Talent assessment (predicting career success)
- Research prioritization (which projects will pan out)
- Product feature bets (which will drive retention)

---

## Links

- [[Expected Value]] — LLMs are better at calculating probabilistic outcomes across many scenarios
- [[Systems Thinking]] — LLMs see patterns across the entire system (venture ecosystem) rather than individual cases
- [[Leverage]] — One tool (LLM-powered due diligence) can replace dozens of analyst-hours per deal

---

*Source: ArXiv paper via market-knowledge.md — Csaszar, Peterson, Wilde, 2026*
