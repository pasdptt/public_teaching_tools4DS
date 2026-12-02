# References — module m09

Each entry was checked against its Crossref DOI record (`api.crossref.org/works/<DOI>`): authors, year, title, venue, volume, issue and pages, on 2 December 2026. (Crossref's record of LPS15 gives only "Numba" as the title, and AMD67 gives only the first page; the entries below give the published title and pages.)

## Core reading (assigned)

| Key | Reference | DOI |
|---|---|---|
| Har20 | Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., et al. (2020). Array programming with NumPy. *Nature*, 585(7825), 357–362. | [10.1038/s41586-020-2649-2](https://doi.org/10.1038/s41586-020-2649-2) |

## Cited in the lecture outline

| Key | Reference | DOI |
|---|---|---|
| HMT11 | Halko, N., Martinsson, P. G., & Tropp, J. A. (2011). Finding structure with randomness: probabilistic algorithms for constructing approximate matrix decompositions. *SIAM Review*, 53(2), 217–288. | [10.1137/090771806](https://doi.org/10.1137/090771806) |
| LPS15 | Lam, S. K., Pitrou, A., & Seibert, S. (2015). Numba: a LLVM-based Python JIT compiler. In *Proceedings of the Second Workshop on the LLVM Compiler Infrastructure in HPC* (LLVM '15), 1–6. | [10.1145/2833157.2833162](https://doi.org/10.1145/2833157.2833162) |
| RM19 | Raasveldt, M., & Mühleisen, H. (2019). DuckDB: an embeddable analytical database. In *Proceedings of the 2019 International Conference on Management of Data* (SIGMOD '19), 1981–1984. | [10.1145/3299869.3320212](https://doi.org/10.1145/3299869.3320212) |
| Amd67 | Amdahl, G. M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. In *Proceedings of the AFIPS Spring Joint Computer Conference* (AFIPS '67), 483–485. | [10.1145/1465482.1465560](https://doi.org/10.1145/1465482.1465560) |
| Dav68 | David, H. A. (1968). Miscellanea: Gini's mean difference rediscovered. *Biometrika*, 55(3), 573–575. | [10.1093/biomet/55.3.573](https://doi.org/10.1093/biomet/55.3.573) |
| RLLY08 | Ross, D. A., Lim, J., Lin, R.-S., & Yang, M.-H. (2008). Incremental learning for robust visual tracking. *International Journal of Computer Vision*, 77(1–3), 125–141. (The algorithm behind scikit-learn's `IncrementalPCA`.) | [10.1007/s11263-007-0075-7](https://doi.org/10.1007/s11263-007-0075-7) |

## Data

| Dataset | Source and licence |
|---|---|
| Synthetic sales table (Lab 9 Part 4) | Generated in the notebook from the course seed; no licence needed |
| Synthetic low-rank matrix (Lab 9 Part 5) | Generated in the notebook from the course seed |
| Digits (registry `digits`) | Alpaydin, E., & Kaynak, C. (1998), UCI Machine Learning Repository, doi:10.24432/C50P49, CC BY 4.0 |

## Software documentation (no DOI)

* Numba: <https://numba.readthedocs.io/> (`@njit`, compilation on the first call).
* joblib: <https://joblib.readthedocs.io/> (`Parallel`, `delayed`, `batch_size`).
* Apache Parquet and pyarrow: <https://arrow.apache.org/docs/python/parquet.html> (`ParquetFile.iter_batches`).
* DuckDB Python API: <https://duckdb.org/docs/api/python/overview>.
* scikit-learn: `sklearn.utils.extmath.randomized_svd` and `sklearn.decomposition.IncrementalPCA`.
