# A Survey on AI Agents for Data Management: Taxonomy, Progress, and Opportunities

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![](https://img.shields.io/github/last-commit/ArnobRahee/A-Survey-on-AI-Agents-for-Data-Management-Taxonomy-Progress-and-Opportunities?color=blue) [![Stars](https://img.shields.io/github/stars/ArnobRahee/A-Survey-on-AI-Agents-for-Data-Management-Taxonomy-Progress-and-Opportunities?color=blue)](https://github.com/ArnobRahee/A-Survey-on-AI-Agents-for-Data-Management-Taxonomy-Progress-and-Opportunities) [![Forks](https://img.shields.io/github/forks/ArnobRahee/A-Survey-on-AI-Agents-for-Data-Management-Taxonomy-Progress-and-Opportunities?color=blue&label=Fork)](https://github.com/ArnobRahee/A-Survey-on-AI-Agents-for-Data-Management-Taxonomy-Progress-and-Opportunities)

This repository maintains the paper list for our survey: **"A Survey on AI Agents for Data Management: Taxonomy, Progress, and Opportunities"**

> **Authors:** Arnob Rahee and Arijit Khan, Bowling Green State University

The survey covers **52 primary publications** (first public version between 1 January 2023 and 18 August 2026) across **eleven data management task families**. GenDB is counted under both SQL Query Optimization and Database Engine Design, giving **53 task placements**. Each system is labeled on the four orthogonal taxonomy dimensions and two secondary descriptors defined in Section 3 of the paper.

## Content

- [Taxonomy Labels](#taxonomy-labels)
- [AI Agents for Data Management](#ai-agents-for-data-management)
  - [Data Quality & Integration](#data-quality--integration)
    - [Data Cleaning](#data-cleaning)
    - [Entity Resolution](#entity-resolution)
    - [Schema Matching](#schema-matching)
    - [ETL Automation](#etl-automation)
  - [Query & Optimization](#query--optimization)
    - [Text-to-SQL](#text-to-sql)
    - [SQL Query Optimization](#sql-query-optimization)
    - [Database Tuning](#database-tuning)
    - [Database Engine Design](#database-engine-design)
  - [Governance & Knowledge](#governance--knowledge)
    - [Multimodal Data Management](#multimodal-data-management)
    - [Data Governance & Cataloging](#data-governance--cataloging)
    - [Semantic Web & Knowledge Graph Engineering](#semantic-web--knowledge-graph-engineering)
- [Benchmarks Discussed in the Survey](#benchmarks-discussed-in-the-survey)
- [Related Surveys](#related-surveys)

---

## Taxonomy Labels

| Dimension | Labels |
|:--|:--|
| **C** – Control-flow architecture | C0 Online action loop · C1 Predeclared workflow · C2 Runtime-synthesized dependency graph · C3 Explicit state machine |
| **O** – Inter-agent orchestration | O0 Not applicable (single agent) · O1 Supervisor-mediated · O2 Protocol-mediated handoff · O3 Peer cooperation · O4 Deliberative agreement |
| **P** – Planning strategy | P0 Local action selection · P1 One-shot decomposition · P2 Conditional routing · P3 Feedback replanning · P4 Candidate search or optimization |
| **M** – Memory design | M0 Context-only state · M1 Run-scoped working state · M2 Cross-run retrievable memory · M3 Versioned persistent state |
| **A** – Agent configuration | A1 Single agent, no human in the run · A2 Multiple agents, fixed roles · A3 Multiple agents, runtime delegation · A4 Human in the loop during the run |
| **R** – Grounding mechanism | R1 None · R2 Execution feedback · R3 Retrieval · R4 Formal verification |

`?` = insufficiently reported. A and R are configuration descriptors, not autonomy levels.

---

# AI Agents for Data Management

## Data Quality & Integration

### Data Cleaning

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 1 | Data Interpreter: An LLM Agent for Data Science | ACL 2025 (Findings) | 2025 | Published | Single | C2 | O0 | P3 | M1 | A1 | R2 | [Link](https://aclanthology.org/2025.findings-acl.1016/) |
| 2 | DS-Agent: Automated Data Science by Empowering Large Language Models with Case-Based Reasoning | ICML 2024 | 2024 | Published | Single | C1 | O0 | P3 | M2 | A1 | R3 | [Link](https://proceedings.mlr.press/v235/guo24b.html) |
| 3 | Data-Copilot: Bridging Billions of Data and Humans with Autonomous Workflow | ICLR 2024 Workshop (LLM Agents) | 2024 | Published | Single | C2 | O0 | P1 | M2 | A1 | R2 | [Link](https://iclr.cc/virtual/2024/22171) |
| 4 | LAMBDA: A Large Model Based Data Agent | J. American Statistical Association | 2025 | Published | Multi | C1 | O2 | P0 | M1 | A2 | R3 | [Link](https://arxiv.org/abs/2407.17535) |
| 5 | CleanAgent: Automating Data Standardization with LLM-based Agents | VLDB 2025 Workshop (DATAI) | 2025 | Published | Multi | C1 | O1 | P0 | M1 | A2 | R2 | [Link](https://www.vldb.org/2025/Workshops/VLDB-Workshops-2025/DATAI/DATAI25_8.pdf) |
| 6 | AutoKaggle: A Multi-Agent Framework for Autonomous Data Science Competitions | OpenReview | 2025 | Preprint | Multi | C1 | O4 | P3 | M1 | A2 | R2 | [Link](https://openreview.net/forum?id=09LEjbLcZW) |
| 7 | AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML | ICML 2025 | 2025 | Published | Multi | C3 | O1 | P4 | M1 | A2 | R3 | [Link](https://dl.acm.org/doi/10.5555/3780338.3782723) |

### Entity Resolution

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 8 | Multi-Agent RAG Framework for Entity Resolution: Advancing Beyond Single-LLM Approaches with Specialized Agent Coordination | Computers (MDPI) | 2025 | Published | Multi | C3 | O1 | P2 | M1 | A2 | R3 | [Link](https://www.mdpi.com/2073-431X/14/12/525) |
| 9 | Harmonia — Interactive Data Harmonization with LLM Agents: Opportunities and Challenges | NOVAS @ SIGMOD/PODS 2025 | 2025 | Published | Single | C0 | O0 | P0 | M1 | A4 | R2 | [Link](https://arxiv.org/abs/2502.07132) |

### Schema Matching

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 10 | Agent-OM: Leveraging LLM Agents for Ontology Matching | PVLDB 18(3) | 2024 | Published | Multi | C1 | O2 | P1 | M1 | A2 | R3 | [Link](https://www.vldb.org/pvldb/vol18/p516-qiang.pdf) |
| 11 | LLMA — Large Language Model Assisted Multi-Agent Dialogue for Ontology Alignment | AAMAS 2024 | 2024 | Published | Multi | C1 | O4 | P0 | M1 | A2 | R3 | [Link](https://dl.acm.org/doi/abs/10.5555/3635637.3663238) |

### ETL Automation

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 12 | DocETL: Agentic Query Rewriting and Evaluation for Complex Document Processing | PVLDB 18(9) | 2025 | Published | Multi | C2 | O2 | P4 | M1 | A2 | R2 | [Link](https://www.vldb.org/pvldb/vol18/p3035-shankar.pdf) |
| 13 | IntelligentETL — Intelligent ETL for Enterprise Software Applications Using Unstructured Data | J. Software Eng. & Applications | 2025 | Published | Multi | C3 | O1 | P2 | M1 | A3 | R3 | [Link](https://doi.org/10.4236/jsea.2025.181001) |
| 14 | TexeraAgent: An AI-Agent for Data Science Using Dataflows (demo version: BobFlow) | SAO Workshop; PVLDB 19(12) Demo | 2026 | Published | Single | C2 | O0 | P3 | M1 | A4 | R3 | [Link](https://bauplanlabs.github.io/SAO-workshop/papers/48.pdf) · [BobFlow](https://www.vldb.org/pvldb/vol19/p4718-bai.pdf) |
| 15 | kRAIG: A Natural Language-Driven Agent for Automated DataOps Pipeline Generation | arXiv | 2026 | Preprint | Single | C0 | O0 | P0 | M1 | A4 | R3 | [Link](https://arxiv.org/abs/2603.20311) |

## Query & Optimization

### Text-to-SQL

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 16 | ExeSQL: Self-Taught Text-to-SQL Models with Execution-Driven Bootstrapping for SQL Dialects | EMNLP 2025 (Findings) | 2025 | Published | Single | C1 | O0 | P4 | M1 | A1 | R2 | [Link](https://arxiv.org/abs/2505.17231) |
| 17 | Spider-Agent — Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows | ICLR 2025 | 2025 | Published | Single | C0 | O0 | P0 | M1 | A1 | R2 | [Link](https://arxiv.org/abs/2411.07763) |
| 18 | Intelli-Dispatch-SQL: An LLM-Based Agent for Reliable Text-to-SQL in Power Dispatching | Energy and AI | 2025 | Published | Single | C1 | O0 | P0 | M? | A1 | R2 | [Link](https://doi.org/10.1016/j.egyai.2025.100591) |
| 19 | Optimizing Text-to-SQL Conversion Techniques through the Integration of Intelligent Agents and Large Language Models | Information Processing & Management | 2025 | Published | Single | C0 | O0 | P2 | M0 | A1 | R2 | [Link](https://doi.org/10.1016/j.ipm.2025.104136) |
| 20 | AskDB: An LLM Agent for Natural Language Interaction with Relational Databases | arXiv | 2025 | Preprint | Single | C0 | O0 | P0 | M1 | A1 | R3 | [Link](https://arxiv.org/abs/2511.16131) |
| 21 | A Semantic-Layer-Mediated Agent for Natural Language to SQL over Heterogeneous Enterprise Databases | arXiv | 2026 | Preprint | Single | C0 | O0 | P0 | M1 | A1 | R3 | [Link](https://arxiv.org/abs/2606.31041) |
| 22 | MAC-SQL: A Multi-Agent Collaborative Framework for Text-to-SQL | COLING 2025 | 2025 | Published | Multi | C1 | O2 | P3 | M1 | A2 | R2 | [Link](https://aclanthology.org/2025.coling-main.36/) |
| 23 | CHESS: Contextual Harnessing for Efficient SQL Synthesis | arXiv | 2024 | Preprint | Multi | C1 | O2 | P4 | M1 | A2 | R3 | [Link](https://arxiv.org/abs/2405.16755) |
| 24 | SQLFixAgent: Towards Semantic-Accurate Text-to-SQL Parsing via Consistency-Enhanced Multi-Agent Collaboration | AAAI 2025 | 2025 | Published | Multi | C1 | O2 | P4 | M2 | A2 | R3 | [Link](https://doi.org/10.1609/aaai.v39i1.31979) |
| 25 | MageSQL — Demonstration of a Multi-Agent Framework for Text to SQL Applications with Large Language Models | CIKM 2024 (Demo) | 2024 | Published | Multi | C1 | O2 | P0 | M? | A2 | R3 | [Link](https://dl.acm.org/doi/10.1145/3627673.3679216) |
| 26 | AgentSM: Semantic Memory for Agentic Text-to-SQL | arXiv | 2026 | Preprint | Multi | C0 | O1 | P0 | M2 | A3 | R3 | [Link](https://arxiv.org/abs/2601.15709) |
| 27 | AgentNLQ: A General-Purpose Agent for Natural Language to SQL | arXiv | 2026 | Preprint | Multi | C3 | O1 | P3 | M1 | A2 | R3 | [Link](https://arxiv.org/abs/2605.19010) |

### SQL Query Optimization

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 28 | QUITE: A Query Rewrite System Beyond Rules with LLM Agents | arXiv | 2025 | Preprint | Multi | C3 | O2 | P4 | M1 | A2 | R4 | [Link](https://arxiv.org/abs/2506.07675) |
| 29 | GenDB: The Next Generation of Query Processing – Synthesized, Not Engineered | arXiv | 2026 | Preprint | Multi | C1 | O2 | P4 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2603.02081) |

### Database Tuning

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 30 | Panda: Performance Debugging for Databases Using LLM Agents | CIDR 2024 | 2024 | Published | Single | C1 | O0 | P0 | M2 | A1 | R3 | [Link](https://www.amazon.science/publications/panda-performance-debugging-for-databases-using-llm-agents) |
| 31 | AgentTune: An Agent-Based Large Language Model Framework for Database Knob Tuning | Proc. ACM Manag. Data 3(6) | 2025 | Published | Multi | C1 | O2 | P4 | M1 | A2 | R2 | [Link](https://dl.acm.org/doi/10.1145/3769758) |
| 32 | StorageXTuner: An LLM Agent-Driven Automatic Tuning Framework for Heterogeneous Storage Systems | arXiv | 2025 | Preprint | Multi | C1 | O2 | P4 | M2 | A2 | R3 | [Link](https://arxiv.org/abs/2510.25017) |
| 33 | AMAZe: A Multi-Agent Zero-Shot Index Advisor for Relational Databases | arXiv | 2025 | Preprint | Multi | C3 | O1 | P2 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2508.16044) |
| 34 | IDSTune: A Multi-Agent Collaborative Framework for Integrated Database System Tuning | arXiv | 2026 | Preprint | Multi | C1 | O1 | P4 | M1 | A2 | R3 | [Link](https://arxiv.org/abs/2607.22031) |

### Database Engine Design

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 35 | Bespoke OLAP: Synthesizing Workload-Specific One-size-fits-one Database Engines | PVLDB 19(11) | 2026 | Published | Multi | C1 | O3 | P4 | M3 | A3 | R2 | [Link](https://www.vldb.org/pvldb/vol19/p3759-wehrstein.pdf) |
| 36 | GenDB: The Next Generation of Query Processing – Synthesized, Not Engineered *(also listed under SQL Query Optimization)* | arXiv | 2026 | Preprint | Multi | C1 | O2 | P4 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2603.02081) |

## Governance & Knowledge

### Multimodal Data Management

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 37 | XMODE: Explainable Multi-Modal Data Exploration in Natural Language via LLM Agent | arXiv (v1) | 2024 | Preprint | Single | C2 | O0 | P3 | M1 | A1 | R2 | [Link](https://arxiv.org/abs/2412.18428v1) |
| 38 | M2EX — Multi-Modal Data Exploration via Language Agents | IJCNLP-AACL 2025 (Findings) | 2025 | Published | Single | C2 | O0 | P3 | M1 | A1 | R2 | [Link](https://aclanthology.org/2025.findings-ijcnlp.47/) |
| 39 | DataCross: A Unified Benchmark and Agent Framework for Cross-Modal Heterogeneous Data Analysis | arXiv | 2026 | Preprint | Multi | C1 | O1 | P3 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2601.21403) |
| 40 | HM-RAG: Hierarchical Multi-Agent Multimodal Retrieval Augmented Generation | ACM MM 2025 | 2025 | Published | Multi | C1 | O4 | P2 | M0 | A2 | R3 | [Link](https://doi.org/10.1145/3746027.3754761) |
| 41 | LightVA: Lightweight Visual Analytics with LLM Agent-Based Task Planning and Execution | IEEE TVCG | 2024 | Published | Multi | C2 | O1 | P3 | M1 | A4 | R2 | [Link](https://ieeexplore.ieee.org/abstract/document/10753451) |

### Data Governance & Cataloging

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 42 | Data Product MCP: Chat with Your Enterprise Data | arXiv | 2026 | Preprint | Single | C0 | O0 | P2 | M0 | A1 | R3 | [Link](https://arxiv.org/abs/2601.08687) |
| 43 | Metadata Reasoner — An Agentic Approach to Metadata Reasoning | arXiv | 2026 | Preprint | Single | C0 | O0 | P3 | M1 | A1 | R3 | [Link](https://arxiv.org/abs/2604.20144) |
| 44 | DataGovAgent — DataGovBench: Benchmarking LLM Agents for Real-World Data Governance Workflows | arXiv | 2025 | Preprint | Multi | C2 | O2 | P1 | M1 | A2 | R3 | [Link](https://arxiv.org/abs/2512.04416) |

### Semantic Web & Knowledge Graph Engineering

| NO | Paper | Venue | Year | Status | Agents | C | O | P | M | A | R | Link |
|:--:|:------|:------|:----:|:------:|:------:|:-:|:-:|:-:|:-:|:-:|:-:|:----:|
| 45 | Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph | ICLR 2024 | 2024 | Published | Single | C1 | O0 | P4 | M1 | A1 | R3 | [Link](https://arxiv.org/abs/2307.07697) |
| 46 | KG-Agent: An Efficient Autonomous Agent Framework for Complex Reasoning over Knowledge Graph | ACL 2025 | 2025 | Published | Single | C0 | O0 | P0 | M1 | A1 | R2 | [Link](https://arxiv.org/abs/2402.11163) |
| 47 | GR-Agent: Adaptive Graph Reasoning Agent under Incomplete Knowledge | arXiv | 2025 | Preprint | Single | C0 | O0 | P0 | M1 | A1 | R2 | [Link](https://arxiv.org/abs/2512.14766) |
| 48 | MAKG — A Multi-Agent Collaborative Framework for Constructing Knowledge Graphs from Text | IEEE ICKG 2024 | 2024 | Published | Multi | C3 | O2 | P2 | M1 | A2 | R2 | [Link](https://ieeexplore.ieee.org/document/10825161) |
| 49 | Chatty-KG: A Multi-Agent AI System for On-Demand Conversational Question Answering over Knowledge Graphs | arXiv | 2025 | Preprint | Multi | C1 | O1 | P4 | M1 | A2 | R4 | [Link](https://arxiv.org/abs/2511.20940) |
| 50 | KARMA: Leveraging Multi-Agent LLMs for Automated Knowledge Graph Enrichment | NeurIPS 2025 | 2025 | Published | Multi | C1 | O? | P? | M? | A2 | R2 | [Link](https://openreview.net/forum?id=k0wyi4cOGy) |
| 51 | AGENTiGraph: A Multi-Agent Knowledge Graph Framework for Interactive, Domain-Specific LLM Chatbots | CIKM 2025 | 2025 | Published | Multi | C1 | O2 | P1 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2508.02999) |
| 52 | MAGG — From Extraction to Governed Memory: Multi-Agent Knowledge Graph Construction with Domain-Expert Review | arXiv | 2026 | Preprint | Multi | C1 | O2 | P2 | M2 | A2 | R2 | [Link](https://arxiv.org/abs/2608.28642) |
| 53 | From SQL to Knowledge Graphs: An LLM-Driven Multi-Agent Approach with Data Schema Improvement | IEEE IRI 2026 | 2026 | Published | Multi | C1 | O4 | P4 | M1 | A2 | R2 | [Link](https://arxiv.org/abs/2608.26117) |

---

## Benchmarks Discussed in the Survey

These benchmarks are used as supporting literature and are not counted as primary studies.

| NO | Paper | Task | Venue | Year | Link |
|:--:|:------|:-----|:------|:----:|:----:|
| 1 | AutoDCWorkflow: LLM-Based Data Cleaning Workflow Auto-Generation and Benchmark | Data Cleaning | EMNLP 2025 (Findings) | 2025 | [Link](https://aclanthology.org/2025.findings-emnlp.410/) |
| 2 | ELT-Bench: An End-to-End Benchmark for Evaluating AI Agents on ELT Pipelines | ETL Automation | PVLDB | 2025 | [Link](https://www.vldb.org/pvldb/vol19/p84-jin.pdf) |

---

## Related Surveys

| NO | Paper | Venue | Year | Link |
|:--:|:------|:------|:----:|:----:|
| 1 | LLM/Agent-as-Data-Analyst: A Survey | arXiv | 2025 | [Link](https://arxiv.org/abs/2509.23988) |
| 2 | A Survey of LLM × Data | arXiv | 2025 | [Link](https://arxiv.org/abs/2505.18458) |
| 3 | Large Language Model-Based Data Science Agent: A Survey | arXiv | 2025 | [Link](https://arxiv.org/abs/2508.02744) |
| 4 | A Survey of Data Agents: Emerging Paradigm or Overstated Hype? | arXiv | 2025 | [Link](https://arxiv.org/abs/2510.23587) |
