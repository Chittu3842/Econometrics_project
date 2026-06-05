# Determinants of Household Income in Sub-Saharan Africa

### 📊 Empirical Evidence from the 2019 Malawi Living Standards Measurement Study (LSMS)
[cite_start]**Course Project:** HSS 163 — Basic Econometrics [cite: 6, 7]  
[cite_start]**Methodology:** Ordinary Least Squares (OLS) Log-Level Multiple Linear Regression [cite: 16, 59]  
[cite_start]**Authors:** Tanish Anand, Nilotpal Gupta, Piyush Kumar Kedia, Marthineni Dhiraj, Chitranjan Kumar Yadav, Rohith Manickam, Mrityunjay Kishor, Piyush Kumar Nagil [cite: 10, 11]

---

## 📌 Project Overview
[cite_start]This study replicates and extends the structural **Mincerian Earnings Function (1974)** framework to investigate individual-level socio-economic drivers of household income in Sub-Saharan Africa[cite: 14, 20]. [cite_start]Utilizing a nationally representative sample of $n = 9,711$ households from the Fifth Integrated Household Survey (IHS5) in Malawi, we model the impacts of formal education, lifecycle work experience, and spatial geographic divides on economic welfare[cite: 15, 16, 44].

[cite_start]Following microeconomic development conventions (Deaton, 1997), **total real annual household consumption expenditure** (`rexpagg`) is leveraged as a highly stable proxy for household income due to high informality and seasonal fluctuations in subsistence settings[cite: 34, 35, 42].

---

## 🛠️ Data Pipeline & Variables
[cite_start]The Stata pipeline automatically cleans, subsets, and merges cross-sectional data across demographic, institutional, and consumption modules extracted from the World Bank Central Microdata Catalog[cite: 1, 38, 41]. [cite_start]The sample is strictly bounded to primary household heads[cite: 43].

### [cite_start]Variables Profile[cite: 46]:
* [cite_start]**Dependent Variable ($Y$):** `log_income` — Natural logarithm of annual household consumption expenditure in real Malawi Kwacha[cite: 42, 46].
* **Independent Variables ($X$):**
  * [cite_start]`education`: Discrete ordinal metric ($1$ to $9$) mapping highest completed tier of schooling ($1 = \text{No Education}$, $9 = \text{Post-Secondary}$)[cite: 47].
  * [cite_start]`age`: Continuous age of the household head (acting as a structural proxy for accumulated work experience)[cite: 48].
  * [cite_start]`age_sq`: Quadratic age transformation ($\text{Age} \times \text{Age}$) to isolate non-linear returns to experience[cite: 49].
  * [cite_start]`urban`: Binary indicator mapping spatial sorting factors ($1 = \text{Urban Location}$, $0 = \text{Rural Location}$)[cite: 2, 50].

---

## 📈 Empirical Specification & Regression Outputs

[cite_start]The underlying population regression model evaluates log-level responses[cite: 59, 64]:
$$\ln(\text{Income}) = \beta_0 + \beta_1\cdot\text{Education} + \beta_2\cdot\text{Age} + \beta_3\cdot\text{Age}^2 + \beta_4\cdot\text{Urban} + u$$

### [cite_start]Summary of Robust OLS Regression Results ($R^2 = 0.3448$)[cite: 75, 76]:

| Variable | OLS Coefficient | Robust Std. Error | t-stat | p-value | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Education** | $0.1832$ | $0.0043$ | $41.72$ | $< 0.001$ | [cite_start]An increase of one education level yields an approximate **$18.3\%$** gain in annual income[cite: 75, 78]. |
| **Age** | $0.0531$ | $0.0019$ | $26.97$ | $< 0.001$ | [cite_start]Linear lifecycle returns initially push positive human capital accumulation trajectories upward[cite: 23, 75]. |
| **Age²** | $-0.000499$ | $0.000021$ | $-23.71$ | $< 0.001$ | [cite_start]Curvature coefficient validates the quadratic drop off over long-run horizons[cite: 75, 82]. |
| **Urban** | $0.3479$ | $0.0144$ | $24.10$ | $< 0.001$ | [cite_start]The exact log-recode shift ($e^{0.3479}-1$) indicates an urban household earnings premium of **$41.6\%$**[cite: 68, 75, 80]. |
| **Constant** | $12.0324$ | $0.0425$ | $282.62$ | $< 0.001$ | [cite_start]Statistically robust baseline intercept ($p = 0.0000$)[cite: 75]. |

