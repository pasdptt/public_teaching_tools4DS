# Schedule: 12 teaching weeks + 3 adjustment weeks

**Status:** decided 9 November 2026 ([decision log](../docs/decisions.md)). This plan is used informally this term; the formal TQF3 revision is deferred.

* **Teaching weeks:** 2-hour lecture, 3-hour lab, 5 hours of independent work.
* **Lab sessions are guided run-throughs** with the lecturer; students then do the lab again on their own as homework, within the 5 hours of independent work, and submit it in Microsoft Teams (decision D26).
* **Adjustment weeks:** absorb holidays and slippage, and host the project presentations.
* **Examinations:** scheduled by the university outside the 15 weeks.
* **Week numbers are deliberately kept only in this file.** Module folders are named by topic (`m01`–`m11`), so moving a week means editing this table only.

| Week | Date | Module | Topic | Lab | Graded? | Project | Status |
|---|---|---|---|---|---|---|---|
| 1 | Wed 25 Nov 2026 | [m01-workflow-refresher](../modules/m01-workflow-refresher/) | Reproducible Colab workflow; statistical computing refresher; SQL | [Lab 1](../modules/m01-workflow-refresher/lab/lab1_workflow_refresher.ipynb) | practice (AI-audit task) | — | **Built** |
| 2 | Wed 2 Dec | [m02-evaluation-leakage](../modules/m02-evaluation-leakage/) | Evaluation and leakage | [Lab 2](../modules/m02-evaluation-leakage/lab/lab2_evaluation_leakage.ipynb) | **G1** (AI-audit task) | — | **Built** |
| 3 | Wed 9 Dec | [m03-selection-extraction](../modules/m03-selection-extraction/) | Feature selection vs feature extraction | [Lab 3](../modules/m03-selection-extraction/lab/lab3_selection_extraction.ipynb) | practice | — | **Built** |
| 4 | Wed 16 Dec | [m04-pca](../modules/m04-pca/) | PCA I: theory | [Lab 4A](../modules/m04-pca/lab/lab4a_pca_theory.ipynb) | practice | — | **Pilot built** |
| 5 | Wed 23 Dec | [m04-pca](../modules/m04-pca/) | PCA II: practice | [Lab 4B](../modules/m04-pca/lab/lab4b_pca_practice.ipynb) | **G2** | — | **Pilot built** |
| 6 | Wed 30 Dec | [m05-lda-ica](../modules/m05-lda-ica/) | LDA and ICA | [Lab 5](../modules/m05-lda-ica/lab/lab5_lda_ica.ipynb) | **G3** | — | **Built** |
| 7 | Wed 6 Jan 2027 | [m06-nonlinear-representations](../modules/m06-nonlinear-representations/) | Nonlinear and learned representations (bounded) | [Lab 6](../modules/m06-nonlinear-representations/lab/lab6_nonlinear_representations.ipynb) | practice (AI-audit task) | **M1** proposal | **Built** |
| — | **11–17 Jan 2027** | — | **Midterm examination**: covers weeks 1–6 (may be adjusted) | — | 20% | — | — |
| 8 | Wed 20 Jan | [m07-networks](../modules/m07-networks/) | Network analysis I | [Lab 7A](../modules/m07-networks/lab/lab7a_graphs_paths.ipynb) | practice | — | **Built** |
| 9 | Wed 27 Jan | [m07-networks](../modules/m07-networks/) | Network analysis II | [Lab 7B](../modules/m07-networks/lab/lab7b_centrality_communities.ipynb) | **G4** | **M2** data audit and baseline | **Built** |
| 10 | Wed 3 Feb | [m08-smoothing-temporal](../modules/m08-smoothing-temporal/) | Smoothing, aggregation and temporal evaluation | [Lab 8](../modules/m08-smoothing-temporal/lab/lab8_smoothing_temporal.ipynb) | **G5** (AI-audit task) | **M3** method comparison | **Built** |
| 11 | Wed 10 Feb | [m09-hpc-laptop](../modules/m09-hpc-laptop/) | High-performance computing on a laptop | [Lab 9](../modules/m09-hpc-laptop/lab/lab9_hpc_laptop.ipynb) | practice | — | **Built** |
| 12 | Wed 17 Feb | [m10-streaming](../modules/m10-streaming/) | Streaming algorithms | Lab 10 | **G6** | **M4** report and repository (end of week) | Planned |
| A1 | Wed 24 Feb | — | Adjustment: holiday or catch-up (place where the calendar needs it) | — | — | — | — |
| A2 | Wed 3 Mar | [m11-project-presentations](../modules/m11-project-presentations/) | **Project presentations**: up to 20 teams × 15 min | — | — | **M5** presentation and Q&A | Planned |
| A3 | Wed 10 Mar | — | Adjustment: catch-up, synthesis and final-examination review | — | — | — | — |
| — | **15–28 Mar 2027** | — | **Final examination** (cumulative; includes week 7 onwards) | — | 35% | — | — |

**Hours check:**
* 12 teaching weeks × 5 h = 60 contact hours.
* Adding the presentation week (5 h) and the two remaining adjustment weeks used for catch-up and review (10 h) gives the TQF3's 75 contact hours (30 lecture + 45 practice).
* Independent study stays at 5 h per week.

**Calendar dates** come from the KMUTNB academic calendar for semester 2/2569 (undergraduate and graduate, all faculties except the International College and TGGS; revision 1 of 12 October 2026). Class meets on **Wednesdays**.

| Date | University calendar (semester 2/2569) | What it means for this course |
|---|---|---|
| Mon 23 Nov 2026 | Semester opens; classes begin | Week 1 on Wed 25 Nov |
| Mon 14 Dec | Last day to add or change sections | — |
| Mon 11 – Sun 17 Jan 2027 | **Midterm examination period** | No class on Wed 13 Jan; the midterm (weeks 1–6) is in this period |
| Wed 3 Feb | Last day to announce midterm results | Midterm marks due |
| Mon 8 Feb | Last day to withdraw from a course | Where possible, return marks for G1–G3, M1, M2 and the midterm before this date, so students can decide |
| Tue 16 Feb – Sun 28 Mar | Students evaluate instructors | — |
| Fri 19 Feb | University founding day | Not a Wednesday |
| Sun 14 Mar | **Last day of classes** | A3 (Wed 10 Mar) is the last session |
| Mon 15 – Sun 28 Mar | **Final examination period** | Final examination |
| Mon 5 Apr | Last day to submit grades | — |

**Not in the university calendar:** national public holidays and any special closures between the New Year holidays. No Wednesday between 25 Nov and 10 Mar is a fixed-date national holiday, but the lecturer should check the government's announced special holidays (for example around 31 Dec–1 Jan) and Makha Bucha Day 2027. If a Wednesday is lost, use adjustment week A1 (Wed 24 Feb) and move the later weeks back by one.

**Project milestone due dates** (end of the week named in the project brief, unless the lecturer sets otherwise in Teams): M1 week 7 (Wed 6 Jan; moved from week 3 on 16 Dec 2026); M2 week 9 (Wed 27 Jan; moved from week 6 on 16 Dec 2026); M3 week 10 (3 Feb); M4 end of week 12 (17 Feb); M5 presentations A2 (3 Mar).
