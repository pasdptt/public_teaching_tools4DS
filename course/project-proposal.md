# Project M1: proposal

**ภาษาไทย:** [project-proposal.th.md](project-proposal.th.md)

**Weight:** 2% · **Due:** week 7, Wed 6 Jan 2027 (time in the Teams assignment) · **Submit:** one member uploads the team's file to the **M1** assignment in Microsoft Teams.

This page is the M1 announcement in full. The requirements come from the [project brief](project-brief.md); if the two ever disagree, the brief applies.

## What you hand in

One page (PDF or Markdown) with the seven items in the [template](#one-page-template) below. Before uploading it, go through the [checklist](#checklist).

## Step 1: choose your data

You have two options.

### Option A: pick one from this list

Every dataset below was checked on 16 Dec 2026:
* each is openly licensed (licence read on the dataset's own page);
* each downloads in Colab without a login;
* each carries a DOI to cite.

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
