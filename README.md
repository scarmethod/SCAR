# SCAR: Semantic Continuity-Aware Retrieval

Code and data for **SCAR**, an adaptive retrieval-time policy that selectively expands
neighboring chunks based on query relevance weighed against a structural continuity
penalty, using a *relative* expansion threshold that transfers across embedding models
without recalibration.

## Repository contents

- `paper_replication.ipynb`: reproduces the main results (Table 1), the cross-method
  efficiency comparison, the continuity-penalty ablation, the metadata (breadcrumb)
  ablation, the per-corpus Pareto curves, and the zero-regret atomic-query analysis.
- `dataset_noise_sensitivity.ipynb`: reproduces the gold-label-noise sensitivity
  analysis (five alternative gold definitions), using the three-annotator data in
  `annotations/`.
- `reranker_comparison.ipynb`: reproduces the cross-encoder reranker baseline
  comparison (downloads `BAAI/bge-reranker-large`, ~1.3 GB, on first run).
- `datasets/`: for each of the four evaluation corpora (TCP, GDPR, Microsoft 10-K,
  Merger):
  - `{corpus}_chunks.json`: chunked documents with breadcrumb metadata (`content` is the
    breadcrumb-prepended text used for the main results; `raw_text` is the text alone).
  - `{corpus}_dataset.json`: 80 queries per corpus (40 atomic + 40 boundary-fragmented)
    with gold-chunk-ID labels.
  - `{corpus}_embeddings.npz`: chunk embeddings (`text-embedding-3-large`, 3072-dim).
  - `{corpus}_query_embeddings.npz`: query embeddings.
- `annotations/`: three anonymized annotator spreadsheets used in the IAA study
  (`annotator_a.xlsx`, `annotator_b.xlsx`, `annotator_c.xlsx`).

## Reproducing the paper

```bash
pip install -r requirements.txt
jupyter notebook paper_replication.ipynb
```

The default configuration `(k=5, lambda=0.1, gamma=0.80)` is used throughout. Most
cells run offline from the precomputed embeddings. Two analyses need extra resources:

- The **metadata ablation** cell in `paper_replication.ipynb` re-embeds raw chunk text
  with `text-embedding-3-large`; set the `OPENAI_API_KEY` environment variable to run it.
- `reranker_comparison.ipynb` downloads `BAAI/bge-reranker-large` (no API key needed).

## Method summary

For a retrieved chunk `c` and a candidate neighbor `n`, SCAR computes an expansion score

```
S(c, n) = cos(e_q, e_n) - lambda * (1 - cos(e_c, e_n))
```

and appends `n` to the context if `S(c, n) > gamma * cos(e_q, e_c)`. The threshold is
relative to the parent chunk's own query relevance, making the decision rule
approximately scale-invariant across embedding models.

## Citation

Anonymized for review.
