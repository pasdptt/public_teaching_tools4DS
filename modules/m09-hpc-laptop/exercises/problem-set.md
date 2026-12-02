# Problem set — module m09 (independent work)

This week's independent work is: **redo Lab 9 on your own and upload it** (about 1.5 hours), the **reading and this problem set** (about 1 hour), and **project integration** with your team (about 2.5 hours). Not graded. Items marked **[hand]** are the kind that appear on the paper final (item 6).

**P1 [hand] — Memory before you run.** (a) How much memory does an $n \times n$ float64 array need for $n = 50{,}000$? (b) A table has 30 million rows and four columns stored as float64. How large is it in memory? How large if two of the columns are stored as int16 and two as float32?

**P2 [hand] — The sorted formula.** For $x = (8, 1, 4, 3)$, compute the Gini mean difference (a) from all ordered pairs and (b) with $2\sum_i (2i - n - 1)x_{(i)} / (n(n-1))$ on the sorted values. Show that they agree.

**P3 [hand] — Amdahl's law.** 80% of an analysis can run in parallel. What is the largest speed-up on 2 cores, on 4 cores, and on unlimited cores? If the measured speed-up on 4 cores is 1.9, name two reasons why it is below the bound.

**P4 [hand] — Combine chunk summaries.** A column is read in three chunks with (count, mean, variance with divisor $n$): (100, 5.0, 4), (300, 7.0, 1), (50, 2.0, 9). (a) Compute the overall mean, and the mean of the chunk means. (b) Compute the overall variance with divisor $n$, using $\sum_c n_c\,[s_c^2 + (\bar x_c - \bar x)^2]$. (c) Why is this formula, and not an average of the chunk variances, correct?

**P5 [hand] — When does parallel CV pay?** Fitting one fold takes 0.02 s and starting the workers and sending the data costs 0.5 s in all. Is `n_jobs=-1` worth it for 5-fold CV? For 5-fold CV repeated 20 times with a model that takes 2 s per fold?

**P6 — Profile your project** *(optional, recommended)*. Time each step of your team's pipeline with `time.perf_counter` (or `%%time` in Colab). Which step takes longest? Can a better algorithm, vectorisation or DuckDB help?

**P7 — A bigger table** *(optional)*. Call `make_sales(n_files=30)` in Lab 9 and repeat the memory comparison. How do the two peak memories change?

**P8 — Reading.** Harris et al. (2020), *Array programming with NumPy* ([references](../references.md)). Which of its ideas (vectorisation, broadcasting, views without copying) did Lab 9 use?
