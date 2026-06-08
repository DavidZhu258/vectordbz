# Gold Testset Plan: vectordbz
> Generated: 2026-06-08  
> Tier: A-core  
> Project bucket: Vector database / RAG analytics product  
> Priority score: 98  
> GitHub: https://github.com/DavidZhu258/vectordbz

## Evaluation Goal

验证趋势发现、语义检索、数据同步和看板是否能在真实噪声数据上给出可追溯结果。

## Target Gold Set

- Target size: **200**
- Eval type: `rag_retrieval_qa`
- Seed cases created now: **3**
- First next step from matrix: 冻结 50 条代表性查询并生成 retrieval_evals.jsonl + dashboard smoke checklist。

## Test-set Design

150-250 条查询/趋势任务：Reddit、papers、news、jobs 混合；每条标注相关文档、期望解释、时间窗和不可回答边界。

## Metrics

Accuracy metrics:

```text
Recall@20; Precision@10; NDCG@10; citation coverage; freshness correctness; duplicate rate; trend-label agreement
```

Feasibility metrics:

```text
cold-start setup; ingestion throughput; query p95 latency; ClickHouse/Qdrant availability; dashboard load time; nightly job recovery
```

Rubric seed metrics:

- precision_at_10
- recall_at_20
- ndcg_at_10
- citation_support
- abstention_accuracy
- p95_latency

## Required Hard Cases

热门但无价值帖子、重复新闻、跨日期窗口、空召回、ClickHouse/Qdrant 部分不可用。

## Build Plan

1. Replace the 3 placeholder seed cases in `evals/gold/seed_gold.jsonl` with real examples.
2. Fill `evals/gold/annotation_template.csv` with expected labels, evidence references, and reviewer status.
3. Run a manual seed evaluation and save raw output in `evals/results/`.
4. Only after the seed suite is stable, expand `evals/gold/full_gold.jsonl` toward the target size.
5. Publish evidence only when the report includes both accuracy and feasibility metrics.

## Acceptance Bar

For portfolio use, the project must pass all seed hard negatives, have a reproducible fresh-run path, and show at least one saved result artifact under `evals/results/`.

## Evidence to Add

在线截图、数据规模、检索指标、引用样例、pipeline DAG。
