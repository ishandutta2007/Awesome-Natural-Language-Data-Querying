<p align="center">
  <img src="assets/banner.svg" alt="Awesome Natural Language Data Querying" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧠 Awesome Natural Language Data Querying

## 🚀 Top Natural Language Data Querying Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Semantic Layers, Text-to-SQL Engines & Self-Hosted Query Pipelines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Natural Language Data Querying**. These tools let users ask questions of data in plain language—"what was net interest income by region last quarter?"—and receive SQL, results, or charts in return, without writing queries by hand. The category spans warehouse-native assistants (Databricks Genie, Power BI Copilot), search-driven analytics (ThoughtSpot), and open-source text-to-SQL engines that run locally or against your own database.

**Examples** include Palantir Natural Language Query, ThoughtSpot Sage, Databricks Genie, Wren AI, Vanna.AI, PremSQL, Dataherald, AAIZAQL, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence**, led by **Wren AI**—an open context layer with a Modeling Definition Language (MDL) that gives agents business definitions, relationships, and calculated fields rather than raw schemas. **Vanna.AI** uses retrieval-augmented generation (RAG) to train on DDL, documentation, and example SQL, then retrieves relevant context for each question. **PremSQL** provides fully local-first text-to-SQL pipelines with error correction and fine-tuning. **AAIZAQL** adds multi-turn memory and a SQL security layer. The gap versus SaaS is **managed semantic modeling and enterprise governance**—Databricks Genie and ThoughtSpot Sage ship pre-built semantic layers over your warehouse, while open-source tools require you to author the semantic context yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The broader NLP and conversational AI analytics market is estimated at **$45.7B–$69.1B in 2026** (growing at ~20%–25% CAGR), with over half of enterprise analytics queries increasingly shifting toward natural language, search, and voice interfaces. The sector exhibits a **dual structure**: **concentrated** at the cloud data warehouse and foundation-model layer (e.g., Microsoft Fabric, Databricks, Snowflake, Palantir), yet **highly fragmented** at the application, semantic, and open-source tooling layer, where no single text-to-SQL tool dominates due to messy enterprise schemas and metric governance challenges.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Power BI Copilot](https://powerbi.microsoft.com/)** | Microsoft's AI assistant within Power BI—generates reports, DAX queries, and summaries from natural language prompts. Integrated with Microsoft Fabric and Power BI semantic models. | Pro: $14/user/mo (annual); PPU: $24/user/mo; Copilot requires Fabric F2+ ($263/mo PAYG) | Free Desktop & cloud account ($0), but cannot share/collaborate in workspaces; 1 GB model limit | Microsoft: ~$3T+ market cap; ~$245B+ annual revenue |
| **[Palantir Natural Language Query](https://www.palantir.com/)** | Natural language querying over the Foundry Ontology—ask questions against object types and links, with results grounded in the operational data model. | Enterprise contracts (custom, typically $100K+/yr); no self-serve paid tier | Free Developer Tier ($0 forever): personal environment with hard compute/capacity limits | Palantir: ~$440B+ market cap; ~$8.4B LTM revenue |
| **[Tableau Pulse](https://www.tableau.com/)** | AI-powered analytics that surfaces insights and answers questions in natural language within Tableau's platform. | Standard Viewer: $15/user/mo (annual); Explorer: $42/mo; Creator: $75/mo | 14-day free trial (up to 30 days for enterprise evaluations) on Tableau Cloud | Salesforce (parent): ~$250B+ market cap; ~$38B+ annual revenue |
| **[Databricks Genie](https://www.databricks.com/)** | Natural language querying over Databricks SQL warehouses—ask questions in plain language and get SQL, results, and visualizations. Integrated with Unity Catalog for governance and lineage. | Consumption-based: SQL Warehouses start at $0.22/DBU (Jobs from $0.15/DBU) | 14-to-28-day free trial with ~$400 in trial credits (cloud infra billed separately); Community Edition ($0, non-production) | Databricks: $236B valuation; $8B+ ARR |
| **[ThoughtSpot Sage](https://www.thoughtspot.com/)** | Search-driven analytics with natural language querying and AI-assisted insights. Sage generates SQL, charts, and explanations from plain-language questions over your warehouse. | Essentials: $25/user/mo (annual, 5–50 users, 25M rows); Pro (with AI): $50/user/mo | 14-day free trial (Pro tier features, no credit card required) | ThoughtSpot: $4.2B valuation; ~$150M ARR |
| **[Seek AI](https://www.seek.ai/)** | AI-powered data querying and analytics platform—natural language to SQL with governance and collaboration features (acquired by IBM in June 2025). | Enterprise custom contracts (no public self-serve pricing; acquired by IBM Watsonx) | No public self-serve free trial; enterprise PoC/demo on request | ~$11.7M–$30M pre-acquisition valuation ($11.7M raised; now part of IBM) |
| **[Veezoo](https://www.veezoo.com/)** | Natural language analytics over business data—ask questions in plain language and get answers with visualizations. | Starts at $29/user/mo (billed annually); Enterprise custom | No permanent free tier; 14-to-30-day free trial via sales/onboarding | $6M Series A raised (Sept 2025); profitable prior to Series A |
| **[Narrative BI](https://www.narrative.bi/)** | Analytics platform with natural language querying and automated narrative generation from data (acquired by Cube in Sept 2025; standalone product discontinued). | Historical Pro tier started at $30/mo (discontinued after Cube acquisition) | Historical 7-day free trial (no permanent free tier) | ~$1.2M–$1.4M raised; ~$500K–$1.1M historical ARR |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[MindsDB](https://github.com/mindsdb/mindsdb)** [![GitHub stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers)  
  **AI query engine for federated data**—connects hundreds of data sources and lets you query them using natural language or SQL with AI tables and agents. **Best for**: teams wanting to unify databases, SaaS apps, and LLMs behind a single SQL/natural-language interface.

- **[Chat2DB](https://github.com/chat2db/Chat2DB)** [![GitHub stars](https://img.shields.io/github/stars/chat2db/Chat2DB?style=social&color=white)](https://github.com/chat2db/Chat2DB/stargazers)  
  **AI-driven SQL client and data management tool**—supports natural language-to-SQL generation, SQL optimization, and multi-database management (MySQL, PostgreSQL, Oracle, ClickHouse, and more). **Best for**: developers and analysts wanting an intelligent, local or web-based SQL IDE.

- **[Vanna.AI](https://github.com/vanna-ai/vanna)** [![GitHub stars](https://img.shields.io/github/stars/vanna-ai/vanna?style=social&color=white)](https://github.com/vanna-ai/vanna/stargazers)  
  **Python package using retrieval-augmented generation (RAG) to generate accurate SQL**—train on your data, then ask questions and get SQL that can be set up to run automatically. **Training data types**: DDL statements, documentation, and example SQL queries. **Vector store support**: Qdrant, ChromaDB, and others; LLM backends include OpenAI, Ollama, and more. **Best for**: teams wanting a RAG-based text-to-SQL library they can train on their own schema, docs, and queries.

- **[DB-GPT](https://github.com/eosphoros-ai/DB-GPT)** [![GitHub stars](https://img.shields.io/github/stars/eosphoros-ai/DB-GPT?style=social&color=white)](https://github.com/eosphoros-ai/DB-GPT/stargazers)  
  **AI-native data app development framework** with AWEL (Agentic Workflow Expression Language) and multi-model management—supports text-to-SQL, knowledge-base QA, and automated data analysis. **Best for**: teams building end-to-end LLM data applications and multi-agent analytics pipelines.

- **[Wren AI](https://github.com/Canner/WrenAI)** [![GitHub stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  **Open context layer for AI agents**—the most complete open-source approach to semantic text-to-SQL. **Modeling Definition Language (MDL)** stores models, relationships, calculated fields, views, and cubes as readable YAML, compiled into a `target/mdl.json` manifest. **Measured accuracy**: in a local bank-question benchmark, raw DDL-only SQL scored **0/8 correct**; raw schema plus column values scored **1/8**; Wren AI with MDL scored **6/8**. **Best for**: teams wanting an open-source semantic layer that grounds text-to-SQL in business definitions.

- **[SQL Chat](https://github.com/sqlchat/sqlchat)** [![GitHub stars](https://img.shields.io/github/stars/sqlchat/sqlchat?style=social&color=white)](https://github.com/sqlchat/sqlchat/stargazers)  
  **Chat-based SQL client**—natural language interface for querying, modifying, and exploring databases (MySQL, PostgreSQL, MSSQL, TiDB) via conversational UI. **Best for**: quick conversational database exploration in a lightweight web interface.

- **[SQLCoder (Defog)](https://github.com/defog-ai/sqlcoder)** [![GitHub stars](https://img.shields.io/github/stars/defog-ai/sqlcoder?style=social&color=white)](https://github.com/defog-ai/sqlcoder/stargazers)  
  **Open-source LLM family for text-to-SQL**—7B, 8B, and 34B variants fine-tuned specifically for generating accurate SQL from natural language schemas. **Best for**: teams wanting a dedicated text-to-SQL model to run locally or fine-tune on their schema.

- **[Dataherald](https://github.com/Dataherald/dataherald)** [![GitHub stars](https://img.shields.io/github/stars/Dataherald/dataherald?style=social&color=white)](https://github.com/Dataherald/dataherald/stargazers)  
  **Natural language-to-SQL engine**—sign up for the hosted API or self-host. **LangChain integration**: `DataheraldAPIWrapper` and `DataheraldTextToSQL` tool for agent workflows. **Best for**: teams wanting a dedicated text-to-SQL API with LangChain tooling.

- **[PremSQL](https://github.com/premAI-io/premsql)** [![GitHub stars](https://img.shields.io/github/stars/premAI-io/premsql?style=social&color=white)](https://github.com/premAI-io/premsql/stargazers)  
  **Fully local-first text-to-SQL pipelines** designed for secure, autonomous AI-powered data analysis with execution-guided decoding, multiple connectors (PremAI, Ollama, HuggingFace, Apple MLX, OpenAI), and fine-tuning support (LoRA, QLoRA). **Best for**: teams wanting a fully local, secure text-to-SQL pipeline with error correction.

### 📦 Additional Python / PyPI Open-Source Options

- **[AAIZAQL](https://pypi.org/project/AAIZAQL/)**  
  **Open-source Python library for natural language to SQL**—adds **multi-turn context memory**, **self-correction**, and a **sqlglot-based SQL security layer** (rejects destructive statements like `DROP TABLE`). **Best for**: teams wanting multi-turn conversational querying with self-correction and safety checks.

- **[Intelligent Text-to-SQL](https://pypi.org/project/intelligent-text2sql/)**  
  **Offline-first, schema-aware engine** prioritizing correctness, security, and privacy—zero cost, runs entirely offline or with local LLMs (Ollama), and enforces strict read-only execution. **Best for**: teams wanting a zero-cost, offline text-to-SQL engine with strict read-only enforcement.

**Frameworks for building custom systems**: For a **semantic layer that grounds text-to-SQL in business definitions**, **Wren AI** provides MDL models, relationships, calculated fields, and a memory layer. For **RAG-based text-to-SQL**, **Vanna.AI** retrieves relevant training pieces per question. For **fully local, secure pipelines with error correction**, **PremSQL** provides execution-guided decoding. **No open-source project matches Databricks Genie's integration with Unity Catalog** or **ThoughtSpot Sage's search-driven analytics at enterprise scale**—those are platform-native capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Natural-Language-Data-Querying&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Natural-Language-Data-Querying&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Natural-Language-Data-Querying&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Natural-Language-Data-Querying&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Natural Language Data Querying**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data & AI engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Semantic layer vs. RAG vs. execution-guided decoding are distinct approaches**: Wren AI builds an explicit **semantic layer** (MDL) that defines business meaning—raw DDL scored **0/8** on a bank-question benchmark while Wren AI scored **6/8**. Vanna.AI uses **RAG** to retrieve relevant training pieces (DDL, docs, SQL) per question. PremSQL uses **execution-guided decoding**—run the SQL, use errors for correction. These are complementary approaches, not interchangeable.
- **Even semantic layers can miss time windows and filters**: Wren AI's two misses on the bank benchmark were a 4B model starting "year to date" in 2025 instead of the current year, and averaging every loan instead of only mortgages. Evaluate model capability alongside semantic context.
- **Open-source text-to-SQL requires you to author the semantic context**: Wren AI, Vanna.AI, and PremSQL are engines—they do not ship pre-built semantic models for your warehouse. Budget for the modeling work.
- **SQLCoder models are fine-tunable but not a complete platform**: SQLCoder provides the model; you still need to build training data, evaluation, and deployment around it.

---

**Made for data analysts, analytics engineers, and developers evaluating natural language data querying and semantic text-to-SQL infrastructure.**  
Let's make natural language querying choices more open, semantic-aware, and honestly scoped.
