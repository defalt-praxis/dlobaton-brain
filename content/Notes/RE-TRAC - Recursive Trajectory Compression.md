# RE-TRAC - Recursive Trajectory Compression

> **TL;DR:** Agent architecture that beats ReAct by 15-20% through cross-trajectory learning — each search builds on previous attempts instead of starting fresh.

---

## Core Idea

Traditional AI agents (built on ReAct) explore linearly: they follow one path at a time, can't easily backtrack, and don't learn across attempts. If they hit a dead end, they start over from scratch. This leads to redundant searches and local optima.

**RE-TRAC fixes this** by creating a **structured state representation** after each search trajectory. This state captures:
- Evidence found so far
- Uncertainties that remain
- What failed and why
- What to try next

The next search trajectory is **conditioned on this state** — it knows what's already been tried and can explore more intelligently. Over multiple rounds, the agent builds global awareness and progressively targets better search directions.

### Key Innovation

Instead of treating research as a series of independent searches, RE-TRAC treats it as a **progressive, iterative process**. Each trajectory refines the search strategy based on accumulated knowledge.

**Results:**
- 15-20% improvement over ReAct on BrowseComp benchmark
- Monotonically decreasing tool calls across rounds (less exploration waste)
- Smaller models can be fine-tuned with RE-TRAC awareness to reach SOTA

Think of it like the difference between:
- **ReAct**: Exploring a maze blindfolded, resetting after each wrong turn
- **RE-TRAC**: Building a map as you explore, marking dead ends, planning smarter routes

---

## So What?

**For agent developers:**
This architecture is directly applicable to any deep search task — research, debugging, code exploration, analysis. If your agent needs to explore a large solution space, RE-TRAC's cross-trajectory learning will outperform linear approaches.

**Cost implications:**
Fewer redundant tool calls = lower API costs. The monotonic reduction in exploration across rounds means you're getting smarter, not just trying harder.

**Commercial potential:**
- Could be integrated into agent frameworks (LangChain, CrewAI, custom agents)
- Training smaller models with RE-TRAC awareness achieves SOTA at lower inference cost
- Applicable to code agents, research assistants, data analysis tools

**Architectural lesson:**
State compression + conditioning is more powerful than just context stuffing. Rather than passing raw trajectory history, distill it into structured state (evidence/uncertainties/plans) and use that to guide future exploration.

---

## Links

- [[Systems Thinking]] — Cross-trajectory learning is a feedback loop for agent behavior
- [[Leverage]] — Better architecture multiplies agent capability without proportional compute cost
- [[Expected Value]] — RE-TRAC optimizes exploration by avoiding known dead ends

---

*Source: [arXiv:2602.02486](https://arxiv.org/abs/2602.02486) — Zhu et al., Microsoft Research, 2026*
