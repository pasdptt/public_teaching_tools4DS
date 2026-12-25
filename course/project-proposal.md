# Project M1: proposal

**ภาษาไทย:** [project-proposal.th.md](project-proposal.th.md)

**Weight:** 2% · **Due:** week 7, Wed 6 Jan 2027 (time in the Teams assignment) · **Submit:** one member uploads the team's file to the **M1** assignment in Microsoft Teams.

This page is the M1 announcement in full. The requirements come from the [project brief](project-brief.md); if the two ever disagree, the brief applies.

## What you hand in

One page (PDF or Markdown) with the seven items in the [template](#one-page-template) below. Before uploading it, go through the [checklist](#checklist).

## Step 1: choose your data

You have two options.

**One team per dataset.** No two teams may use the same dataset, whether it comes from the list or you find it yourselves. First come, first served: the team that registers a dataset first keeps it. Check that yours is still free before you start, and have a second choice ready.

### Option A: pick one from this list

The list has 22 datasets. The first 12 were checked on 16 Dec 2026 and the last 10 on 23 Dec 2026:
* each is openly licensed (licence read on the dataset's own page);
* each downloads in Colab without a login;
* each UCI dataset carries a DOI to cite; for nycflights13, cite the package and its version.

Every project needs **one dimension-reduction or feature method** and **one of network / smoothing / HPC / streaming** ([brief](project-brief.md#goal)). The two "angle" columns are suggestions, not the only possibilities.

| Dataset (source) | Size | Licence | Dimension-reduction or feature angle | Second method family | Leakage to watch |
|---|---|---|---|---|---|
| [Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality) (UCI 360, DOI 10.24432/C59K5F) | 9,358 hourly rows, 15 columns | CC BY 4.0 | Sensor responses vs reference gases: PCA or selection | Smoothing, temporal evaluation | Time order; −200 is the missing-value code; the page restricts use to non-commercial research. *Used in a lab: your question must go beyond it.* |
| [Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) (UCI 275, DOI 10.24432/C5W894) | 17,389 hourly rows | CC BY 4.0 | Weather and calendar features: selection | Smoothing and aggregation (hour → day) | Time order; `casual` + `registered` = `cnt`, so they leak the target |
| [Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume) (UCI 492, DOI 10.24432/C5X60B) | 48,204 hourly rows, 2012–2018 | CC BY 4.0 | Weather and holiday features: selection | Smoothing, temporal evaluation | Time order; 7,629 duplicated timestamps and missing hours |
| [Appliances Energy Prediction](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction) (UCI 374, DOI 10.24432/C5VC8G) | 19,735 rows, 28 columns | CC BY 4.0 | Many correlated room sensors: PCA or selection | Smoothing, temporal evaluation | Time order |
| [Beijing Multi-Site Air Quality](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) (UCI 501, DOI 10.24432/C5RK5G) | 420,768 hourly rows, 12 sites, 2013–2017 | CC BY 4.0 | Pollutant and weather variables: PCA | Smoothing; a network of sites; HPC (size) | Time order; sites (groups); missing values are NA |
| [nycflights13](https://github.com/tidyverse/nycflights13) (flights, airports) | about 337,000 flights from New York in 2013 | CC0 | Delay predictors: selection | Network of airports; aggregation | Time order; *used in a lab: your question must go beyond it.* |
| [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI 502, DOI 10.24432/C5CG6D) | 1,067,371 transactions, 2009–2011 | CC BY 4.0 | Customer or product profiles: PCA | Customer–product network; HPC or streaming (size) | Customers repeat (groups); time order; returns and cancellations |
| [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) (UCI 235, DOI 10.24432/C58K54) | 2,075,259 one-minute rows, 2006–2010 | CC BY 4.0 | Daily load profiles: PCA | HPC or streaming (size); smoothing | Time order; about 1.25% missing rows |
| [ElectricityLoadDiagrams 2011–2014](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014) (UCI 321, DOI 10.24432/C58C86) | 370 clients, 15-minute readings | CC BY 4.0 | Client load profiles: PCA, clustering | Smoothing and aggregation; HPC (size) | Time order; clients created after 2011 show zeros, not real consumption |
| [Human Activity Recognition Using Smartphones](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) (UCI 240, DOI 10.24432/C54S4K) | 10,299 windows, 561 features, 30 subjects | CC BY 4.0 | 561 features: PCA, LDA, selection | Smoothing of the signals; HPC | Subjects (split by subject, not by row) |
| [Gas Sensor Array Drift](https://archive.ics.uci.edu/dataset/270/gas+sensor+array+drift+dataset+at+different+concentrations) (UCI 270, DOI 10.24432/C5MK6M) | 13,910 measurements, 128 features, 36 months in 10 batches | CC BY 4.0 | 16 sensors × 8 features: PCA, LDA | Streaming: does the model drift across batches? | Batches are ordered in time; the page restricts use to non-commercial research and asks you to cite two papers |
| [Covertype](https://archive.ics.uci.edu/dataset/31/covertype) (UCI 31, DOI 10.24432/C50K5N) | 581,012 rows, 54 columns | CC BY 4.0 | Many binary soil-type columns: selection | HPC (size) | Wilderness areas (groups) |
| [Facebook Large Page-Page Network](https://archive.ics.uci.edu/dataset/527/facebook+large+page+page+network) (UCI 527, DOI 10.24432/C50900) | 22,470 pages, 171,002 links; 4,714 description words as features | CC BY 4.0 | Words in page descriptions: truncated SVD, selection | Network analysis: centrality, communities, page-type prediction | Links join training and test pages (graph); 179 self-links. Analyse the pages, not the individual politicians |
| [Hungarian Chickenpox Cases](https://archive.ics.uci.edu/dataset/580/hungarian+chickenpox+cases) (UCI 580, DOI 10.24432/C5103B) | 522 weeks × 20 counties, 2005–2014, plus a county-neighbour file | CC BY 4.0 | County series: PCA; lagged features: selection | Network of neighbouring counties; smoothing | Time order; neighbouring counties move together; the neighbour file lists each county as its own neighbour. Small: keep the methods simple |
| [PEMS-SF](https://archive.ics.uci.edu/dataset/204/pems+sf) (UCI 204, DOI 10.24432/C52G70) | 440 days × 963 road sensors × 144 ten-minute readings, 2008–2009 | CC BY 4.0 | 138,672 values per day: PCA, LDA | Smoothing and aggregation; network of correlated sensors; HPC (size) | Days are supplied in shuffled order (the `randperm` file restores it); far more variables than days. The text files need your own loading code |
| [Traffic Flow Forecasting](https://archive.ics.uci.edu/dataset/608/traffic+flow+forecasting) (UCI 608, DOI 10.24432/C57897) | 36 road sensors, 2,101 fifteen-minute steps, 48 columns per sensor | CC BY 4.0 | Lagged volumes, calendar and road features: selection, PCA | Road network of the 36 sensors (adjacency matrix with 43 links) | Time order; consecutive rows share 9 of their 10 lagged values; sensors (groups). MATLAB file: load it with `scipy.io.loadmat` |
| [Year Prediction MSD](https://archive.ics.uci.edu/dataset/203/yearpredictionmsd) (UCI 203, DOI 10.24432/C50K61) | 515,345 songs, 90 audio features (211 MB download) | CC BY 4.0 | 90 timbre features: PCA, selection | HPC (size) | Artists (groups): keep the supplied split, first 463,715 rows for training and last 51,630 for testing; 60% of songs are from 2000 or later |
| [MetroPT-3](https://archive.ics.uci.edu/dataset/791/metropt+3+dataset) (UCI 791, DOI 10.24432/C5VW3R) | 1,516,948 readings about 10 seconds apart, 15 sensors, Feb–Sep 2020 (218 MB download) | CC BY 4.0 | 15 correlated compressor sensors: PCA | Streaming anomaly detection; smoothing; HPC (size) | Time order; no label column: the page lists only four failure periods, so rows inside one failure are not independent; 331 gaps longer than a minute |
| [Gas Turbine CO and NOx Emission](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set) (UCI 551, DOI 10.24432/C5WC95) | 36,733 hourly rows, 11 variables, 2011–2015 (one file per year) | CC BY 4.0 | Strongly correlated turbine sensors: PCA, selection | Streaming: does the model drift from year to year?; smoothing | Rows are in time order but carry no dates; the page asks you to train on 2011–2013 and test on 2014–2015; NOx and CO are both targets, so do not predict one from the other without saying so |
| [Power Consumption of Tetouan City](https://archive.ics.uci.edu/dataset/849/power+consumption+of+tetouan+city) (UCI 849, DOI 10.24432/C5B034) | 52,416 ten-minute rows, 3 city zones, 2017 | CC BY 4.0 | Daily load profiles (144 readings a day): PCA | Smoothing and aggregation (10 minutes → hour → day) | Time order; the three zones move together, so one zone's reading at the same moment leaks another's; one year only, so no repeated season |
| [Online News Popularity](https://archive.ics.uci.edu/dataset/332/online+news+popularity) (UCI 332, DOI 10.24432/C5NS3V) | 39,644 articles, 58 features, 2013–2014 | CC BY 4.0 | 58 text and keyword features: selection, PCA | Streaming (articles in order of publication); smoothing of popularity over time | Time order; `url` and `timedelta` are not predictors; 1,181 articles have a recorded length of 0 words; shares are very skewed (median 1,400, maximum 843,300) |
| [Condition Monitoring of Hydraulic Systems](https://archive.ics.uci.edu/dataset/447/condition+monitoring+of+hydraulic+systems) (UCI 447, DOI 10.24432/C5CW21) | 2,205 sixty-second cycles, 17 sensors, 43,680 readings per cycle | CC BY 4.0 | 43,680 readings per cycle: PCA, LDA, selection | Smoothing and aggregation of 100 Hz signals; HPC | Neighbouring cycles share the same machine condition (only 193 changes in 2,205 cycles): split by blocks of cycles, not by row |

Cite a UCI dataset with its creators, its title, "UCI Machine Learning Repository" and its DOI, as shown on its page under "Cite".

### Option B: find your own

You may use any dataset that meets the [data requirements](project-brief.md#data-requirements). It must:

1. be **openly licensed**, or come with written permission; name the licence and give its link;
2. contain **no personal or sensitive data**, unless it is anonymised and the lecturer approves;
3. load in Colab **without a login**, from a public URL or from a file you are allowed to share; Kaggle-only or login-only data needs the lecturer's approval first;
4. be large and rich enough for **both method families**: for example, enough variables for dimension reduction, plus time, a network or enough rows for HPC or streaming;
5. fit in **free Colab** (no paid tier, no GPU).

**Places to look:** the [UCI Machine Learning Repository](https://archive.ics.uci.edu/), [OpenML](https://www.openml.org/) and Thai government open data ([data.go.th](https://data.go.th/)). Every site lists the licence on each dataset's own page, and the licence differs from dataset to dataset, so check it there.

## Step 2: set up the team

| Rule | Detail |
|---|---|
| Size | 5–6 members; at most 20 teams in the class |
| Member numbers | List members as 1, 2, … in the proposal. The numbers stay fixed all term and are used in the [peer-assessment form](peer-assessment.md). |
| Submitting | One member uploads for the team |
| Roles | Name one responsible person for each role below |

| Role | Responsible for |
|---|---|
| Data steward | Source, licence, data audit, the loading code and its checksums |
| Evaluation lead | Splits, baselines, leakage checks, uncertainty |
| Methods lead (one or two people) | Dimension-reduction or feature methods; the second method family |
| Reproducibility lead | Seeds, environment, restart-and-run-all, the README rerun instructions |
| Report editor | Report, figures, AI-use log consolidation |

* With 5 members, each role has one person. With 6 members, the methods lead is two people, one for each method family.
* **Roles rotate at least once, at M3.**
* At the presentation, the examiner picks **two members at random** to explain code; every member must be able to explain any cell.

## One-page template

```
Project proposal (M1): <title>
Team: <team number or name>

1. Members and roles
   1. <name>  <student ID>  role: <role>
   2. ...
2. Question: <one sentence; what will you predict, explain or compare?>
3. Data: <title>, <source URL>, licence: <licence + link>, citation: <creators, year, title, DOI>
4. Unit of analysis: <what is one row?> | "New data" means: <future dates? new customers? new subjects?>
5. Methods: dimension-reduction or feature method: <...>; second family (network / smoothing / HPC / streaming): <...>
6. Evaluation: baseline: <...>; split: <random / by time / by group, and why>; metric: <...>
7. "The method helped" if: <one measurable sentence, e.g. "PCA(10) is within 0.01 accuracy of all 561 features in subject-grouped CV">
```

## Checklist

**Team**
- [ ] 5–6 members; member numbers 1, 2, … fixed
- [ ] Each role has a named person (methods lead may be two people)
- [ ] Agreed channel and meeting time; agreed who uploads
- [ ] A shared folder with the [M4 layout](project-brief.md#required-repository-layout-for-m4) started: `README.md`, `notebooks/`, `ai-use.md`

**Data**
- [ ] No other team has this dataset, and it is registered to our team
- [ ] Source URL that opens without a login
- [ ] Licence named and linked; citation with DOI or URL
- [ ] One person has loaded it in a fresh Colab session and noted the row and column counts
- [ ] No personal or sensitive data (or anonymised, with lecturer approval)

**Question and plan**
- [ ] One-sentence question; unit of analysis; what "new data" means
- [ ] One dimension-reduction or feature method **and** one of network / smoothing / HPC / streaming
- [ ] A baseline and a split that respects time or groups
- [ ] One measurable sentence for "the method helped"

**Hand-in**
- [ ] One page, PDF or Markdown
- [ ] Uploaded by one member to the M1 assignment in Teams

## รายการตรวจสอบ (ภาษาไทย)

**ทีม**
- [ ] สมาชิก 5–6 คน กำหนดหมายเลขสมาชิก 1, 2, … และใช้หมายเลขเดิมตลอดภาคการศึกษา
- [ ] ทุกบทบาทมีผู้รับผิดชอบที่ระบุชื่อ (บทบาท methods lead มีได้สองคน)
- [ ] ตกลงช่องทางสื่อสาร เวลานัดประชุม และผู้ส่งงานของทีม
- [ ] สร้างโฟลเดอร์ร่วมตามโครงสร้าง M4 ไว้แล้ว: `README.md`, `notebooks/`, `ai-use.md`

**ข้อมูล**
- [ ] ไม่มีทีมอื่นใช้ชุดข้อมูลนี้ และลงทะเบียนชุดข้อมูลในชื่อทีมแล้ว
- [ ] มี URL ของแหล่งข้อมูลที่เปิดได้โดยไม่ต้องล็อกอิน
- [ ] ระบุสัญญาอนุญาต (licence) พร้อมลิงก์ และการอ้างอิงที่มี DOI หรือ URL
- [ ] สมาชิกอย่างน้อยหนึ่งคนโหลดข้อมูลใน Colab session ใหม่ได้แล้ว และจดจำนวนแถวและคอลัมน์ไว้
- [ ] ไม่มีข้อมูลส่วนบุคคลหรือข้อมูลอ่อนไหว (หรือทำให้เป็นข้อมูลนิรนามแล้วและอาจารย์อนุมัติ)

**คำถามและแผน**
- [ ] คำถามหนึ่งประโยค หน่วยการวิเคราะห์ และความหมายของ "ข้อมูลใหม่"
- [ ] วิธีลดมิติหรือวิธีด้านตัวแปรหนึ่งวิธี **และ** อีกหนึ่งวิธีจากกลุ่ม network / smoothing / HPC / streaming
- [ ] มี baseline และวิธีแบ่งข้อมูลที่คำนึงถึงลำดับเวลาหรือกลุ่ม
- [ ] เกณฑ์ที่วัดได้หนึ่งประโยคว่า "วิธีนี้ช่วยได้" หมายถึงอะไร

**การส่งงาน**
- [ ] หนึ่งหน้า เป็นไฟล์ PDF หรือ Markdown
- [ ] สมาชิกหนึ่งคนอัปโหลดในงาน M1 ใน Microsoft Teams
