# AgentRx - AI Agent Debugging

> **TL;DR:** Automated framework to pinpoint exactly where and why AI agents fail, turning opaque trajectories into actionable bug reports.

---

## Core Idea

AgentRx is a diagnostic framework that analyzes failed AI agent runs to identify the **critical failure step** — the exact moment where the agent made a mistake that doomed the entire task. Instead of manually reviewing entire trajectories, AgentRx:

1. Takes a failed agent run (sequence of actions + observations)
2. Synthesizes constraints (what should/shouldn't have happened)
3. Evaluates each step against constraints
4. Pinpoints the earliest step where things went wrong

Built by researchers at Berkeley/Stanford, benchmarked on 115 annotated failed agent runs.

## So What?

**For agent developers:** Debugging agents is currently a nightmare — you have to manually review 10-30 step trajectories to figure out what broke. AgentRx automates this, making it possible to:
- Identify failure patterns across many runs
- Prioritize which bugs to fix (how often does this failure mode happen?)
- Build better evals (constraints → test cases)

**Commercial opportunity:** Agent observability platforms (like Langfuse, LangSmith) could integrate this for automated root-cause analysis. As agents go to production, debugging tools become critical infrastructure.

**Related to [[RE-TRAC - Recursive Trajectory Compression]]** — Both tackle the problem of learning from agent failures, but AgentRx focuses on diagnosis while RE-TRAC focuses on iterative improvement.

## Links

- [[RE-TRAC - Recursive Trajectory Compression]] — Complementary approach to learning from agent runs
- [[MemSkill - Learnable Agent Memory]] — Another dimension of agent self-improvement
- [[Systems Thinking]] — Feedback loops: better debugging → better agents → more deployment → more debugging needs

---

*Source: [arXiv:2602.02475](https://arxiv.org/abs/2602.02475) — Barke et al., 2026*
