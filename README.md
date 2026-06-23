# 🔍 Case Study: The GitHub History of the Scala Language

A data analysis case study that explores the real-world development history of the Scala programming language using its GitHub commit and pull request data. Analyses contributor activity, collaboration patterns, and project evolution over time.

---

## Project Overview

Using two datasets pulled from the Scala GitHub repository, this case study investigates:

- Who are the most active contributors to Scala?
- How has contribution activity changed over time?
- Which files are most frequently changed?
- How do pull request patterns reflect project health?

---

## Key Analyses

| Analysis | Description |
|---|---|
| **Top Contributors** | Identify the most active committers by commit count |
| **Activity Over Time** | Plot commit frequency by month/year |
| **File Churn** | Find files changed most frequently across commits |
| **Pull Request Analysis** | Explore PR merge rates and contributor overlap |
| **Collaboration Network** | Who works on the same files? |

---

## Project Structure

```
scala-github-history-casestudy/
├── notebook.ipynb              # Full analysis notebook
├── datasets/
│   ├── pulls.csv               # Pull request data (author, date, etc.)
│   └── pull_files.csv          # Files changed per pull request
└── README.md
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| `Python` | Analysis scripting |
| `pandas` | Data manipulation and merging |
| `matplotlib` | Visualisation |
| `datetime` | Time-series handling |

---

## Setup & Run

```bash
pip install pandas matplotlib jupyter

jupyter notebook notebook.ipynb
```

---

## Key Questions Answered

- Who are the top 10 contributors to Scala by pull requests?
- Has Scala development activity increased or declined over the years?
- Which files are the most frequently modified (highest churn)?
- Is there overlap between contributors — who collaborates with whom?

---

## Key Concepts

- Merging DataFrames with `pandas`
- Time-series resampling and grouping
- Real-world open-source repository analysis
- Contributor and collaboration pattern mining
