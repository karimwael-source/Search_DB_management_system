# KnowledgeLens | Run results

16 December 2026 · CSAI302 Lab 09 · local Windows run

The CLI indexed 309 chunks from 19 Markdown guides. All six automated tests passed. The default question retrieved the relevant Lab 04 explanation, but the final answer omitted the two main write steps.

## Default question

**How does an LSM tree handle writes?**

**Actual output**

> to disk, while the LSM tree really writes and merges files. [4] The advantage of an LSM tree is in disk [3] That is the reason write-heavy systems (RocksDB, Cassandra) use LSM trees, and it is not visible when the B+ tree is in RAM. [5]

**Source check.** All five retrieved chunks passed the evidence rule. All three citations resolve to the retrieved Lab 04 chunks (#20, #19, #21). The passage at rank 2 (#8, cosine 0.8164) explains that writes enter an in-memory memtable, then flush in sorted order to an immutable SSTable. The answer cited ranks 4, 3 and 5 and omitted both steps. Some selected text starts or ends mid-sentence.

## Evaluation against the five reference questions

Exact search, top 5, chunks of 100 words with 20 words of overlap. Each judgment compares the fresh answer with the reference in `rag_questions.json`. An answered status only indicates that the system emitted text.

| Question | System status | Review of the content |
|---|---|---|
| Q1 — What are the three passes that ARIES runs to recover after a crash? | answered | Names none of the three passes (analysis, redo, undo). |
| Q2 — Why does averaging a single attribute touch far fewer disk pages when every attribute is stored separately? | answered | Reports about seven times fewer pages, with an unrelated encryption detail. |
| Q3 — What does RPO mean in the disaster recovery plan, and how does a transaction snapshot decide which row version a read returns? | answered | Does not explain the snapshot rule or define RPO. The expected Lab 07 source ranked sixth. |
| Q4 — How do I bake sourdough bread at home? | insufficient evidence | Correctly declines a sourdough question and returns no citations. |
| Q5 — Why does ARIES skip the redo pass for transactions that committed before the crash? | answered | Returns passages about redo but does not correct the false premise. |

Across all nine evaluation rows (five questions plus four settings comparisons on Q1), all 23 citation occurrences mapped to a retrieved chunk and a real corpus chunk. Q1 still omitted the pass names with top 2 instead of top 5, and with 200-word chunks and 40-word overlap. The larger setting produced 196 chunks, two longer than the 512-token limit. The default setting had zero over the limit (maximum 366 tokens).

## Search benchmark

Synthetic workload: 1,000 normalized 32-dimensional vectors, 10 queries, seed 7, top 10, M = 16. Each query had one warm-up followed by 20 timed repetitions. Recall@10 measures agreement with exact search. Times describe this machine and exclude graph construction and embedding.

| Method | ef | Mean recall@10 | Mean query time (ms) |
|---|---:|---:|---:|
| exact | - | 1.000 | 0.1513 |
| hnsw | 10 | 0.870 | 0.9863 |
| hnsw | 50 | 1.000 | 1.9831 |

HNSW graph build: 0.12 s. Raising ef from 10 to 50 recovered all ten exact neighbors on average in this sample and increased latency. Exact search was fastest on this workload.

## Reproduce the run

Run the following from the folder containing `main.py` and `course_repo`. This run used Miniconda Python 3.13.12, NumPy 2.5.5, torch 2.15.0, transformers 5.26.0, sentence-transformers 6.3.0 and pytest 9.2.0. The model was loaded from the local cache. The course checkout was `277562d`; the project checkout was `1d8bace` with the local default-question edit.

```powershell
$env:HF_HUB_OFFLINE = '1'
$py = "C:/Users/HD  TECH/miniconda/python.exe"
& $py main.py --diagnose
& $py -m pytest -q -p no:cacheprovider test_search.py
& $py benchmark.py
& $py evaluate_rag.py
```

The evaluator writes `rag_results.json` in the working folder. For this validation it ran in a temporary folder with copies of the 19 guides and the same question file, preserving the original results. Pytest reported 6 passed and 2 SWIG deprecation warnings in 14.62 s.

**Discussion point.** Evaluate whether the output contains the requested facts as well as whether its citations resolve. A useful next experiment is to select complete, neighboring sentences and repeat these same questions.
