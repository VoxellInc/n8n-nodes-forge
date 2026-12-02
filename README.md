# @voxell/n8n-nodes-forge

An [n8n](https://n8n.io) community node that adds **Voxell Forge** embeddings to your workflows.

[Voxell Forge](https://voxell.ai/forge/) is Voxell's OpenAI-compatible text-embedding and retrieval
platform with two production embedding tiers: `turbo` (`1024d`, `$0` forever) and `pro` (`2560d`
Matryoshka `256..2560`, `$0.25/1M` tokens). This package ships an **Embeddings sub-node** that
plugs into n8n's Vector Store and Retriever nodes anywhere you would use "Embeddings OpenAI."

## Install

In n8n, open **Settings > Community Nodes > Install** and enter `@voxell/n8n-nodes-forge`.

## Use

1. Add a credential: **Forge API** and paste your key (`turbo` is free forever with no card at
   [dash.voxell.ai](https://dash.voxell.ai)). Base URL defaults to `https://api.voxell.ai`.
2. In a Vector Store node (In-Memory, Qdrant, Pinecone, PGVector), set the **Embeddings** sub-node
   to **Embeddings Forge**.
3. Pick a **Model** (`turbo` or `pro`) and optionally a **Dimensions (MRL)** value to truncate
   (re-normalized server-side) for smaller vectors. Use the same dimension for documents and queries.

Forge is asymmetric: the node embeds stored documents as `document` and search queries as `query`
automatically for higher retrieval precision.

## Models

| Model | Dim | Pricing & Notes |
| ----- | --- | --------------- |
| `turbo` | 1024 | `$0` forever (free tier, rate-limited, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`) |

## Measured on public documents

On four public corpora, 7,817 documents and 980,885 passages in total, Voxell's retrieval pipeline
was asked 800 questions (200 per corpus) on 2026-10-05. The first result answers the question for
83% of them, and one of the top three results answers it for 90%. The right document is in the top
ten for 95%. With two-stage `Max` neural reranking, Voxell Forge reaches `0.8849 nDCG@10` and
`75.93% Strict@1`. Receipts are published at [voxell.ai/retrieval](https://voxell.ai/retrieval/).

| Corpus | Documents | First result answers the question | One of the top three answers it |
| ------ | --------- | --------------------------------- | ------------------------------- |
| SEC filings | 2,010 | 91% | 95% |
| USPTO patents | 4,008 | 86.5% | 91.5% |
| NASA technical reports | 1,210 | 67% | 78% |
| arXiv technical papers | 589 | 86.5% | 96% |
| All four | 7,817 | 83% | 90% |

Read these for what they are. The questions were written by a model from the documents and judged
against the passage text, which is easier than a test set written by people. They measure the full
retrieval pipeline, of which embedding is one step. This node gives an n8n workflow the embedding
step.

## Documentation, Benchmarks & Zero-Install MCP

- **Voxell Forge Overview:** [https://voxell.ai/forge/](https://voxell.ai/forge/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **Migrate from OpenAI `text-embedding-3-large`:** [https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/)
- **Vertex AI Search vs Forge Sovereign VPC:** [https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/](https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/)

## License

MIT (c) Voxell, Inc.
