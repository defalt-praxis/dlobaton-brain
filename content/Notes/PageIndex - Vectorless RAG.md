# PageIndex - Vectorless RAG

> **TL;DR:** Achieves 98.7% accuracy on financial documents without embeddings or chunking — uses document structure + LLM reasoning instead of vector search.

---

## Core Idea

Traditional Retrieval-Augmented Generation (RAG) works like this:
1. Chunk documents into small pieces
2. Embed chunks as vectors
3. Search by semantic similarity
4. Feed relevant chunks to LLM

**Problems with this approach:**
- Chunking destroys document structure (headers, hierarchy, relationships)
- Semantic similarity doesn't always capture relevance
- You need vector database infrastructure
- Quality depends heavily on chunk size and overlap

**PageIndex takes a different approach:**

Instead of vectors, it builds a **tree index** that preserves document structure (think: smart table of contents). When you query, it:
1. Uses LLM reasoning to navigate the tree (which section is relevant?)
2. Drills down recursively until it finds the right content
3. Returns structured results with full context

Think of it as the difference between:
- **Vector RAG**: Throwing darts at a wall of similar-sounding text snippets
- **PageIndex**: Reading the table of contents, picking the relevant chapter, then finding the specific paragraph

### Why It Works Better

For complex professional documents (financial reports, legal contracts, technical specs), **structure matters**. The location of information carries meaning:
- Balance sheet → Assets section → Current assets → Cash
- Contract → Termination clause → Notice period

PageIndex preserves this structure and uses **reasoning** to navigate it, not just similarity matching.

**Results:**
- 98.7% accuracy on FinanceBench (financial documents)
- Outperforms traditional vector RAG
- No vector database needed (simpler infrastructure)

---

## So What?

**For document-heavy applications:**
If you're building RAG systems for finance, legal, medical, or technical docs, PageIndex's approach might be superior to embeddings. Structure + reasoning beats semantic similarity.

**When to use:**
- Documents with meaningful hierarchy (reports, specs, contracts)
- Queries that require precise location ("what's in section 3.2.1?")
- Financial/legal domains where accuracy is critical
- Cases where semantic similarity gives false positives

**When vector RAG is still better:**
- Unstructured text (blog posts, social media, chat logs)
- Conceptual queries ("what does the company say about sustainability?")
- Large corpora where hierarchy is flat or nonexistent

**Commercial implications:**
- Document analysis tools for specialized domains (finance, legal)
- Compliance systems that need to cite exact sections
- Research assistants for technical literature
- Could replace or augment existing RAG infrastructure

**Integration:**
PageIndex offers an MCP (Model Context Protocol) server, making it easy to integrate with Claude/other LLM tools.

**Technical lesson:**
Don't assume embeddings are always the answer. For structured documents, **preserving hierarchy + reasoning** can outperform semantic search. Consider your document type when choosing RAG architecture.

---

## Links

- [[Systems Thinking]] — Document structure is a system; preserving it captures relationships that embeddings destroy
- [[Leverage]] — Simpler infrastructure (no vector DB) with better results = high-leverage architectural choice

---

*Source: Tool research log — GitHub trending, PageIndex repo: VectifyAI/PageIndex, 12k+ stars, 2026*
