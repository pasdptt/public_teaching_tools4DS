# Misconception checks — module m09 (formative, in lecture)

Use these with a show of hands or a polling tool (for example a Microsoft Forms quiz in the class team). Students answer individually, discuss in pairs for one minute, then re-vote. Each item names the misconception it targets. Answers and discussion notes are kept with the instructor material.

**MC1 — Timing a compiled function** (lecture §1). A Numba function takes 0.4 s the first time it is called and 2 ms on each later call. Which number describes its speed for a long analysis that calls it many times?
A. 0.4 s, the honest first measurement · B. 2 ms, because the first call includes compiling · C. their average · D. neither: compiled code cannot be timed

**MC2 — What makes code fast** (lecture §2). The Gini mean difference takes 0.6 s with a double loop, 19 ms with NumPy broadcasting and 0.02 ms with a formula on the sorted values. The main reason the last version is fastest is:
A. it uses NumPy · B. it uses a better algorithm: $O(n \log n)$ instead of $O(n^2)$ · C. it uses less memory · D. sorting is done in parallel

**MC3 — Parallel slowdown** (lecture §4). True or false: *"Running independent tasks with `joblib.Parallel(n_jobs=-1)` is always at least as fast as a plain loop."* Explain in one sentence.

**MC4 — Combining chunks** (lecture §5). A table is read in chunks of different sizes. To get each group's mean, an analyst averages the group means of the chunks. The result is:
A. exact · B. exact only if every chunk holds the same number of rows of each group · C. always too large · D. exact if the chunks are processed in parallel

**MC5 — Amdahl's law** (lecture §4). 90% of a program's run time can be parallelised. What is the largest possible speed-up on 4 cores?
A. 4 · B. about 3.1 · C. 3.6 · D. 10

**MC6 — Randomised SVD** (lecture §6). A randomised SVD with `n_iter=0` gives a rank-10 approximation whose error is 11% above the best possible. What is the most sensible next step?
A. use the result: random methods are always approximate · B. add one or two power iterations and compare the error again · C. increase `random_state` · D. switch to a full SVD of the whole matrix in every case
