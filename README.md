# 🔐 Agentic AI for Post-Quantum Cryptography Governance
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![RAG](https://img.shields.io/badge/Hybrid-RAG-6f42c1)

Finds cryptography in a codebase, ranks its risk and proposes NIST-standard replacements.

**Team:** [Solo / N members] | **My role:** [your part]

## 🧩 Pipeline
An Orchestrator coordinates five agents.
```mermaid
flowchart LR
A[Discovery] --> B[Risk] --> C[Migration Planning] --> D[Remediation] --> E[Compliance]
```

## ✨ Features
- Cryptographic asset inventory with HNDL-weighted (harvest now, decrypt later) risk ranking
- Hybrid RAG: TF-IDF, BM25 and knowledge graph
- Verification Gate against the NIST algorithm registry (FIPS 203/204/205)
- Human approval required; patches are never auto-applied
- Audit trace, HTML dashboard and PDF report

## 📊 Results
| Test | Result |
|---|---|
| Silent wrong answers, 15-case harness | 13.3% → 0% |
| Hybrid RAG on 16 PQC deployments | 100% accuracy and macro-F1 (small test set) |

*Source code is not included.*
