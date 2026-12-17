# 10 Enterprise GPT: Employee and Consumer Assistant (RAG)

Use cases: internal employee assistant, consumer assistant.

## 1. Problem framing

Employee: answers on circulars, SOPs, product terms, HR policy, SBP regulations, with citations, in English and Urdu, respecting document access rights. Consumer: product and service questions, branch info, simple account actions via tools, with strict guardrails.

## 2. SOTA summary

Standard RAG (chunk, embed, retrieve, generate) is the baseline. Current practice adds: hybrid search (BM25 + dense), re-ranking, query rewriting, agentic multi-step retrieval (orchestrator + sub-agents), and evaluation with faithfulness and context metrics. Banking-specific benchmarks (FinDoc-RAG, FinS-Pilot) show **multi-document synthesis is the hardest case**. Fine-tuning plus RAG helps most on multi-hop questions.

## 3. Recommended approach

1. Hybrid retrieval with a multilingual embedding model (Urdu + English) and a re-ranker.
2. Document-level ACLs enforced at retrieval time (from SharePoint / DMS permissions).
3. Agentic retrieval only for multi-document questions; plain RAG for the rest (cheaper).
4. Answer with citations; refuse when retrieval confidence is low; circular version and effective date shown.
5. Evaluation set of 300 real staff questions built with branch and ops staff before go-live.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | Bank financial-statement QA benchmark, [arXiv 2609.03654](https://arxiv.org/abs/2609.03654) | Banking QA dataset | [V] |
| 2026 | ABN AMRO thesis: domain-adapted Mistral-7B + RAG, [LIACS](https://theses.liacs.nl/pdf/2025-2026-GirottiLLuca.pdf) | Multi-hop RAG more than doubled score on hardest queries | [V] |
| 2026 | Verbatim-grounded RAG for bank DDQs, [TU Wien](https://repositum.tuwien.at/bitstream/20.500.12708/231878/1/Selenge%20Tuvshin%20-%202026%20-%20Retrieval%20Augmented%20Generation%20A%20Multi-Stage...pdf) | Answers grounded in exact spans | [V] |
| 2025 | RAG for Fintech: agentic design and evaluation (Mastercard et al.), [arXiv 2510.25518](https://arxiv.org/abs/2510.25518) | Orchestrator + sub-agents beat plain RAG on precision and relevance | [V] |
| 2025 | FinDoc-RAG, [FinNLP 2025](https://preview.aclanthology.org/ingest-emnlp/2025.finnlp-2.9.pdf) | 600+ QA over 46 bank documents; multi-doc synthesis hardest | [V] |
| 2025 | FinS-Pilot, CIKM 2025, [arXiv 2506.02037](https://arxiv.org/abs/2506.02037) | Benchmark from real financial-assistant logs | [V] |
| 2024 | Edge et al., GraphRAG, [arXiv 2404.16130](https://arxiv.org/abs/2404.16130) | Global questions over corpora | [F] |
| 2023 | Es et al., RAGAS, [arXiv 2309.15217](https://arxiv.org/abs/2309.15217) | Faithfulness / context metrics | [F] |
| 2023 | FinanceBench, [arXiv 2311.11944](https://arxiv.org/abs/2311.11944) | Financial QA over filings | [F] |
| 2020 | Lewis et al., RAG, [arXiv 2005.11401](https://arxiv.org/abs/2005.11401) | Origin of RAG | [F] |

## 5. Case studies

- Citibank Pakistan AI tools, [Business Recorder](https://www.brecorder.com/news/amp/40383146) [V] (details not read).
- SBP NIBAF training material: "Generative AI for Banking", [NIBAF PDF](https://nibaf.sbp.org.pk/pdf/trainings/2025/GENERATIVE%20AI%20FOR%20BANKING.pdf) [V].

## 6. POC metrics

Answer correctness (SME-graded), citation faithfulness, refusal correctness, retrieval recall@k, Urdu answer quality, p95 latency, permission-leak tests (must be zero).

## 7. Risks and open questions

- Stale circulars: need version and supersession metadata.
- Consumer bot: prompt-injection and misinformation risk; keep tool actions narrow.
- Document sources and their permission model to confirm.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
