# Lecture outline — High-performance computing on a laptop (module m09)

**Slides:** [m09 lecture deck](https://claude.ai/artifact/8ZEbFxPSbkry9ZZP7Vy9rJ) (22 slides, for projection). The deck and this outline match section for section; the slide numbers are given in each section heading. Change both together.

**Length:** 2 hours, delivered in Thai with English slides and terms. **Lab:** [Lab 9](../lab/lab9_hpc_laptop.ipynb), a **practice lab** (guided run-through in the session; each student then redoes it as homework). HPC questions are examined in graded lab G6 (module m10) and final item 6.

Every number in this outline was produced by the Lab 9 code or the module's key-numbers script; the deterministic numbers are the same in both CI environments (see [`../EXECUTION-REPORT.md`](../EXECUTION-REPORT.md)). **Times are machine-dependent**: the times quoted are from the CI machine (4 cores) and only their order of magnitude matters; a free Colab runtime usually has 2 cores. Reference keys such as [HMT11] point to [`../references.md`](../references.md). The misconception checks (MC1–MC6) are in [`../exercises/misconception-checks.md`](../exercises/misconception-checks.md).

| Time | Section | Purpose |
|---|---|---|
| 0:00–0:15 | §1 Measure first | Time and memory; how to time; what "large" means on a laptop |
| 0:15–0:40 | §2 Algorithms, then vectorisation | Complexity beats micro-optimisation; vectorising trades memory for speed |
| 0:40–0:55 | §3 Compiled loops: Numba | Recursions that cannot be vectorised; compile time vs run time |
| 0:55–1:05 | Break | |
| 1:05–1:25 | §4 Parallelism | Overheads, Amdahl's law, reproducible parallel CV |
| 1:25–1:45 | §5 Data larger than memory | Parquet, DuckDB, chunks; combine sums and counts, not means |
| 1:45–1:55 | §6 Randomised linear algebra | Randomised SVD and incremental PCA: accuracy against time |
| 1:55–2:00 | §7 Lab 9 and the project | This week's work |

---

## §1 Measure first (15 min) · slides 3–5

**1.1 Why this module.** Statistical work on a laptop runs into two walls: **time** (minutes become hours as $n$ grows) and **memory** (a free Colab runtime has about 12 GB). Distributed engines such as Spark are out of scope (a course decision); most "big" data in a statistics project fits on one machine if handled well.

**1.2 How to time.** Use `time.perf_counter()`; repeat and take the fastest run (other programs only ever slow a run down); time JIT-compiled code **after** the first call; report the machine. Never compare times from different machines. For memory, the peak resident memory of a fresh process is the honest number (Lab 9's `peak_memory_mb`).

**1.3 Sizes to remember.** A float64 is 8 bytes, so 1 million values are 8 MB. The Lab 9 sales table has 12.25 million rows: 98 MB in its stored types (int16, int16, float32), 294 MB in pandas' default 64-bit types (key numbers).

> **MC1** (timing a compiled function) here.

## §2 Algorithms, then vectorisation (25 min) · slides 6–9

**2.1 Worked example: the Gini mean difference** $\mathrm{GMD} = \frac{1}{n(n-1)}\sum_i\sum_j |x_i - x_j|$, a robust spread measure [Dav68]. Three implementations (Lab 9 Part 1, $n = 2{,}000$):

| Version | Time complexity | Memory | Time (CI machine) |
|---|---|---|---|
| Double Python loop | $O(n^2)$ | $O(1)$ | about 0.6 s |
| NumPy broadcasting, $n \times n$ array | $O(n^2)$ | $O(n^2)$ | about 19 ms |
| Sorted values: $\sum_i\sum_j|x_i-x_j| = 2\sum_i (2i-n-1)x_{(i)}$ | $O(n \log n)$ | $O(n)$ | about 0.02 ms |

**2.2 The lesson.** Vectorisation moves the same $O(n^2)$ work into compiled code (about 30 times faster here) [Har20]. The sorted formula changes the **algorithm** and is about a thousand times faster again; for $n = 200{,}000$ it takes about 2 ms. Derive it on the board: $x_{(i)}$ is larger than $i - 1$ values and smaller than $n - i$.

**2.3 Vectorising costs memory.** The broadcast version needs an $n \times n$ float64 array: 3.2 GB for $n = 20{,}000$ and **320 GB** for $n = 200{,}000$. Vectorisation trades memory for speed.

> **MC2** (what makes code fast) here.

## §3 Compiled loops: Numba (15 min) · slides 10–11

**3.1 Recursions.** The EWMA of module m08, $s_t = \alpha x_t + (1-\alpha)s_{t-1}$, needs the previous value at every step: no simple array expression exists. A Python loop over 1 million values takes about 0.2 s (Lab 9 Part 2).

**3.2 Numba** compiles a Python function to machine code on its first call (`@njit`) [LPS15]: about 0.4 s of compile time, then about 2 ms per run, about 100 times faster than the loop and faster than pandas' `ewm` (about 10 ms). Use it for loops over numbers in NumPy arrays; it does not speed up pandas or scikit-learn calls. Check the result against a trusted implementation (Lab 9: equal to pandas within $10^{-9}$).

## §4 Parallelism (20 min) · slides 13–15 (slide 12: break)

**4.1 Overheads.** `joblib.Parallel` sends tasks to worker processes; each task pays a fixed cost to travel there and back. 5,000 tiny tasks (a median of 50 numbers): serial about 0.04 s, parallel about 0.3 s, **about 7 times slower**; in batches of 500, about 0.07 s (Lab 9 Part 3).

**4.2 Amdahl's law** [Amd67]. If a share $f$ of the work can run in parallel on $p$ cores, the speed-up is at most $1/((1-f) + f/p)$. With $f = 0.9$: 1.82 on 2 cores, 3.08 on 4, and never more than 10 (key numbers).

**4.3 Parallel cross-validation.** `cross_val_score(..., n_jobs=-1)` fits the folds in parallel: 5-fold CV of a 300-tree random forest on the digits took about 3.3 s serially and 2.0 s in parallel on 4 cores (speed-up about 1.6; five folds on four cores, start-up and copying the data). With fixed folds and seeds the scores are **identical** (mean 0.9766): parallelism must not change results. Do not nest parallel loops (a parallel CV of a model that is itself parallel oversubscribes the cores).

> **MC3** (parallel slowdown) and **MC5** (Amdahl) here.

## §5 Data larger than memory (20 min) · slides 16–18

**5.1 Columnar files.** Parquet stores each column compressed and separately, so a query reads only the columns it needs. The Lab 9 sales table (12.25 million rows) is 61 MB as 10 Parquet files.

**5.2 Two ways to get each store's mean** (Lab 9 Part 4), measured as the peak memory of a fresh process above an import-only baseline of about 470 MB: loading everything into pandas, about **380 MB more**; DuckDB on the files [RM19], **almost nothing more**, because it streams through the data and keeps one running sum and count per store. With 100 times the data, the pandas approach would need about 40 GB, more than a free Colab runtime.

**5.3 Chunks: combine sums and counts.** Reading in chunks works for any statistic that can be **merged**: keep per-group sums and counts (and sums of squares for variances), divide at the end. Averaging the chunk means is wrong when the chunks hold different numbers of rows: in Lab 9 the largest error was 2.73, and 110 of 500 stores were off by more than 1. (Module m10 develops this into one-pass algorithms.)

**5.4 Accumulate in float64.** Summing 10 million float32 amounts in a float32 running total loses 0.3% of the total (key numbers). Convert to float64 before summing.

> **MC4** (mean of chunk means) here.

## §6 Randomised linear algebra (10 min) · slides 19–20

**6.1 Randomised SVD** [HMT11]. To find the top $k$ singular vectors, multiply $A$ by a random $n \times (k+p)$ matrix, orthonormalise, and compute an exact SVD of the small projected matrix. **Power iterations** (`n_iter`) multiply by $AA^\top$ again to sharpen the subspace.

**6.2 Accuracy against time** (Lab 9 Part 5): a $4{,}000 \times 1{,}000$ matrix with singular values $\sigma_j = 1/\sqrt j$, $k = 10$. Error of the rank-10 reconstruction relative to the best possible (Eckart–Young, m04):

| `n_iter` | 0 | 1 | 2 | 4 |
|---|---|---|---|---|
| Error / best error | 1.1145 | 1.0045 | 1.0005 | 1.0000 |

The full SVD took about 0.6 s; the randomised versions are usually several times faster, but their times vary from run to run. How much power iterations matter depends on the spectrum: with fast geometric decay ($\sigma_j = 0.7^j$) even `n_iter = 0` is within 0.25% of optimal (key numbers).

**6.3 Incremental PCA** fits PCA one batch of rows at a time [RLLY08], so the data never need to be in memory at once: on the Lab 9 matrix, the first 10 components hold 0.3913 of the variance with full PCA and 0.3904 with incremental PCA (batches of 500 rows).

> **MC6** (randomised SVD) here.

## §7 Lab 9 and the project (5 min) · slides 21 (slide 22: references)

**Lab 9 (practice).** Five parts: three algorithms for one statistic; Numba; parallel work; data never loaded at once; randomised SVD. In the session we run through it together; each student then redoes it from a fresh copy as homework and uploads it to the practice assignment in Teams.

**Independent work this week (5 h):** redo Lab 9 (1.5 h); the reading [Har20] and the problem set (1 h); **project integration** (2.5 h): profile the slowest step of your team's pipeline. **M4** (report and repository) is due at the end of next week ([project brief](../../../course/project-brief.md)).
