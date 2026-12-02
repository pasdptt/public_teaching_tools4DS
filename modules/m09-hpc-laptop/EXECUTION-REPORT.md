# Execution report — module m09

**Date:** 2 December 2026. Every result below comes from running the code **[V]**.

## 1. Environments

The two pinned environments of the [m04 execution report](../m04-pca/EXECUTION-REPORT.md#1-environments), with `numba` and `pyarrow` added to both pins: numba 0.68.1 and pyarrow 26.0.1 locally; numba 0.61.2 and pyarrow 18.1.0 in the Colab proxy (the proxy pins assume Colab's preinstalled versions; 0.61 is the oldest Numba that supports the proxy's numpy 2.2). The CI machine shows 4 CPU cores.

## 2. Results

| Check | Pinned local | Colab proxy |
|---|---|---|
| Student notebook: valid, no outputs, badge and setup cell, every task raises `NotImplementedError` | pass | pass |
| Student notebook: given cells run top to bottom with every task and self-check removed | pass | pass |
| Solution notebook (private): runs top to bottom, all 5 self-checks print `OK`, ids match the student notebook | pass | pass |
| Whole test run for Lab 9 (3 tests) | 32.7 s | 31.4 s |
| Mutation test (private): 6 typical mistakes injected, one at a time | 6/6 caught | 6/6 caught |
| Answer-key numbers (`key_numbers.py`, private) | identical | identical |

**The six injected mistakes:** the sorted-formula weights off by one (T1); the memory of $n$ values instead of $n^2$ (T1); the EWMA recursion started at 0 (T2); folds not fixed, `cv=5` (T3); the mean of chunk means (T4); the error divided by $\|A\|_F$ instead of the best possible error (T5).

## 3. Numbers quoted in the lecture outline and the lab

**Deterministic numbers** (identical in both environments):

| Quantity | Value |
|---|---|
| GMD of the 2,000-value sample; of the 200,000-value sample | 1.778253; 1.707502 |
| Memory of the $n \times n$ float64 array: $n = 20{,}000$; $n = 200{,}000$ | 3.2 GB; 320 GB |
| EWMA: Numba and Python loop vs pandas `ewm(adjust=False)`, largest difference | below $10^{-9}$ |
| Random forest, 300 trees, 5-fold CV on the digits: mean accuracy, serial = parallel | 0.9766 (identical scores) |
| Sales table: files; rows; size on disk | 10; 12,250,000; 61–62 MB |
| Chunked means vs DuckDB, largest difference | 0 (to print precision) |
| Mean of chunk means: largest error; stores off by more than 1 | 2.73; 110 of 500 |
| Randomised SVD, rank 10, error / best error for `n_iter` = 0, 1, 2, 4 | 1.1145, 1.0045, 1.0005, 1.0000 |
| Largest singular value, relative error at `n_iter` = 0 | 0.093 |
| Share of variance on 10 components: full PCA; incremental PCA (batches of 500) | 0.3913; 0.3904 |
| Amdahl bound, $f = 0.9$: 2 cores; 4 cores; limit | 1.82; 3.08; 10 |
| Sales table in stored types; in 64-bit types | 98 MB; 294 MB |
| Float32 running sum of 10 million amounts: relative error | 0.32% |
| Randomised SVD, `n_iter = 0`, error / best: $\sigma_j = 1/\sqrt j$; $1/j$; $0.7^j$ | 1.1145; 1.2199; 1.0025 |

**Machine-dependent numbers** (order of magnitude only; CI machine, 4 cores):

| Quantity | Pinned local | Colab proxy |
|---|---|---|
| GMD, $n = 2{,}000$: loop / broadcasting / sorted | 0.59 s / 19 ms / 0.02 ms | 0.60 s / 25 ms / 0.03 ms |
| EWMA of 1 million values: Python loop / Numba compile / Numba run / pandas | 0.24 s / 0.35 s / 1.8 ms / 10 ms | 0.31 s / 0.34 s / 1.8 ms / 9 ms |
| 5,000 tiny tasks: serial / parallel / parallel in batches of 500 | 0.040 / 0.308 / 0.070 s | 0.047 / 0.326 / 0.083 s |
| Random-forest CV: serial / parallel (speed-up) | 3.34 / 2.22 s (1.50) | 3.32 / 1.98 s (1.68) |
| Peak memory: import-only baseline / pandas / DuckDB | 478 / 861 / 478 MB | 438 / 809 / 438 MB |
| Full SVD of the 4,000 × 1,000 matrix | 0.61 s | 0.57 s |

Randomised-SVD times varied between runs on the CI machine (from 0.02 s to 0.6 s for the same call), which is why the lab tells students to time several runs and why no self-check uses a time.

## 4. Limitations

* **Not yet run in a real Colab runtime.** Before the session, open Lab 9 from its badge in Colab and run *Restart session and run all* once; check that `numba` and `pyarrow` import, and note the number of cores (usually 2).
* Peak memory is measured with `resource.getrusage`, which reports kilobytes on Linux (Colab) and bytes on macOS; `peak_memory_mb` handles both. It is not available on Windows (the local fallback on Windows would need WSL).
* The Colab badge points to the `main` branch, so it works once this module is merged into `main`.
