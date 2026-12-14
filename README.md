# US-Healthcare-Hospital-Billing-Analysis-2018-2021-
# Workers' Compensation Healthcare Billing & Claims Analytics (Power BI)

## 📌 Project Overview
An end-to-end Revenue Cycle Management (RCM) and healthcare billing analytics dashboard built in **Microsoft Power BI** to evaluate hospital claim volumes, charge distributions, payer performance, timely filing compliance, and aged accounts receivable (AR) across **483 workers' compensation claims**[cite: 10].

The report transforms raw UB-04 institutional billing data into two interactive views—**Hospital Claim Billing Analysis** and **Insurance Provider Analytics**—to pinpoint high-dollar revenue drivers, specialty bottlenecks, and payer-level follow-up priorities[cite: 9, 10].

---

## 🎯 Business Objectives
* **Revenue & Charge Segmentation:** Separate high-dollar claims from low-dollar bills to identify where billed revenue is concentrated versus where administrative volume sits[cite: 9, 10].
* **Specialty & Care Setting Analysis:** Track claim charges across medical diagnoses (e.g., Orthopedics, Infectious, Neurology) and institutional care types (Inpatient, Home Health Care, Skilled Nursing Facility)[cite: 9].
* **Payer Concentration & AR Aging:** Rank insurance carriers by total billed charges and aged claim counts to prioritize AR follow-up[cite: 9, 10].
* **Compliance & Turnaround Monitoring:** Measure timely vs. untimely claim submissions and turnaround days between service and billing dates[cite: 10].

---

## 🛠️ Data Preparation & ETL Workflow (Power Query & DAX)
Raw institutional billing records were cleaned, standardized, and enriched prior to visualization:

1. **UB-04 Type of Bill (TOB) Mapping:** Decoded institutional bill type digits into business-friendly care categories (`Inpatient`, `Skilled Nursing Facility`, `Home Health Care`, `Religious Non-Medical Health Care Institution`, and `Unknown`)[cite: 9].
2. **Charge Tier Classification:** Categorized claims into **High Dollar Bill** and **Low Dollar Bill** segments to compare volume against monetary impact[cite: 9, 10].
3. **Demographic Segmentation:** Grouped patient ages into **General Citizen** and **Senior Citizen** cohorts for demographic utilization analysis[cite: 10].
4. **Date & Turnaround Calculations:** Computed claim age and turnaround days using `DATEDIFF` and `Duration.Days` to identify aged claims and untimely filings[cite: 10].
5. **KPI Measures (`CALCULATE`):** Built dynamic DAX measures for total claim counts, inpatient volumes, average bill charges, and payer-specific aggregations[cite: 9, 10].

---

## 📊 Dashboard Architecture

### Page 1: Hospital Claim Billing Analysis
* **Top KPI Cards:** Total Low Dollar Bill (**₹605K**), Average Bill Charge (**₹16K**), and Total High Dollar Bill (**₹7.0M**)[cite: 9].
* **Interactive Slicers:** Filter dynamically by **Patient Type** and **Charge Type** (High Dollar vs. Low Dollar)[cite: 9].
* **Visuals:**
  * *Total Charges Billed for Diagnosis (Treemap):* Breaks down billed revenue by specialty[cite: 9].
  * *Total Charge per Bill by Insurance (Bar Chart):* Ranks insurance providers by total billed charges[cite: 9].
  * *Claim Billed by Facility City (Map):* Displays geographic distribution of billing facilities[cite: 9].
  * *Monthly Charges Billed to Insurance (Line Chart):* Tracks seasonal billing trends across the calendar year[cite: 9].

### Page 2: Insurance Provider Analytics
* **Top KPI Cards:** Overall Bill Count (**483**), Overall Inpatient Count (**315**), Senior Citizen Count (**96**), and General Citizen Count (**387**)[cite: 10].
* **Interactive Slicers:** Filter by **Patient Citizenship / Age Group** (General Citizen vs. Senior Citizen)[cite: 10].
* **Visuals:**
  * *Count of Patient Type (Donut Chart):* Shows claim share across care settings[cite: 10].
  * *Monthly Bill Count by Insurance (Matrix):* Tracks monthly claim submissions across individual carriers[cite: 10].
  * *Count of Charges Type & Count of Claim Submission:* Compares Low vs. High Dollar claim frequency and Timely vs. Untimely filing rates[cite: 10].
  * *Count of Patient Gender by Patient Type:* Analyzes gender breakdown across care settings[cite: 10].
  * *Aged Claims by Insurance Company (Table):* Ranks payers by open/aged claim volume[cite: 10].

---

## 🔍 Key Insights & Findings

* **High-Dollar Revenue Concentration:** While **Low Dollar Bills** account for **71.4% of claim volume** (345 of 483 bills), **High Dollar Bills** generate **~92% of total billed revenue** (**₹7.0M** vs. **₹605K**), with an overall average charge of **₹16K**[cite: 9, 10].
* **Specialty Revenue Driver:** **Orthopedics** is the dominant specialty, generating **₹4.22M** (over half of all diagnosis charges), followed by **Infectious (₹0.80M)** and **Neurology (₹0.77M)**[cite: 9].
* **Payer Concentration:** **Texas Mutual Insurance Company** leads both in billed charges (**₹2.2M**) and aged claim volume (**149 claims**), followed by **Texas Municipal League IRP** (**₹1.2M**; **78 claims**) and **TASB Risk Management Fund** (**66 claims**)[cite: 9, 10].
* **Care Setting & Patient Demographics:** **Inpatient** care represents **65.22%** of all bills (315 claims), followed by **Home Health Care** at **30.64%** (148 claims). **General Citizens** make up **~80%** of claims (387), with male employees comprising the majority of inpatient visits[cite: 10].
* **Filing Compliance & Seasonality:** **84.27% of claims** (407) were submitted timely, leaving **15.73%** (76 claims) flagged as untimely. Monthly billed charges spike sharply in **January (₹3.5M)** before stabilizing between **₹0.2M and ₹0.7M** across the rest of the year[cite: 9, 10].

---

## 💡 Strategic Recommendations
1. **Prioritize Top-3 Payer Follow-Ups:** Focus AR recovery efforts on **Texas Mutual**, **Texas Municipal League IRP**, and **TASB Risk Management Fund**, which together hold over 60% of aged claims[cite: 10].
2. **Audit Untimely Submissions (15.73%):** Investigate root causes behind the 76 untimely claims—particularly in high-value Orthopedic and Inpatient encounters—to prevent timely-filing write-offs[cite: 9, 10].
3. **Fast-Track High-Dollar Pre-Billing Review:** Implement pre-submission coding checks on high-dollar Orthopedic and Neurology claims to protect the ₹7.0M primary revenue stream from payer denials[cite: 9].

---

## 🧰 Tools & Technologies
* **Power BI Desktop:** Data modeling, DAX measures (`CALCULATE`, `SWITCH`, `DATEDIFF`), and custom UI design[cite: 9, 10].
* **Power Query (M):** ETL pipeline, conditional column mapping, and data type standardization.
* **Domain Knowledge:** US Institutional Medical Billing (UB-04 / CMS-1450 Type of Bill codes, Workers' Compensation RCM, AR Aging, and Timely Filing).

---

## 📂 Repository Structure
```text
├── Dashboard_Screenshots/
│   ├── Hospital_Claim_Billing_Analysis.png
│   └── Insurance_Provider_Analytics.png
├── Workers_Comp_Billing_Analysis.pbix
└── README.md
