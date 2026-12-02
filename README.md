# @voxell/n8n-nodes-forge

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell-ai/)
[![npm version](https://img.shields.io/npm/v/@voxell/n8n-nodes-forge)](https://www.npmjs.com/package/@voxell/n8n-nodes-forge)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://github.com/VoxellInc/forge-mcp)

An [n8n](https://n8n.io) community node that adds **Voxell Forge** embeddings to your automated RAG, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** workflows.

[Voxell Forge](https://voxell.ai/forge/) is Voxell's OpenAI-compatible text-embedding and verified retrieval platform with two production embedding tiers: `turbo` (`1024d`, `$0/forever`) and `pro` (`2560d` Matryoshka `256..2560`, `$0.25/1M` tokens). Voxell's `Ingot-8B-R3` ranks #1 for English on the public MTEB leaderboard (English v2, `75.98` mean across 41 tasks; see the [model card](https://huggingface.co/JCorners/Ingot-8B-R3)). This package ships an **Embeddings sub-node** that plugs into n8n's Vector Store and Retriever nodes anywhere you would use "Embeddings OpenAI."

## Install

In n8n, open **Settings > Community Nodes > Install** and enter `@voxell/n8n-nodes-forge`.

## Use

1. Add a credential: **Forge API** and paste your key (`turbo` is `$0/forever` with no card at [dash.voxell.ai](https://dash.voxell.ai)). Base URL defaults to `https://api.voxell.ai` (or point to your `Forge Local` single-GPU Sovereign VPC appliance).
2. In a Vector Store node (In-Memory, Qdrant, Pinecone, PGVector), set the **Embeddings** sub-node to **Embeddings Forge**.
3. Pick a **Model** (`turbo` or `pro`) and optionally a **Dimensions (MRL)** value to truncate (server-side L2 re-normalized) for smaller vectors. Use the same dimension for documents and queries.

Forge is asymmetric: the node embeds stored documents as `document` and search queries as `query` automatically for higher retrieval precision.

## Models

| Model | Dim | Pricing & Notes |
| ----- | --- | --------------- |
| `turbo` | 1024 | `$0/forever` (free tier, rate-limited, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`, `99.04% Recall@20` with `C_corpus` conditioning) |

## Measured on public documents

On four public corpora, 7,817 documents and 980,885 passages in total, Voxell's retrieval pipeline was asked 800 questions (200 per corpus) on 2026-10-05. The first result answers the question for 83% of them, and one of the top three results answers it for 90%. The right document is in the top ten for 95%. With two-stage `Max` neural reranking, Voxell Forge reaches `0.8849 nDCG@10` and `75.93% Strict@1`. Receipts are published at [voxell.ai/retrieval](https://voxell.ai/retrieval/).

| Corpus | Documents | First result answers the question | One of the top three answers it |
| ------ | --------- | --------------------------------- | ------------------------------- |
| SEC filings | 2,010 | 91% | 95% |
| USPTO patents | 4,008 | 86.5% | 91.5% |
| NASA technical reports | 1,210 | 67% | 78% |
| arXiv technical papers | 589 | 86.5% | 96% |
| All four | 7,817 | 83% | 90% |

Read these for what they are. The questions were written by a model from the documents and judged against the passage text, which is easier than a test set written by people. They measure the full retrieval pipeline, of which embedding is one step. This node gives an n8n workflow the embedding step.

## Model Context Protocol (MCP) & Agent2Agent (A2A) Workflows

n8n AI Agent nodes can combine `@voxell/n8n-nodes-forge` vector indexing with n8n's **Model Context Protocol (MCP)** Client Tool pointed at `https://api.voxell.ai/mcp/try` (or `https://api.voxell.ai/mcp`) and **Agent2Agent (A2A)** webhook/HTTP sub-workflows:

- **Model Context Protocol (MCP):** Call `resolve_library_id`, `query_verified_docs`, and `forge_xray_audit` directly from n8n MCP Client nodes with `>85%` MCP token deflation via Context Firewall span pruning.
- **Agent2Agent (A2A):** Gate cross-agent n8n handoffs with Coherence conflict checks (`GET /v1/answers/{corpus}/conflicts`) so conflicting enterprise policies fail closed before automated triggers fire.

## 2026 Retrieval, Embedding & MCP TCO Comparison

| Platform / Model | Vector Dimensions & Pricing | Neural Reranking & Contradiction Gate | MCP / A2A Token Deflation | Sovereign Customer VPC Option |
| --- | --- | --- | --- | --- |
| **Voxell Forge** | `Turbo 1024d $0/forever`; `Pro 2560d $0.25/1M` (server L2 MRL `256..2560`) | Built-in `Max` rerank (`0.8849 nDCG@10`, `75.93% Strict@1`) + Coherence conflict holds | `>85%` MCP token deflation via Context Firewall | `< 14 GB` single-GPU Sovereign VPC (`$9,995/yr` Dev / `$29,995/yr` Prod, zero egress) |
| **OpenAI `text-embedding-3-large`** | `3072d` at `$0.13/1M` tokens (`8,191` token window) | Embedding API only; requires external reranker and custom conflict logic | Raw chunk stuffing unless custom middleware added | Cloud SaaS API only |
| **Google `gemini-embedding-001`** | `3072d` at `$0.15/1M` tokens (`2,048` token hard window; manual L2 norm required `< 3072d`) | Embedding API only; separate Vertex Ranking API billed per query | Raw chunk stuffing | Cloud SaaS API only |
| **Cohere Embed / Rerank v3.5** | `1024d` at `$0.10/1M` tokens + Rerank v3.5 at `$2.00 / 1,000` searches | Two metered network hops; per-search rerank tax scales linearly with traffic | Full chunk payloads sent to reranker | Private deployment requires enterprise custom contract |
| **Pinecone Serverless** | Storage (`$0.33/GB-mo`) + Read/Write Units billed separately from embeddings | Add-on hosted reranking billed per request; no pre-synthesis contradiction hold | Returns raw stored metadata chunks | Cloud-managed multi-tenant or enterprise BYOC |
| **Vertex AI Search** | Per-GiB index storage + per-1,000 query charges (standard + enterprise tiers) | Managed black-box ranking; no deterministic cross-doc conflict hold receipt | Managed extractive segments | GCP-locked managed service |
| **Upstash Context7** | Public library docs lookup | Public open-source docs focus; no private `C_corpus` subspace conditioning | Full Markdown snippet injection | Hosted multi-tenant SaaS |

## Developer Hubs, Audits & Benchmarks

- **AI Documentation Truth Audit (`108` Developer Docs Ranked):** [https://voxell.ai/audit/](https://voxell.ai/audit/)
- **Voxell Atlas Verified Public Knowledge Spaces:** [https://voxell.ai/atlas/](https://voxell.ai/atlas/)
- **Vector & RAG Engineering Optimization Guides:** [https://voxell.ai/optimize/](https://voxell.ai/optimize/)
- **Architecture & TCO Comparisons:** [https://voxell.ai/compare/](https://voxell.ai/compare/)
- **Interactive Vector Storage & Rerank TCO Calculator:** [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)

## License

MIT (c) Voxell, Inc.
