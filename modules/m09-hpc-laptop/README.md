# Module m09 — High-performance computing on a laptop (one teaching week)

| Status | Graded lab | Backlog item | Course CLOs | When |
|---|---|---|---|---|
| **Built** (2 Dec 2026): lecture, Lab 9, exercises, references, execution report | No (practice; HPC questions are assessed in graded lab G6 and final item 6) | B14 | CLO6 | see the [schedule](../../course/schedule.md) |

**Workspace:** Google Colab (open the lab with the badge below); a pinned local environment is the fallback.

| Material | Link |
|---|---|
| **Lecture slides** (22 slides, for projection; match the outline section for section) | [m09 lecture deck](https://claude.ai/artifact/8ZEbFxPSbkry9ZZP7Vy9rJ) |
| Lecture outline (2 h, with timings and worked examples) | [`lecture/outline.md`](lecture/outline.md) |
| Lab 9 — High-performance computing on a laptop (practice; run-through in the session, then redone as homework and uploaded in Teams) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pasdptt/public_teaching_tools4DS/blob/main/modules/m09-hpc-laptop/lab/lab9_hpc_laptop.ipynb) [`lab/lab9_hpc_laptop.ipynb`](lab/lab9_hpc_laptop.ipynb) |
| Problem set (independent work; final-exam practice) | [`exercises/problem-set.md`](exercises/problem-set.md) |
| Misconception checks (in lecture) | [`exercises/misconception-checks.md`](exercises/misconception-checks.md) |
| References (each verified against its DOI record) | [`references.md`](references.md) |
| Execution report | [`EXECUTION-REPORT.md`](EXECUTION-REPORT.md) |

The solution, answer keys and marking notes are kept in the private instructor material.

## Objectives

By the end of this module a student can:

| ID | Objective (observable) | Evidence |
|---|---|---|
| m09-O1 | **Measure** the time and peak memory of a computation correctly (repeats, warm-up, a fresh process) and **locate** the bottleneck. | Lab 9 T1–T2, Q1; problem set P1, P6 |
| m09-O2 | **Speed up** a statistic by a better algorithm, by vectorisation, or by JIT compilation with Numba, and **state** the time and memory cost of each. | Lab 9 T1–T2, Q1; problem set P2 |
| m09-O3 | **Parallelise** cross-validation with `joblib` reproducibly, and **explain** with Amdahl's law and task overheads when parallelism does not pay. | Lab 9 T3, Q2; problem set P3, P5 |
| m09-O4 | **Aggregate** data that do not fit in memory with DuckDB or by chunks, **combining** chunk results through sums and counts. | Lab 9 T4, Q3; problem set P4, P7 |
| m09-O5 | **Quantify** the accuracy–time trade-off of randomised SVD and incremental PCA against an exact baseline. | Lab 9 T5, Q4 |

## Lecture (2 h per teaching week)

* Measure first: time and memory, and how to time correctly
* Algorithms, then vectorisation: the Gini mean difference three ways; vectorising costs memory
* Compiled loops with Numba: recursions; compile time vs run time
* Parallelism: overheads, Amdahl's law, reproducible parallel cross-validation
* Data larger than memory: Parquet, DuckDB, chunks; combine sums and counts, not means
* Randomised SVD and incremental PCA (Halko et al. 2011). Distributed engines such as Spark are **out of scope** (course decision).

## Lab (3 h per teaching week)

**Lab 9 (practice):** the Gini mean difference by a double loop, by broadcasting and by a sorted formula; an EWMA recursion with Numba; tiny tasks and a random-forest cross-validation with `joblib`; mean sale per store over a 12.25-million-row synthetic Parquet table with pandas, DuckDB and chunks; randomised SVD with 0–4 power iterations against the exact SVD, and incremental PCA. Five tasks with self-checks, four written answers. Self-checks test results, never times.

**Failure analysis (required in every lab):** the memory blow-up of vectorising an $O(n^2)$ statistic (320 GB for $n = 200{,}000$) and of loading a whole table into pandas; a parallel slowdown on tiny tasks (about 7 times slower); the mean of chunk means (110 of 500 stores off by more than 1).

## Independent work (5 h per teaching week)

Redo Lab 9 (1.5 h); reading and the problem set (1 h); project integration (2.5 h): profile the team's pipeline. **M4** is due at the end of the next week.

## Datasets

| Dataset | Licence status |
|---|---|
| Synthetic sales table and low-rank matrix (generated in the notebook from the course seed) | n/a |
| Digits (registry, SHA-256 verified) | CC BY 4.0 (verified) |

## Existing material to reuse or retire

Issue codes refer to the [evidence audit](../../docs/audit/01-evidence-audit.md).

| Source | Decision |
|---|---|
| PCA on spark notebook (N10) | **Retired** (decision: no Spark in this course; it belongs to 040563105). Its idea, PCA on data too large for one pass, is covered by incremental and randomised PCA. |

## Assessment links

Practice lab; HPC questions are part of graded lab G6 (module m10) and final item 6.

## Production notes

`numba` and `pyarrow` were added to both environment pins (preinstalled in Colab; the setup cell installs Numba if a runtime lacks it); `duckdb` was already pinned. The lab writes about 60 MB of Parquet files to the runtime's working directory and needs well under 2 GB of memory.
