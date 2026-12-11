# Spotify UX Drivers Analysis

**The Anatomy of a Successful App: Understanding the Drivers of Spotify User Ratings, Engagement, and Continuance**

An empirical study using survey data (`n = 100` Spotify users) to identify the core dimensions of mobile app user experience and quantify how each dimension drives overall ratings, user engagement, and intention to continue using the app.

## Methodology

- **Survey Design:** 25-item structured questionnaire covering respondent demographics, usage patterns, 11 Likert-scale experience items, and 4 outcome measures.
- **Factor Analysis (JMP & Excel):** Reduced 11 user-experience items into 3 orthogonal dimensions explaining **57.0%** of total variance:
  1. **UX & Personalisation**
  2. **Usability & Performance**
  3. **Features & Functionality**
- **Multiple Linear Regression (JMP):** Standardised factor scores regressed separately against Overall Rating, Engagement, and Intention to Continue.
- **K-Means Clustering (JMP):** Segmented respondents on the 3 factor scores into distinct user personas.

## Key Findings

- **Strongest Driver:** `UX & Personalisation` had the largest positive, statistically significant effect across every outcome (`b = 0.371` for Overall Rating, `b = 0.465` for Engagement, `b = 0.356` for Intention to Continue).
- **Model Explanatory Power:** Engagement was the best-explained outcome (`R² = 40.8%`), followed by Overall Rating (`R² = 37.2%`, adjusted `R² = 35.2%`).
- **Foundational & Supporting Drivers:** `Usability & Performance` remained statistically significant across all models as the functional baseline, while `Features & Functionality` had its strongest relative impact on Intention to Continue (`b = 0.323`).
- **User Segments (K = 3):**
  - **Experience-Oriented Users (48%)** — high on UX & Personalisation (`0.603`) and Usability (`0.426`)
  - **Low-Usability Users (29%)** — low on Usability & Performance (`-0.971`)
  - **Low-UX Users (23%)** — lagging on personalisation and overall experience

## Tools Used

- **JMP** (Factor Analysis, Fit Least Squares Regression, Distribution, Multivariate, K-Means Clustering)
- **Microsoft Excel** (Descriptive statistics, correlation matrix, factor & regression summaries)

## Repository Structure

```text
spotify-ux-drivers-analysis/
├── analysis/
│   └── jmp/
│       ├── DAB_Grp 6_JMP Engagement - Fit Least Squares 2.jrp
│       ├── DAB_Grp 6_JMP Engagement- Fit Least Squares.jrp
│       ├── DAB_Grp 6_JMP Intent to continue- Fit Least Squares.jrp
│       ├── DAB_Grp 6_JMP Rating- Fit Least Squares.jrp
│       ├── DAB_Grp 6_JMP Responses - Distribution.jrp
│       ├── DAB_Grp 6_JMP Responses - Factor Analysis.jrp
│       ├── DAB_Grp 6_JMP Responses - K Means Cluster.jrp
│       └── DAB_Grp 6_JMP Responses - Multivariate.jrp
├── data/
│   ├── DAB_Grp 6_Full Data.xlsx
│   ├── DAB_Grp 6_JMP Responses.jmp
│   └── DAB_Grp 6_Spotify Excel.xlsx
├── docs/
│   └── DAB_Grp 6_Questionnaire.docx
└── report/
    └── DAB_Grp 6_Report.docx
```