### 🔍 Key Findings & Policy Insights:
1. [cite_start]**Mincerian Turning Point:** Setting the marginal effect of age to zero ($\frac{\partial \ln Y}{\partial \text{Age}} = \beta_2 + 2\beta_3\text{Age} = 0$) identifies a precise lifecycle inflection vertex at **$\text{Age}^* \approx 53.2\text{ years}$**[cite: 83]. [cite_start]Household income peaks at mid-life before experiencing physical asset depreciation[cite: 23, 84].
2. [cite_start]**Geographic Premium:** The massive $41.6\%$ urban premium underscores systemic infrastructural deficiencies in rural areas (e.g., restricted electricity grids, high transit friction, lack of formal labor pools)[cite: 31, 80, 112].

---

## 🔬 Gauss-Markov Diagnostic Evaluation
[cite_start]To satisfy the baseline properties required for the Best Linear Unbiased Estimator (BLUE), rigorous tracking diagnostics were performed[cite: 25]:

1. [cite_start]**Multicollinearity (VIF Test):** A standard Variance Inflation Factor assessment results in a Mean VIF of $15.01$[cite: 88, 89]. [cite_start]While the separate terms for `age` ($VIF = 28.78$) and `age_sq` ($VIF = 28.83$) show structural collinearity, this is a purely mathematical consequence of polynomial functions and does not degrade model performance[cite: 88, 89, 90]. [cite_start]Crucially, the non-polynomial regressors `education` and `urban` exhibit ideal variance bounds ($VIF = 1.18$)[cite: 88, 90].
2. [cite_start]**Heteroscedasticity (Breusch-Pagan Test):** A Breusch-Pagan test rejects the constant error variance null hypothesis at the highest level ($\chi^2 = 1,159.84, \, p = 0.0000$)[cite: 76, 95]. [cite_start]Because consumption distributions diverge significantly at higher wealth bounds, **White's heteroscedasticity-consistent (robust) standard errors** were applied to prevent inference degradation[cite: 96, 98].

---

## 🚀 Repository Directory Layout
The workspace is chronologically categorized into numeric prefixes to enforce logical replication flows:
* [cite_start]`📁 01_uncleaned_data.zip`: Compressed archive holding raw World Bank survey modules (`HH_MOD_B.dta`, `HH_MOD_C.dta`, `ihs5_consumption_aggregate.dta`)[cite: 124, 130, 136].
* `📁 02_cleaned_data/`: Contains the single processed final analysis database (`household_data.dta`)[cite: 148].
* `📁 03_scripts/`: Production-ready automation code assets:
  * [cite_start]`project_script.do`: Stata analysis script including full regression pipelines and diagnostics[cite: 118].
  * `commands.txt`: Raw interactive command line logs and code backups.
* `📁 04_report/`: Holds the formalized economic brief detailing final policy implications (`household_summary.docx`).

---

## 📋 Data Access Acknowledgments
* [cite_start]**Primary Source Provider:** Malawi National Statistical Office (NSO) assisted by the World Bank Living Standards Measurement Study (LSMS) program[cite: 40].
* [cite_start]**Catalog Access Citation:** [World Bank Central Microdata Catalog (Ref: MWI_2019_IHS5_v01_M)](https://microdata.worldbank.org/index.php/catalog/3818)[cite: 1].