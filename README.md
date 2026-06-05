# Determinants of Household Income in Sub-Saharan Africa

### 📊 Empirical Evidence from the 2019 Malawi Living Standards Measurement Study (LSMS)
**Course Project:** HSS 163 — Basic Econometrics 
**Methodology:** Ordinary Least Squares (OLS) Log-Level Multiple Linear Regression  
**Authors:** Tanish Anand, Nilotpal Gupta, Piyush Kumar Kedia, Marthineni Dhiraj, Chitranjan Kumar Yadav, Rohith Manickam, Mrityunjay Kishor, Piyush Kumar Nagil 

---

## 📌 Project Overview
This study replicates and extends the structural **Mincerian Earnings Function (1974)** framework to investigate individual-level socio-economic drivers of household income in Sub-Saharan Africa. Utilizing a nationally representative sample of $n = 9,711$ households from the Fifth Integrated Household Survey (IHS5) in Malawi, we model the impacts of formal education, lifecycle work experience, and spatial geographic divides on economic welfare.

Following microeconomic development conventions (Deaton, 1997), **total real annual household consumption expenditure** (`rexpagg`) is leveraged as a highly stable proxy for household income due to high informality and seasonal fluctuations in subsistence settings.

---

## 🛠️ Data Pipeline & Variables 
The Stata pipeline automatically cleans, subsets, and merges cross-sectional data across demographic, institutional, and consumption modules extracted from the World Bank Central Microdata Catalog. The sample is strictly bounded to primary household heads.

### Variables Profile :
* **Dependent Variable ($Y$):** `log_income` — Natural logarithm of annual household consumption expenditure in real Malawi Kwacha.
* **Independent Variables ($X$):**
  * `education`: Discrete ordinal metric ($1$ to $9$) mapping highest completed tier of schooling ($1 = \text{No Education}$, $9 = \text{Post-Secondary}$).
  * `age`: Continuous age of the household head (acting as a structural proxy for accumulated work experience).
  * `age_sq`: Quadratic age transformation ($\text{Age} \times \text{Age}$) to isolate non-linear returns to experience.
  * `urban`: Binary indicator mapping spatial sorting factors ($1 = \text{Urban Location}$, $0 = \text{Rural Location}$).

---

## 📈 Empirical Specification & Regression Outputs

The underlying population regression model evaluates log-level responses:
$$\ln(\text{Income}) = \beta_0 + \beta_1\cdot\text{Education} + \beta_2\cdot\text{Age} + \beta_3\cdot\text{Age}^2 + \beta_4\cdot\text{Urban} + u$$

### Summary of Robust OLS Regression Results ($R^2 = 0.3448$):

| Variable | OLS Coefficient | Robust Std. Error | t-stat | p-value | Empirical Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Education** | $0.1832$ | $0.0043$ | $41.72$ | $< 0.001$ | An increase of one education level yields an approximate **$18.3\%$** gain in annual income. |
| **Age** | $0.0531$ | $0.0019$ | $26.97$ | $< 0.001$ | Linear lifecycle returns initially push positive human capital accumulation trajectories upward. |
| **Age²** | $-0.000499$ | $0.000021$ | $-23.71$ | $< 0.001$ | Curvature coefficient validates the quadratic drop off over long-run horizons. |
| **Urban** | $0.3479$ | $0.0144$ | $24.10$ | $< 0.001$ | The exact log-recode shift ($e^{0.3479}-1$) indicates an urban household earnings premium of **$41.6\%$**. |
| **Constant** | $12.0324$ | $0.0425$ | $282.62$ | $< 0.001$ | Statistically robust baseline intercept ($p = 0.0000$). |

### 🔍 Key Findings & Policy Insights:
1. **Mincerian Turning Point:** Setting the marginal effect of age to zero ($\frac{\partial \ln Y}{\partial \text{Age}} = \beta_2 + 2\beta_3\text{Age} = 0$) identifies a precise lifecycle inflection vertex at **$\text{Age}^* \approx 53.2\text{ years}$**. Household income peaks at mid-life before experiencing physical asset depreciation.
2. **Geographic Premium:** The massive $41.6\%$ urban premium underscores systemic infrastructural deficiencies in rural areas (e.g., restricted electricity grids, high transit friction, lack of formal labor pools).

---

## 🔬 Gauss-Markov Diagnostic Evaluation
To satisfy the baseline properties required for the Best Linear Unbiased Estimator (BLUE), rigorous tracking diagnostics were performed:

1. **Multicollinearity (VIF Test):** A standard Variance Inflation Factor assessment results in a Mean VIF of $15.01$. While the separate terms for `age` ($VIF = 28.78$) and `age_sq` ($VIF = 28.83$) show structural collinearity, this is a purely mathematical consequence of polynomial functions and does not degrade model performance. Crucially, the non-polynomial regressors `education` and `urban` exhibit ideal variance bounds ($VIF = 1.18$).
2.**Heteroscedasticity (Breusch-Pagan Test):** A Breusch-Pagan test rejects the constant error variance null hypothesis at the highest level ($\chi^2 = 1,159.84, \, p = 0.0000$). Because consumption distributions diverge significantly at higher wealth bounds, **White's heteroscedasticity-consistent (robust) standard errors** were applied to prevent inference degradation.

---

## 🚀 Repository Directory Layout
The workspace is chronologically categorized into numeric prefixes to enforce logical replication flows:
* `📁 uncleaned_data.zip`: Compressed archive holding raw World Bank survey modules (`HH_MOD_B.dta`, `HH_MOD_C.dta`, `ihs5_consumption_aggregate.dta`).
* `📁 cleaned_data/`: Contains the single processed final analysis database (`household_data.dta`).
* `📁 scripts/`: Production-ready automation code assets:
  * `project_script.do`: Stata analysis script including full regression pipelines and diagnostics.
  * `commands.txt`: Raw interactive command line logs and code backups.
* `📁 report/`: Holds the formalized economic brief detailing final policy implications (`household_summary.docx`).

---

## 📋 Data Access Acknowledgments
**Primary Source Provider:** Malawi National Statistical Office (NSO) assisted by the World Bank Living Standards Measurement Study (LSMS) program.
**Catalog Access Citation:** [World Bank Central Microdata Catalog (Ref: MWI_2019_IHS5_v01_M)](https://microdata.worldbank.org/index.php/catalog/3818).