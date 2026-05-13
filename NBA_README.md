# 🏀 NBA Player Performance Analytics — Multivariate Statistics

> A from-scratch multivariate statistical analysis of NBA player performance across 27 seasons (1996–97 to 2022–23), combining classical multivariate methods with business-driven sports analytics.

---

## 📌 Project Overview

This project applies multivariate statistical analysis to a dataset of NBA player-season records to answer real front-office business questions: Does the draft work? What does the league-wide performance profile actually look like? Which players are statistical anomalies — and should we remove them?

Every statistical method in this project is **implemented from scratch** using NumPy and SciPy — no black-box libraries. The goal is full mathematical transparency alongside business interpretation.

---

## 👥 Team

| No. | Name | ID |
|-----|------|----|
| 1 | Rania Elsayed Mahmoud | 23010092 |
| 2 | Muhannad Mustafa | 23011571 |
| 3 | Abdelrhman Khaled Mohammed | 23011315 |
| 4 | Sherry Rafiq Shokry | 23011302 |
| 5 | Salsabil Waleed Mohammed | 23010151 |

---

## 📂 Dataset

**Source:** [NBA Players Dataset — Kaggle](https://www.kaggle.com/datasets/justinas/nba-players-data)

- **Seasons covered:** 1996–97 to 2022–23
- **Total observations:** ~10,720 player-seasons (after filtering for ≥ 20 games played)
- **Structure:** Each row = one player in one season (same player appears multiple times)

### Key Variables

| Category | Variables |
|----------|-----------|
| Performance KPIs | `pts`, `reb`, `ast`, `net_rating`, `usg_pct`, `ts_pct` |
| Physical | `height`, `weight`, `age` |
| Draft Info | `draft_round`, `draft_number`, `draft_year` |
| Identity | `player_name`, `team_abbreviation`, `college`, `country` |

---

## 📐 Analysis Sections

### Section 1 — Data Profiling & Discovery
- Dataset structure, variable types, and missing value audit
- Selection of 6 response KPIs: Points, Rebounds, Assists, Net Rating, Usage Rate, True Shooting %
- Construction of the n × p analysis matrix

---

### Section 2 — Descriptive Statistics & Normality Assessment
- Univariate descriptive statistics (mean, variance, skewness, kurtosis)
- Normality checks via skewness/kurtosis benchmarks
- **Mardia's Multivariate Normality Test** — implemented from scratch using the log-determinant formula for skewness (b₁ₚ) and kurtosis (b₂ₚ) statistics
- CLT justification for proceeding with non-normal data at n = 10,720
- Pairplot analysis of joint KPI relationships

---

### Section 3 — Mean Vector, Covariance & Correlation Structure
- **Mean vector** computed and verified against pandas
- **Sample covariance matrix S** built from scratch: `S = (1/(n-1)) · Σ(xᵢ - x̄)(xᵢ - x̄)ᵀ`
- **Sample correlation matrix R** derived from S with full heatmap visualization
- Business interpretation of variance, covariance, and correlation across all 6 KPI pairs

---

### Section 4 — Multivariate Outlier Detection (Mahalanobis Distance)

> *"Can we trust this data before making decisions?"*

- **Mahalanobis Distance D²** computed from scratch for all 10,720 observations
- Chi-squared threshold: χ²(p=6, α=0.001) = 22.46
- **172 outliers flagged (1.60%)** — identified as elite superstars (Rodman, Westbrook, Rondo), not data errors
- Sensitivity analysis: removing outliers shifts the mean by < 2% on any KPI
- **Decision: RETAIN ALL OUTLIERS** — superstars are the most valuable data points in sports analytics

**Visualizations:** D² distribution vs theoretical χ², Chi-Square Q-Q plot, Mahalanobis index plot

---

### Section 5 — Benchmark Alignment (Hotelling's T² One-Sample Test)

> *"Does the league's average performance match our organizational benchmark for a Standard Contributor?"*

- Benchmark vector μ₀ defined as a fixed organizational target: [9.0 pts, 4.0 reb, 2.0 ast, 0.0 net rating, 19% usage, 53% TS%]
- **T² statistic computed from scratch:** `T² = n · (x̄ - μ₀)ᵀ · S⁻¹ · (x̄ - μ₀)`
- F-statistic conversion and p-value via SciPy F-distribution
- **Critical note on large-n p-values:** With n = 10,720, any fixed benchmark will always be rejected. Interpretation pivots to **effect size (η²)** and **per-KPI standardized deviations (Cohen's d)**
- η² and per-KPI practical significance table replacing p-value reliance

---

### Section 6 — Hotelling T² Two Independent Groups (Drafted vs Undrafted)

> *"Does the NBA Draft actually identify better players — or is it just a selection ritual?"*

**This section was implemented by Sherry Rafiq Shokry.**

#### Business Context
Every player in both groups is a fully employed NBA player. The comparison is not NBA players vs. failed prospects — it is two groups of equally employed players who entered the league through different doors.

#### Methodology
- Groups split using `draft_round` column: Drafted (n₁ = 9,183) vs Undrafted (n₂ = 1,537)
- **5 KPIs used:** Points, Rebounds, Assists, True Shooting %, Net Rating
- Usage rate excluded due to multicollinearity with pts (r = 0.85+) and conceptual mismatch (measures opportunity, not quality)

#### Assumption Checks
| Assumption | Test | Result |
|------------|------|--------|
| Multivariate Normality | CLT (n₁ = 9,183, n₂ = 1,537 >> 50) | ✅ Satisfied |
| Equality of Covariances | Box's M test — implemented from scratch | ✅ Satisfied (p = 1.000) |

#### From-Scratch Implementation
```
T² = (n₁·n₂)/(n₁+n₂) · (x̄₁ - x̄₂)ᵀ · Sₚ⁻¹ · (x̄₁ - x̄₂)
F  = [(n₁+n₂-p-1) / ((n₁+n₂-2)·p)] · T²
```

#### Results

| KPI | Drafted | Undrafted | Difference |
|-----|---------|-----------|------------|
| Points/Game | 9.77 | 5.92 | **+3.85** |
| Rebounds/Game | 4.14 | 2.71 | **+1.43** |
| Assists/Game | 2.12 | 1.54 | **+0.58** |
| True Shooting % | 0.530 | 0.521 | **+0.009** |
| Net Rating | −0.90 | −2.25 | **+1.36** |

| Statistic | Value |
|-----------|-------|
| T² | 725.35 |
| F-Statistic | 145.02 |
| df₁, df₂ | 5, 10,714 |
| p-value | 2.11 × 10⁻¹⁴⁹ |
| Decision | **REJECT H₀** |

#### Business Conclusion
> **The NBA Draft is effective.** Drafted players significantly outperform undrafted players across all five KPIs simultaneously. The largest gap is Net Rating (+1.36) — drafted players contribute positively to winning; undrafted players are net-negative.

---

### Section 7 — Confidence Regions & Simultaneous Confidence Intervals

> *"What is the statistically reliable range for each KPI at the population level — with all six held simultaneously?"*

**This section was implemented by Sherry Rafiq Shokry.**

Two methods implemented from scratch and compared:

| Method | Critical Value | Behavior |
|--------|---------------|----------|
| **T²-based (Hotelling)** | `√c* = √[p(n-1)/(n-p) · F_{p,n-p}(α)]` | Exact multivariate correction for correlated KPIs |
| **Bonferroni** | `t_{α/2p, n-1}` | Conservative; treats KPIs as independent |

Both maintain **95% family-wise confidence** — all intervals hold simultaneously.

#### Key Results

| KPI | Mean | T² Interval | Bonferroni Interval |
|-----|------|-------------|---------------------|
| Points/Game | 9.22 | [9.01, 9.42] | [9.07, 9.37] |
| Rebounds/Game | 3.93 | [3.85, 4.02] | [3.87, 3.997] |
| Assists/Game | 2.04 | [1.98, 2.10] | [1.99, 2.09] |
| Net Rating | −1.09 | [−1.31, −0.87] | [−1.26, −0.93] |
| Usage Rate | 18.7% | [18.50%, 18.84%] | [18.54%, 18.79%] |
| True Shooting % | 52.9% | [52.67%, 53.07%] | [52.72%, 53.02%] |

#### Key Finding
> **Net Rating's interval sits entirely below zero under both methods** — [−1.31, −0.87] (T²) and [−1.26, −0.93] (Bonferroni). The league-wide average player-season has a genuinely negative on-court impact. This is not noise.

#### Why T²-Based is Preferred
The T²-based factor (√c* = 3.55) is 34.5% larger than Bonferroni's (t = 2.64), making T²-based intervals wider — but more appropriate, since our 6 KPIs are correlated. Bonferroni overcorrects by treating them as independent.

**Visualizations:** Side-by-side CI plots per method, width comparison bar chart, % difference panel

---

## 🛠️ Tech Stack

| Layer | Tool |
|-------|------|
| Language | Python 3.x |
| Numerical Computing | NumPy |
| Statistical Tests | SciPy |
| Data Manipulation | Pandas |
| Visualization | Matplotlib, Seaborn |
| Notebook | Jupyter |

---

## 📦 Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd nba-multivariate-analysis

# Install dependencies
pip install numpy pandas scipy matplotlib seaborn jupyter openpyxl

# Launch notebook
jupyter notebook Multi_Final_Project_NBA_Players.ipynb
```

---

## 🔑 Key Findings Summary

| Finding | Result |
|---------|--------|
| Multivariate outliers | 172 observations (1.60%) — elite superstars, retained intentionally |
| League vs benchmark | Significant deviation from all benchmarks (T² >> critical value) |
| Drafted vs Undrafted | Drafted players outperform on all 5 KPIs simultaneously (p < 0.001) |
| Net Rating CI | Entirely below zero under both CI methods — league average is net-negative |
| Largest draft gap | Net Rating (+1.36): drafted players help teams win; undrafted hurt performance |
| Most precisely estimated KPI | True Shooting % (narrowest CI width) |

---

## 📄 License

This project was developed as a final academic project for a Multivariate Statistics course and is intended for educational purposes.
