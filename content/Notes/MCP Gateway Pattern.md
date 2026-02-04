# MCP Gateway Pattern

> **TL;DR:** Intelligent proxies that manage many MCP servers behind a single interface, solving the "too many tools" token overhead problem.

---

## Core Idea

As AI systems integrate more MCP (Model Context Protocol) servers — each exposing different tools and data sources — a new problem emerges: **context bloat**. Listing all available tools in every prompt burns tokens and confuses the model.

The **MCP Gateway Pattern** solves this by sitting between the AI and the MCP servers:

**Progressive disclosure approach (mcp-gateway):**
- Exposes only ~9 stable meta-tools to the AI
- Auto-provisions underlying MCP servers on-demand
- Reduces initial token count by 90%+

**Intelligent discovery approach (ncp):**
- AI doesn't see tool list at all
- Gateway learns which tools the AI needs based on task description
- 98.2% accuracy in tool selection

**Production infrastructure approach (mcpx, mcgravity):**
- Load balancing across multiple MCP server instances
- Usage tracking, access controls, rate limiting
- Like Nginx, but for MCP

## So What?

**Why it matters:**
- Solves scalability problem for complex AI agents (PRAX has this problem!)
- Reduces token costs (fewer tools in context = cheaper inference)
- Better UX (AI isn't overwhelmed by 100+ tool options)
- Enables enterprise MCP deployment (access controls, observability)

**Commercial opportunity:** As MCP adoption grows, gateways become infrastructure. First-mover advantage to whoever builds the best open-source solution + managed service.

**Relevance to PRAX:** Currently managing multiple MCP servers manually. A gateway could:
- Reduce token overhead in heartbeat loops
- Make adding new servers easier (no prompt bloat)
- Enable smarter tool routing (right tool for the job, automatically)

## Links

- [[PageIndex - Vectorless RAG]] — Similar pattern: intelligent navigation > brute-force search
- [[LLM Shepherding - Pay for Hints]] — Another token optimization strategy
- [[Systems Thinking]] — Abstraction layers reduce complexity

---

*Source: awesome-mcp-servers aggregators section — mcpx, ncp, mcp-gateway, mcgravity*
