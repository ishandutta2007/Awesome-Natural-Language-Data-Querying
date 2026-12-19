# Awesome-Natural-Language-Data-Querying

# Top Natural Language Data Querying Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Semantic Layers, Text-to-SQL Engines & Self-Hosted Query Pipelines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Natural Language Data Querying**. These tools let users ask questions of data in plain language—"what was net interest income by region last quarter?"—and receive SQL, results, or charts in return, without writing queries by hand. The category spans warehouse-native assistants (Databricks Genie, Power BI Copilot), search-driven analytics (ThoughtSpot), and open-source text-to-SQL engines that run locally or against your own database.

**Examples** include Palantir Natural Language Query, ThoughtSpot Sage, Databricks Genie, Wren AI, Vanna.AI, PremSQL, Dataherald, AAIZAQL, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence**, led by **Wren AI**—an open context layer with a Modeling Definition Language (MDL) that gives agents business definitions, relationships, and calculated fields rather than raw schemas. **Vanna.AI** uses retrieval-augmented generation (RAG) to train on DDL, documentation, and example SQL, then retrieves relevant context for each question. **PremSQL** provides fully local-first text-to-SQL pipelines with error correction and fine-tuning. **AAIZAQL** adds multi-turn memory and a SQL security layer. The gap versus SaaS is **managed semantic modeling and enterprise governance**—Databricks Genie and ThoughtSpot Sage ship pre-built semantic layers over your warehouse, while open-source tools require you to author the semantic context yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Genie](https://www.databricks.com/)**  
  Natural language querying over Databricks SQL warehouses—ask questions in plain language and get SQL, results, and visualizations. Integrated with Unity Catalog for governance and lineage.

- **[ThoughtSpot Sage](https://www.thoughtspot.com/)**  
  Search-driven analytics with natural language querying and AI-assisted insights. Sage generates SQL, charts, and explanations from plain-language questions over your warehouse.

- **[Power BI Copilot](https://powerbi.microsoft.com/)**  
  Microsoft's AI assistant within Power BI—generates reports, DAX queries, and summaries from natural language prompts. Integrated with Microsoft Fabric and Power BI semantic models.

- **[Tableau Pulse](https://www.tableau.com/)**  
  AI-powered analytics that surfaces insights and answers questions in natural language within Tableau's platform.

- **[Palantir Natural Language Query](https://www.palantir.com/)**  
  Natural language querying over the Foundry Ontology—ask questions against object types and links, with results grounded in the operational data model.

- **[Narrative BI](https://www.narrative.bi/)**  
  Analytics platform with natural language querying and automated narrative generation from data.

- **[Veezoo](https://www.veezoo.com/)**  
  Natural language analytics over business data—ask questions in plain language and get answers with visualizations.

- **[Seek AI](https://www.seek.ai/)**  
  AI-powered data querying and analytics platform—natural language to SQL with governance and collaboration features.

## Open-Source GitHub Projects

- **[Wren AI](https://github.com/Canner/WrenAI)**  
  **Open context layer for AI agents**—the most complete open-source approach to semantic text-to-SQL. **Modeling Definition Language (MDL)** stores models, relationships, calculated fields, views, and cubes as readable YAML, compiled into a `target/mdl.json` manifest. **Context layer** includes instructions, skills, and a memory layer that learns from successful queries—schema linking, ambiguity detection, and query recall. **Measured accuracy**: in a local bank-question benchmark, raw DDL-only SQL scored **0/8 correct**; raw schema plus column values scored **1/8**; Wren AI with MDL, relationships, calculated fields, and business rules scored **6/8**. The two misses were a 4B model misreading a time window and dropping a filter—not semantic-layer failures. **Runs locally**: small open model on llama.cpp, DuckDB, WrenAI engine from pip—no cloud account or paid API key required. **Best for**: teams wanting an open-source semantic layer that grounds text-to-SQL in business definitions, not raw schemas—with measurable accuracy gains over DDL-only prompting.

- **[Vanna.AI](https://github.com/vanna-ai/vanna)**  
  **Python package using retrieval-augmented generation (RAG) to generate accurate SQL**—train on your data, then ask questions and get SQL that can be set up to run automatically. **Training data types**: DDL statements (table names, columns, types, relationships), documentation (business terminology and definitions), and example SQL queries. **How it works**: when you ask a question, Vanna retrieves the **10 most relevant pieces of training data** and uses them as part of the LLM prompt to generate SQL. **Vector store support**: Qdrant, ChromaDB, and others; LLM backends include OpenAI, Ollama, and more. **Best for**: teams wanting a RAG-based text-to-SQL library they can train on their own schema, docs, and queries—with vector store and LLM flexibility.

- **[PremSQL](https://github.com/premAI-io/premsql)**  
  **Fully local-first text-to-SQL pipelines** designed for secure, autonomous AI-powered data analysis. **Local-first**: avoid third-party closed-source providers and keep data secure. **Multiple connectors**: PremAI, Ollama, HuggingFace, Apple MLX, OpenAI. **Execution-guided decoding**: executes generated SQL against the DB; if it fails, uses the error message for correction and retries until valid or retries run out. **Components**: datasets, generators (modular inference APIs), executors (SQLite native, LangChain SQLDatabase), evaluators, and fine-tuning support (LoRA, QLoRA, full fine-tuning). **Agents**: baseline agent for text-to-SQL, analysis reports, and simple charts on databases. **Playground**: ChatGPT-like UI for AI-powered data analysis. **Best for**: teams wanting a fully local, secure text-to-SQL pipeline with error correction and fine-tuning—no cloud dependency required.

- **[Dataherald](https://github.com/Dataherald/dataherald)**  
  **Natural language-to-SQL engine**—sign up for the hosted API or self-host. **LangChain integration**: `DataheraldAPIWrapper` and `DataheraldTextToSQL` tool for agent workflows. **How it works**: pass a natural language prompt and a `db_connection_id`; Dataherald returns SQL. **Example**: "How many employees are in the company?" → `SELECT COUNT(*) FROM employees`. **Best for**: teams wanting a dedicated text-to-SQL API with LangChain tooling—either hosted or self-managed.

- **[AAIZAQL](https://pypi.org/project/AAIZAQL/)**  
  **Open-source Python library for natural language to SQL**—positioned as fixing Vanna AI's limitations with **multi-turn context memory**, **self-correction**, and a **plugin architecture**. **Context memory**: ask "Show me the top 10 customers by revenue" → "Now filter those to only US customers" → "Which of those signed up in 2024?"—each follow-up remembers prior context. **Train with business knowledge**: free-text documentation retrieved via RAG, **enum mappings always injected** (never missed by RAG), and sample Q→SQL pairs for few-shot learning. **Self-correction loop**: when generated SQL fails, sends the error back to the LLM and retries up to 3 times. **SQL security layer**: structural parsing with sqlglot catches disguised dangerous statements—`DROP TABLE x` is rejected. **LLM providers**: Groq (free, fast), Claude, OpenAI, Ollama. **Databases**: PostgreSQL, MySQL, SQLite, Snowflake. **Best for**: teams wanting multi-turn conversational querying with self-correction and a security layer—beyond single-shot text-to-SQL.

- **[Intelligent Text-to-SQL](https://pypi.org/project/intelligent-text2sql/)**  
  **Offline-first, schema-aware engine** prioritizing correctness, security, and privacy—zero cost, runs entirely offline or with local LLMs. **Safety first**: strictly prohibits INSERT, UPDATE, DELETE, and other destructive commands; no accidental `DROP TABLE`. **Pipeline**: ambiguity check → schema extraction → table selection via embeddings → SQL generation (rule-based or LLM) → validation (table/column check) → safety check → execution. **Smart detection**: identifies ambiguous queries and potential hallucinations. **LLM backends**: deterministic rule-based mode (no LLM) or Ollama for enhanced natural language understanding. **Best for**: teams wanting a zero-cost, offline text-to-SQL engine with strict read-only enforcement and ambiguity detection.

### Additional Strong Open-Source Options

- **SQLens** — Web-based LLM-powered bot converting natural language to SQL using **SQLCoder-7B** via llama-cpp-python—local inference, no API keys. **Features**: SQLGlot syntax correction, real-time execution on MySQL/SQLAlchemy, few-shot prompting with JSON examples. **Best for**: teams wanting local SQLCoder inference with syntax correction and live query execution.
- **SQLCoder (Defog)** — Open-source LLM family for text-to-SQL—7B, 8B, and 34B variants. **Best for**: teams wanting a dedicated text-to-SQL model to run locally or fine-tune on their schema.

**Frameworks for building custom systems**: For a **semantic layer that grounds text-to-SQL in business definitions**, **Wren AI** provides MDL models, relationships, calculated fields, and a memory layer—with measured accuracy gains over raw DDL prompting. For **RAG-based text-to-SQL trained on your schema, docs, and queries**, **Vanna.AI** retrieves the 10 most relevant training pieces per question. For **fully local, secure pipelines with error correction and fine-tuning**, **PremSQL** provides execution-guided decoding and multiple LLM connectors. For **multi-turn conversational querying with self-correction and a SQL security layer**, **AAIZAQL** adds context memory and sqlglot-based safety checks. For **offline, read-only text-to-SQL with ambiguity detection**, **Intelligent Text-to-SQL** enforces strict safety and runs with zero cloud dependency. **No open-source project matches Databricks Genie's integration with Unity Catalog** or **ThoughtSpot Sage's search-driven analytics at enterprise scale**—those are platform-native capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Semantic layer vs. RAG vs. execution-guided decoding are distinct approaches**: Wren AI builds an explicit **semantic layer** (MDL) that defines business meaning—raw DDL scored **0/8** on a bank-question benchmark while Wren AI scored **6/8**. Vanna.AI uses **RAG** to retrieve relevant training pieces (DDL, docs, SQL) per question. PremSQL uses **execution-guided decoding**—run the SQL, use errors for correction. These are complementary approaches, not interchangeable.
- **Even semantic layers can miss time windows and filters**: Wren AI's two misses on the bank benchmark were a 4B model starting "year to date" in 2025 instead of the current year, and averaging every loan instead of only mortgages. The semantic layer fixes definitions; a small model can still misread a time window or drop a filter. Evaluate model capability alongside semantic context.
- **Open-source text-to-SQL requires you to author the semantic context**: Wren AI, Vanna.AI, and PremSQL are engines—they do not ship pre-built semantic models for your warehouse. Databricks Genie and ThoughtSpot Sage come with platform-native semantic layers over your existing data. Budget for the modeling work.
- **SQLCoder models are fine-tunable but not a complete platform**: SQLCoder provides the model; SQLens wraps it with syntax correction and execution. You still need to build training data, evaluation, and deployment around it.

---

**Made for data analysts, analytics engineers, and developers evaluating natural language data querying and semantic text-to-SQL infrastructure.**  
Let's make natural language querying choices more open, semantic-aware, and honestly scoped.
