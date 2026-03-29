# 🛌 Sleep Health and Lifestyle Analysis

A Python-based exploratory data analysis (EDA) project that investigates the relationships between sleep patterns, lifestyle factors, and health indicators across a diverse sample of 374 individuals.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Analysis Walkthrough](#analysis-walkthrough)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Limitations & Notes](#limitations--notes)

---

## Project Overview

This project explores how daily lifestyle habits — such as occupation, physical activity, stress levels, and BMI — correlate with sleep quality and the prevalence of sleep disorders. The analysis is implemented entirely in a Jupyter Notebook (`Lifestyle_and_Health.ipynb`) and follows a structured 22-step pipeline from raw data loading through to a multi-chart summary dashboard.

**Goals:**
- Understand sleep duration patterns across age groups, genders, and occupations
- Identify which groups are most at risk for sleep disorders (Insomnia / Sleep Apnea)
- Explore the link between stress, heart rate, BMI, and sleep health

---

## Dataset

**File:** `health_and_lifestyle.csv`  
**Rows:** 374  
**Columns:** 13

| Column | Type | Description |
|---|---|---|
| `Person ID` | int | Unique participant identifier |
| `Gender` | str | Male / Female |
| `Age` | int | Age in years (range: 27–59) |
| `Occupation` | str | One of 11 occupation categories |
| `Sleep Duration` | float | Hours of sleep per night (range: 5.8–8.5) |
| `Quality of Sleep` | int | Self-rated sleep quality (scale 1–10) |
| `Physical Activity Level` | int | Activity level score |
| `Stress Level` | int | Self-reported stress level |
| `BMI Category` | str | Normal / Normal Weight / Overweight / Obese |
| `Blood Pressure` | str | Systolic/Diastolic reading as string |
| `Heart Rate` | int | Resting heart rate (bpm) |
| `Daily Steps` | int | Steps per day (range: 3,000–10,000) |
| `Sleep Disorder` | str | None (NaN) / Sleep Apnea / Insomnia |

### Dataset Highlights

- **219 participants** (58.6%) report no sleep disorder
- **78** have Sleep Apnea, **77** have Insomnia
- The most represented occupations are Nurse (73), Doctor (71), and Engineer (63)
- Missing values exist **only** in the `Sleep Disorder` column — treated as "No Disorder" in the raw data, then removed after `dropna()` for disorder-specific analysis

---

## Project Structure

```
├── health_and_lifestyle.csv       # Source dataset
├── Lifestyle_and_Health.ipynb     # Main analysis notebook (57 cells)
└── README.md                      # This file
```

---

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib

---

## Installation

```bash
# Clone or download this repository, then install dependencies:
pip install pandas numpy matplotlib

# Launch the notebook:
jupyter notebook Lifestyle_and_Health.ipynb
```

---

## Analysis Walkthrough

The notebook is structured as a 22-step pipeline:

| Step | Description |
|---|---|
| 1 | Import libraries: `pandas`, `numpy`, `matplotlib` |
| 2 | Load dataset from `health_and_lifestyle.csv` |
| 3 | Preview top rows with `head()` |
| 4 | Check dataset shape: **374 rows × 13 columns** |
| 5 | Inspect column types and non-null counts via `info()` |
| 6 | Count missing values — only `Sleep Disorder` has 219 NaNs |
| 7 | Drop rows with missing values using `dropna()` → 155 rows retained for disorder analysis |
| 8 | Confirm no irrelevant columns; all 13 retained |
| 9 | Compute descriptive statistics (`describe()`) |
| 10 | Calculate mean sleep duration across all participants |
| 11 | Identify **short sleepers** (< 6 hours) |
| 12 | Identify **long sleepers** (> 8 hours) |
| 13 | Count participants per Sleep Disorder category |
| 14 | Group average sleep duration by `Occupation` |
| 15 | Engineer age groups: **Young** (≤30), **Mid** (31–45), **Senior** (>45) |
| 16 | Compare average sleep duration across age groups |
| 17 | Compare average stress level by Sleep Disorder status |
| 18 | Pie chart — Sleep Disorder distribution |
| 19 | Bar chart — Average sleep duration by Occupation |
| 20 | Bar chart — Stress level by Age Group |
| 21 | Summarise key analytical insights |
| 22 | Multi-chart dashboard (1×2, 1×3, and 3×3 subplot layouts) |

---

## Key Findings

- **Average sleep duration** is approximately **7 hours** across the full sample.
- Individuals diagnosed with a sleep disorder show **higher average stress levels** compared to those without.
- **Occupation influences sleep duration** — certain professions cluster at lower or higher sleep hours, reflecting workload and lifestyle differences.
- **Senior participants** (age > 45) show a different sleep pattern from younger groups, with stress levels varying meaningfully across age brackets.
- **Heart rate** differs between participants with Sleep Apnea, Insomnia, and no disorder, suggesting physiological correlates beyond self-reported symptoms.
- The dataset contains a mix of **BMI categories** (Normal, Overweight, Obese, Normal Weight), and their distribution is visualised in a dedicated pie chart.
- **Gender differences** in average sleep duration are present but modest.

---

## Visualizations

The notebook produces the following charts using `matplotlib`:

| Chart | Type | What It Shows |
|---|---|---|
| Sleep Disorder Distribution | Pie | Proportion of Sleep Apnea vs Insomnia (post-dropna) |
| Sleep Duration by Occupation | Bar | Average nightly hours per occupation group |
| Stress Level by Age Group | Bar | How stress varies across Young / Mid / Senior segments |
| Sleep Duration by Gender | Bar | Male vs Female average sleep duration |
| Stress Level by Occupation | Bar | Which jobs carry the highest average stress |
| Heart Rate by Sleep Disorder | Bar | Resting BPM comparison across disorder types |
| BMI Category Distribution | Pie | Share of Normal / Overweight / Obese participants |
| Combined Dashboard (1×2) | Subplots | Disorder pie + Occupation sleep bar side-by-side |
| Combined Dashboard (1×3) | Subplots | Gender sleep + Occupation stress + a third metric |
| Full Dashboard (3×3) | Subplots | Nine-panel summary of all major lifestyle-sleep metrics |

All charts use a consistent soft green/pink palette (`#A8DF8E`, `#FFAAB8`, and related tones) for visual coherence.

---

## Limitations & Notes

- **`dropna()` removes 219 rows** — all participants without a recorded Sleep Disorder. Analyses that use the full 374-row dataset (e.g., mean sleep, occupation groupby) are unaffected, but disorder-specific charts reflect only the 155 remaining rows.
- The `BMI Category` column contains two overlapping labels (`"Normal"` and `"Normal Weight"`), which should be standardised before any BMI-specific modelling.
- `Blood Pressure` is stored as a string (e.g., `"120/80"`) and would need to be split into numeric systolic/diastolic columns for quantitative analysis.
- The dataset is relatively small (374 rows) and occupationally skewed (Nurses and Doctors account for ~39% of records), so findings should be interpreted as descriptive rather than inferential.
- No statistical significance testing is performed — all conclusions are based on visual and summary-statistic inspection.

---

Python project — Sleep Health and Lifestyle Analysis  
Built with pandas · numpy · matplotlib
