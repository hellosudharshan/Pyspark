<div align="center">

# ⚡ PySpark Hands-On Workshop

**Learn Apache Spark with Python by solving story-driven data investigations.**

From your first `SparkSession` to window functions, UDFs, broadcast joins, MLlib and Structured Streaming: every concept is taught through runnable notebooks and two detective-style challenges.

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PySpark](https://img.shields.io/badge/PySpark-3.5%20%7C%204.x-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/docs/latest/api/python/)
[![Google Colab](https://img.shields.io/badge/Runs%20on-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

</div>

---

## 📌 Table of Contents

- [About](#-about)
- [What You Will Learn](#-what-you-will-learn)
- [Workshop Flow](#-workshop-flow)
- [Repository Structure](#-repository-structure)
- [Notebooks](#-notebooks)
- [Slide Decks](#-slide-decks)
- [Quick Start](#-quick-start)
- [Project Doomsday Dataset](#-project-doomsday-dataset)
- [Concept Coverage Matrix](#-concept-coverage-matrix)
- [For Instructors](#-for-instructors)
- [Author](#-author)

---

## 🎯 About

This repository contains the complete material for a hands-on **PySpark workshop**: a reference handbook, slide decks, and two gamified case studies in which learners use distributed data processing to crack a mystery.

| | |
| :--- | :--- |
| **Audience** | Students and early-career engineers who know basic Python and want to get into data engineering |
| **Format** | Short talk ➜ guided handbook ➜ live detective lab ➜ team challenge |
| **Runtime** | Google Colab, Kaggle, or any local Jupyter environment with Java 17+ |
| **Duration** | About 3–4 hours (all modules) |

---

## 🧠 What You Will Learn

- **Spark fundamentals:** `SparkSession` vs `SparkContext`, RDDs, lazy evaluation, transformations vs actions
- **DataFrames & Spark SQL:** creating DataFrames six different ways, explicit schemas, `spark.sql()` on temp views
- **Data cleaning:** null handling, text standardization, dirty join-key normalization with regex
- **Joins:** `inner`, `left`, `left_semi`, `left_anti`, multi-column joins, and **broadcast hash joins**
- **Advanced analytics:** window functions (`lag`, `row_number`, `dense_rank`), pivots, aggregations
- **UDFs:** row-wise Python UDFs and vectorized Apache Arrow `@pandas_udf`
- **Semi-structured data:** parsing nested JSON strings with `from_json` and `array_contains`
- **Data engineering patterns:** schema drift (`unionByName(allowMissingColumns=True)`), CDC deduplication, predicate pushdown
- **Storage & performance:** partitioned Parquet, partition pruning, reading `.explain()` plans
- **MLlib:** `StringIndexer`, `VectorAssembler`, `Pipeline`, logistic and linear regression, KMeans
- **Structured Streaming:** a self-contained `rate`-source stream queried live through Spark SQL

---

## 🗺️ Workshop Flow

```mermaid
flowchart LR
    A["🎤 Intro & Mindset<br/><sub>Why · What · How</sub>"] --> B["📘 Core Concepts<br/><sub>slides</sub>"]
    B --> C["📓 01 · Handbook<br/><sub>basics → advanced</sub>"]
    C --> D["🔍 02 · Happy Streets<br/><sub>guided live lab</sub>"]
    D --> E["🛡️ Road to Doomsday<br/><sub>mission briefing</sub>"]
    E --> F["⚔️ 03 · Project Doomsday<br/><sub>team challenge</sub>"]
```

---

## 📂 Repository Structure

```text
Pyspark/
├── README.md
├── requirements.txt                 # Python dependencies for local runs
├── data/
│   ├── README.md                    # Dataset dictionary and loading notes
│   └── TVA_Project_Doomsday.zip     # 7 Excel workbooks (7,000+ rows) for the challenge
├── notebooks/
│   ├── 01_PySpark_Handbook_Beginner_to_Advanced.ipynb
│   ├── 02_Happy_Streets_Instagram_Detective.ipynb
│   ├── 03_Project_Doomsday_Student_Challenge.ipynb
│   └── solutions/
│       └── 03_Project_Doomsday_Solution.ipynb
└── slides/
    ├── 01_Intro_and_Mindset.pptx
    ├── 02_PySpark_Core_Concepts_and_Workflow.pptx
    └── 03_Road_to_Doomsday_Mission_Briefing.pptx
```

---

## 📓 Notebooks

| # | Notebook | Level | What it covers | Open |
| :-: | :--- | :-: | :--- | :-: |
| 01 | **PySpark Handbook: Beginner to Advanced** | 🟢 → 🔴 | Theory plus hands-on cells across 7 modules: setup, RDDs, DataFrame creation, column ops and cleaning, joins and pivots, partitioning, window functions, UDFs, MLlib and Structured Streaming | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hellosudharshan/Pyspark/blob/main/notebooks/01_PySpark_Handbook_Beginner_to_Advanced.ipynb) |
| 02 | **Happy Streets Coimbatore: Instagram Detective** | 🟡 | A guided live lab. Ananya met "Vikram" at Happy Streets on Race Course Road; filter **500K profiles**, **1.2M story tags** and mutual-friend data to find him. Generates its own data, so no uploads are needed | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hellosudharshan/Pyspark/blob/main/notebooks/02_Happy_Streets_Instagram_Detective.ipynb) |
| 03 | **Project Doomsday: TVA Multiverse Investigation** | 🔴 | A three-stage team challenge on messy multi-sheet Excel data: locate Doom's hideout universe, find the armor-piercing weapon, and assemble a strike squad within budget | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hellosudharshan/Pyspark/blob/main/notebooks/03_Project_Doomsday_Student_Challenge.ipynb) |
| 🔐 | **Project Doomsday: Reference Solution** | 🔴 | Full worked solution with technique explanations. *Spoilers: attempt notebook 03 first!* | [View](notebooks/solutions/03_Project_Doomsday_Solution.ipynb) |

---

## 🎞️ Slide Decks

| Deck | Purpose |
| :--- | :--- |
| [`01_Intro_and_Mindset.pptx`](slides/01_Intro_and_Mindset.pptx) | Speaker introduction and the *Why → What → How* mental model that frames the session |
| [`02_PySpark_Core_Concepts_and_Workflow.pptx`](slides/02_PySpark_Core_Concepts_and_Workflow.pptx) | What PySpark is, the 6-stage workflow (Load → Clean → Transform → Analyze → …), entry points, engine modules, in-memory speed, and real-world use cases |
| [`03_Road_to_Doomsday_Mission_Briefing.pptx`](slides/03_Road_to_Doomsday_Mission_Briefing.pptx) | Story briefing for the Project Doomsday challenge: the four colliding factions and the learner's role as TVA analysts |

---

## 🚀 Quick Start

### Option A: Google Colab (recommended)

1. Click an **Open in Colab** badge above.
2. Run the first cell. It installs PySpark (`pip install pyspark`), and Colab already ships with Java.
3. **For Project Doomsday only**, pull the dataset into the Colab session:

   ```python
   !wget -q https://github.com/hellosudharshan/Pyspark/raw/main/data/TVA_Project_Doomsday.zip
   !unzip -oq TVA_Project_Doomsday.zip
   !ls *.xlsx
   ```

### Option B: Run locally

**Prerequisites:** Python 3.9+ and **Java 17** (required by Spark 4.x; Spark 3.5 also accepts Java 8/11).

```bash
git clone https://github.com/hellosudharshan/Pyspark.git
cd Pyspark

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Unzip the challenge data next to the notebooks
unzip data/TVA_Project_Doomsday.zip -d notebooks/

jupyter lab
```

> 💡 The notebooks start with `!pip install -q pyspark ...` so they are Colab-ready. That cell is harmless to re-run locally.

---

## 🗃️ Project Doomsday Dataset

`data/TVA_Project_Doomsday.zip` contains **7 Excel workbooks** of synthetic, deliberately messy data designed to exercise real-world cleaning skills:

| File | Rows | Used in |
| :--- | :-: | :--- |
| `TVA_Timeline_Logs_Sector_1.xlsx` – `Sector_4.xlsx` | 4 × 1,000 | Stage 1: hideout detection |
| `TVA_Armory_Weapons.xlsx` | 1,000 | Stage 2: weapon catalog |
| `TVA_Combat_Simulations.xlsx` | 1,000 | Stages 2 & 3: simulation trials |
| `TVA_Hero_Registry.xlsx` | 1,000 | Stage 3: squad selection |

Built-in traps include decoy worksheet tabs, schema drift between sectors, inconsistent ID formats, JSON-encoded arrays, skewed decoy traffic, and CDC-style duplicate records. See [`data/README.md`](data/README.md) for the full data dictionary.

---

## 🧩 Concept Coverage Matrix

| Concept | 01 Handbook | 02 Happy Streets | 03 Doomsday |
| :--- | :-: | :-: | :-: |
| SparkSession & lazy evaluation | ✅ | ✅ | ✅ |
| RDD API | ✅ | | |
| DataFrame creation & explicit schemas | ✅ | | |
| Null handling & text standardization | ✅ | ✅ | ✅ |
| Inner / left / multi-column joins | ✅ | ✅ | ✅ |
| `left_anti` join | ✅ | ✅ | ✅ |
| Broadcast join | | ✅ | ✅ |
| Pivot & aggregations | ✅ | | ✅ |
| Window functions (`lag`, `row_number`, `dense_rank`) | ✅ | | ✅ |
| Python UDFs | ✅ | | |
| Vectorized `@pandas_udf` | | | ✅ |
| Nested JSON (`from_json`) | | | ✅ |
| Schema drift (`unionByName`) | | | ✅ |
| CDC deduplication | | | ✅ |
| Parquet & partition pruning | ✅ | ✅ | ✅ |
| Spark SQL (`spark.sql`) | ✅ | | ✅ |
| MLlib pipelines | ✅ | | |
| Structured Streaming | ✅ | | |

---

## 👩‍🏫 For Instructors

A suggested run-of-show for a single session:

| Time | Activity | Material |
| :-: | :--- | :--- |
| 0:00 | Introduction and mindset | `slides/01` |
| 0:15 | PySpark concepts | `slides/02` |
| 0:40 | Guided walkthrough | `notebooks/01` (modules 1–5) |
| 1:40 | Live detective lab | `notebooks/02` |
| 2:20 | Mission briefing | `slides/03` |
| 2:30 | Team challenge | `notebooks/03` |
| 3:30 | Solution review | `notebooks/solutions/03` |

**Tips**
- Ask learners to run the first setup cell before the session begins, because the PySpark install takes about a minute on Colab.
- Project Doomsday ends with a six-digit **override code** built from the answers of all three stages. It's a quick way to check which teams have solved everything.
- Remove `notebooks/solutions/` from any copy you hand out if you want the challenge to stay unspoiled.

---

## 👤 Author

**Sudharshan Vijay SK**<br/>
MLOps Enthusiast · Ex-Google DSC Lead · Founder, TwoPrime Technology & The Honeybee Learning

[![GitHub](https://img.shields.io/badge/GitHub-hellosudharshan-181717?logo=github)](https://github.com/hellosudharshan)

---

<div align="center">
<sub>⭐ If this workshop helped you, consider starring the repo.</sub><br/>
<sub>Datasets are synthetic and created for teaching. Marvel characters and names are referenced for educational, non-commercial storytelling only.</sub>
</div>
