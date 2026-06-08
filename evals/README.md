# evals/ for vectordbz

Minimum evaluation scaffold for `vectordbz`.

## Layout

```text
evals/
  gold/seed_gold.jsonl
  gold/full_gold.jsonl
  gold/annotation_template.csv
  rubrics/rubric.yaml
  scripts/README.md
  fixtures/
  results/
```

## Contract

- Eval type: `rag_retrieval_qa`
- Target full gold size: `200`
- Seed cases: `3`
- Metrics: precision_at_10, recall_at_20, ndcg_at_10, citation_support, abstention_accuracy, p95_latency

Replace placeholders with real fixtures/records before using any result as portfolio evidence.
