# Session 11 (Deck S13) — Knowledge Graphs 101

Hands-on lab and slide deck from **Echo INC. AI Internship Round #2**, covering **Chapter 7 of *Building AI Agents with LLMs, RAG, and Knowledge Graphs* (pp. 213–235)** using **Ollama (`llama3.2`)**, **NetworkX**, **LangChain**, and **Neo4j**.

---

## Contents

- [`session_13_knowledge_graphs_101_ollama.ipynb`](./session_13_knowledge_graphs_101_ollama.ipynb) — Practical notebook covering formal triplet graphs, few-shot Cypher generation, `LLMGraphTransformer`, 5-stage KG lifecycle checks, and natural-language querying with `GraphCypherQAChain`.
- [`Session_13_Knowledge_Graphs_101.pdf`](./Session_13_Knowledge_Graphs_101.pdf) — Companion 16-slide deck covering graph foundations, taxonomies vs. ontologies, LLM KG construction methods, quality checks, and storage engines.

---

## Concepts & Explanations

### 1. Formal Foundations & In-Memory Modeling
- **Definition:** $\mathcal{G} = \{\mathcal{E}, \mathcal{R}, \mathcal{F}\}$ with factual triplets $f = (h, r, t)$.
- **Why Graphs Beat Raw Text & Tables:** Zero null bloat, schema-free triplet merging, native cycles, and deductive ontological reasoning (e.g., inferring symmetric `FRIENDS_WITH` and `MARRIED_TO` edges in `networkx`).
- **Taxonomies vs. Ontologies:** Taxonomies organize entities into class trees for filtering; ontologies add expressive rules (cardinality, transitivity, deductive constraints).

### 2. Two LLM Knowledge Graph Construction Methods
1. **Custom Few-Shot Cypher Prompting (`cypher_chain`):**
   - Instructs `ChatOllama(model="llama3.2", temperature=0, num_ctx=8192)` via `ChatPromptTemplate` + `StrOutputParser` to emit idempotent Neo4j `MERGE` statements directly, stripping any markdown fences before running `graph.query(stmt)`.
2. **Framework Pipeline (`LLMGraphTransformer`):**
   - Runs both **unconstrained** and **ontology-constrained** (`allowed_nodes`, `allowed_relationships`, `node_properties`) extraction on a Marie Curie biography into typed `GraphDocument`s.
   - Persists to Neo4j with `baseEntityLabel=True` and `include_source=True` for document provenance.

### 3. The 5-Stage KG Lifecycle & Natural-Language QA
- **Creation → Assessment → Cleaning → Enrichment → Deployment:**
  - *Assessment:* Cypher queries for node label counts, relationship counts, and isolated degree-0 nodes.
  - *Cleaning:* Detects case-insensitive duplicate `Person` nodes.
  - *Enrichment:* Prompt-based KG completion predicting missing tails `(head, relation, ?)`.
- **Natural-Language Querying (`GraphCypherQAChain`):** Injects `graph.schema` into the LLM prompt, translates questions to Cypher, executes against Neo4j, and inspects `intermediate_steps`.

---

## Setup & Usage

1. Install Python dependencies:
   ```bash
   pip install -qU langchain langchain-core langchain-community langchain-experimental langchain-ollama neo4j networkx matplotlib
   ```
2. Start Ollama and pull a model (`llama3.2`, or `llama3.1` / `qwen2.5:7b` for stronger tool calling).
3. Configure your own Neo4j AuraDB or local Docker Neo4j credentials via environment variables (hardcoded AuraDB credentials were removed):
   ```bash
   docker run --name neo4j-s13 -p 7474:7474 -p 7687:7687 \
     -e NEO4J_AUTH=neo4j/your_password \
     -e NEO4J_PLUGINS='["apoc"]' neo4j:5.24

   export NEO4J_URI="bolt://localhost:7687"
   export NEO4J_USERNAME="neo4j"
   export NEO4J_PASSWORD="your_password"
   ```
