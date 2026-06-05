// Data set url
// https://microdata.worldbank.org/index.php/catalog/3818

clear all
set more off

// 1. Setup and Data Import
// cd "Path to your data folder" 

// ========================================================================
// DATA WRANGLING: Building the "household_data.dta"
// ========================================================================

// Step A: Get the Age of the Household Head
use "HH_MOD_B.dta", clear
keep if hh_b04 == 1
keep case_id hh_b05a
rename hh_b05a age
save "temp_age.dta", replace

// Step B: Get Education Level
use "HH_MOD_C.dta", clear
// PID == 1 isolates the Household Head
keep if PID == 1 
keep case_id hh_c09
rename hh_c09 education
save "temp_edu.dta", replace

// Step C: Get Income (Consumption) and Urban/Rural Status
use "ihs5_consumption_aggregate.dta", clear
keep case_id rexpagg urban
rename rexpagg income

// Urban=1, Rural=2 usually. Project needs 1=Urban, 0=Rural.
replace urban = 0 if urban == 2

// Step D: Merge them all together!
merge 1:1 case_id using "temp_age.dta"
drop _merge
merge 1:1 case_id using "temp_edu.dta"
drop _merge

// Save unified file
save "household_data.dta", replace 

// Clean up our temporary files
erase "temp_age.dta"
erase "temp_edu.dta"


// ========================================================================
// PROJECT PART 1: Data Cleaning & Execution 
// ========================================================================

use "household_data.dta", clear

describe 
summarize 

// 2. Data Cleaning & Variable Creation
drop if income == . 
drop if education == . 
drop if age == . 

// Transform Income to Log-Income
gen log_income = ln(income) 

// Create an Age-Squared variable
gen age_sq = age * age 

// 3. Running the Regression & Diagnostics
regress log_income education age age_sq i.urban 

// Test 1: Multicollinearity (VIF Test)
estat vif 

// Test 2: Heteroscedasticity (Breusch-Pagan Test)
estat hettest 

// Final Model (assuming you need robust standard errors)
regress log_income education age age_sq i.urban, robust