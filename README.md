# Banking Loan Default & Risk Analysis

**Which borrower and loan factors are linked to loan default, and where does the risk sit? A credit risk analysis of $32.5B+ in loan exposure across 255,347 borrowers, built with SQL Server, Power BI and DAX.**

📊 [4-Page Dashboard (PDF)](https://github.com/SahilBhowad/banking-loan-default-risk-analytics/blob/main/dashboard/Banking%20Loan%20Default%20%26%20Risk%20Analysis.pdf) | 📥 [Download Power BI File](https://github.com/SahilBhowad/banking-loan-default-risk-analytics/blob/main/dashboard/Banking%20Loan%20Default%20%26%20Risk%20Analysis.pbix) | 🗄️ [View SQL Scripts](https://github.com/SahilBhowad/banking-loan-default-risk-analytics/blob/main/sql/loan_default_queries.sql) | 🛠️ SQL + Power BI + DAX | 🏦 255,347 Borrowers Analyzed

---

## 📌 The Business Problem

Imagine you are the data analyst in a bank's credit risk team. The risk head wants to know who is likely to default, and why, at the underwriting stage and not only after the loss. Their question:

> **Which borrower and loan factors are linked to default, and where does the risk sit in the portfolio?**

**Data:** 255,347 loan records and $32.5B+ total exposure. Columns include loan amount, interest rate, DTI ratio, credit score, age, income, education, employment type, marital status, dependents, co-signer status, loan purpose, loan date and a default flag. Source: Loan Default Prediction Dataset (Kaggle). It is a public practice dataset, so the findings describe patterns in this data and not a real lender's book.

---

![Executive Overview](images/page1_executive_overview.png)

---

## 💡 The Story in One Minute

Here is the short version before the detail.

* **$32,577M** total exposure across **255K** borrowers, **11.61%** overall default rate, **13.5%** average interest rate.
* Borrowers **without a co-signer** default at **12.87%** vs **10.36%** with one (2.51 percentage points lower).
* **Teen borrowers (19 and under) default at 22.14%**, more than 4x the rate of senior citizens (5.13%).
* **Low-income borrowers (under $30K) default at 21.96%**, close to the teen rate (SQL Q19).
* Riskiest segment: **divorced borrowers without dependents (13.89%)**. Safest: **married borrowers with dependents (9.48%)**.
* **High-income borrowers** hold **$17.88B of the $21.07B** total borrower income (about 85%).

These are patterns in one public dataset, not proof of why they happen.

---

## 🛠️ Tools & Approach

Here is how I got from the raw data to those results.

| Stage | What I did |
|---|---|
| Data staging | Loaded the raw CSV into SQL Server (SSMS) and checked schema and data integrity |
| SQL analysis | Wrote 19 queries using CTEs, window functions (`LAG`, `RANK`), conditional aggregation and a reusable view to answer the business questions behind each dashboard page |
| ETL | Built Power BI Dataflows to centralize the transformation steps. The report loads its data from the Dataflow |
| Data profiling | Used Power Query's Column Quality, Distribution and Profile tools to check data hygiene |
| Modeling | Wrote DAX measures for default rate, exposure, Year-over-Year (YoY) change and YTD loan amount, and calculated columns for the credit score tier, DTI bracket, interest rate bin, age group and income bracket |
| Reporting | 4-page dashboard with KPI cards, heatmap-style matrices, a ribbon chart and a decomposition tree |
| Validation | Recomputed the dashboard numbers in SQL and confirmed they match |

<details>
<summary><b>📋 Full workflow: what I did, step by step (click to expand)</b></summary>

1. **Loaded the raw CSV into SQL Server** with the SSMS Import Flat File wizard (table `loan_default`), and checked the schema and data integrity.
2. **Renamed the date column** `Loan_Date_DD_MM_YYYY` to `LoanDate`, so it is easy to query.
3. **Built a reusable view** (`vw_loan_segments`) that holds the loan year and the risk groups: credit score tier, DTI bracket, interest rate bin, age group and income bracket.
4. **Wrote 19 SQL queries**, grouped by the four dashboard pages: KPIs, risk factors, demographics and growth trends.
5. **Built Power BI Dataflows** to keep the transformation steps in one place. The report loads its data from the Dataflow.
6. **Profiled the columns in Power Query** with Column Quality, Distribution and Profile, to check data hygiene.
7. **Created the same risk groups as calculated columns in Power BI**, and wrote DAX measures for default rate, exposure, YoY change and YTD loan amount.
8. **Built the 4-page dashboard** with KPI cards, charts, matrices, a ribbon chart and a decomposition tree.
9. **Checked the numbers.** I recomputed the dashboard numbers in SQL and compared them page by page.

</details>

<details>
<summary><b>📖 The metrics in simple words (click to expand)</b></summary>

* **Default rate:** defaulted loans divided by all loans in the group.
* **Exposure:** the sum of all loan amounts.
* **Percentage points (pp):** the gap between two percentages. 12.87% vs 10.36% is a gap of **2.51 pp**, not "2.51%".
* **DTI ratio:** debt-to-income ratio, how much of a borrower's income goes to debt payments. Low is up to 0.30, Medium up to 0.60 and High above that.
* **Credit score tier:** Poor (up to 400), Fair (401-500), Good (501-700) and Excellent (above 700).
* **Age group:** Teen (19 and under), Adult (20-39), Mid Age Adult (40-59) and Senior Citizen (60 and above).
* **Income bracket:** Low (under $30K), Medium ($30K to under $60K) and High ($60K and above).
* **Interest rate bin:** 1-3, 4-6, 7-9 and 10+. The top bin holds every rate above 9%.
* **YoY change:** how much a number changed compared with the year before.
* **YTD loan amount:** the loan amount added from January 1 up to the latest date in the data.

</details>

---

## 🔎 Findings

Each finding below pairs the evidence with a recommendation.

| # | Finding | Evidence | Recommendation |
|---|---|---|---|
| 1 | Co-signers are linked to lower default | 12.87% without vs 10.36% with a co-signer. The gap holds in every employment type (Unemployed 15.06% to 12.05%) | Weight co-signer status in underwriting |
| 2 | Weaker credit tiers default more | Poor 13.31% vs Excellent 10.21% (about 3 points higher) | Weight credit score tier in underwriting |
| 3 | Younger borrowers are the highest-risk age group | Teen (19 and under) 22.14%, Adult (20-39) 16.69%, Mid Age Adult (40-59) 8.71%, Senior Citizen (60+) 5.13%. Risk falls steadily with age | Use age to decide where to add safeguards (co-signer and credit tier checks) for borrowers under 40, not to approve or reject loans |
| 4 | Default is higher in the top interest rate tier | 13.69% in the 10+ tier (most borrowers, average rate 13.5%) vs 5.14% in the 1-3 tier | Use interest rate for monitoring, not as an underwriting signal, because lenders usually charge higher rates to riskier borrowers |
| 5 | Higher debt burden means higher risk | High DTI 12.23% vs Low DTI 10.65% | Add a DTI check alongside credit score |
| 6 | Risk factors stack | Divorced without dependents 13.89% vs married with dependents 9.48%. Education also matters (High School 12.88% to PhD 10.59%) | Judge borrowers on combined factors, not one at a time |
| 7 | Low-income borrowers default more | 21.96% for incomes under $30K vs 11.61% overall (SQL Q19) | Look closely at affordability for low-income applicants |
| 8 | Borrower income is concentrated in high earners | High-income borrowers hold $17.88B of $21.07B total income | Track concentration in this segment |

**Main recommendation:** weight **co-signer requirement and credit score tier** more heavily for borrowers under 40. Teens (22.14%) and Adults (16.69%) show the highest default rates among the age groups, which makes this a good place to test a change. A lender can require a co-signer and check the credit tier, so these are practical levers. This is an idea to test with a model, not a proven fix, and age should only decide where to add safeguards, not who gets approved.

*Year-over-year changes in default cases are small (between -2.83% and +2.70%), and the default rate stays flat at about 11.5% to 11.7% in every year, so there is no clear trend over time.*

---

## 🗄️ SQL Highlight

The same numbers were rebuilt in SQL as an independent check. All queries are in [`loan_default_queries.sql`](https://github.com/SahilBhowad/banking-loan-default-risk-analytics/blob/main/sql/loan_default_queries.sql) and follow the four dashboard pages. Each query has a short insight line.

```sql
-- Year-over-year change in loan amount and default cases (window function LAG)
WITH yearly AS (
    SELECT
        loan_year,
        SUM(CAST(LoanAmount AS BIGINT)) / 1000000.0 AS total_loan_million,
        SUM(CASE WHEN [Default] = 1 THEN 1 ELSE 0 END) AS total_default
    FROM vw_loan_segments
    GROUP BY loan_year
)
SELECT
    loan_year, total_loan_million, total_default,
    CAST(100.0 * (total_loan_million - LAG(total_loan_million) OVER (ORDER BY loan_year))
        / NULLIF(LAG(total_loan_million) OVER (ORDER BY loan_year), 0) AS DECIMAL(5,2)) AS yoy_loan_amount,
    CAST(100.0 * (total_default - LAG(total_default) OVER (ORDER BY loan_year))
        / NULLIF(LAG(total_default) OVER (ORDER BY loan_year), 0) AS DECIMAL(5,2)) AS yoy_default_cases
FROM yearly;
```
*LAG looks at the previous year's row, so each year can be compared with the year before it.*

| Page | Queries | Techniques used |
|---|---|---|
| 1. Executive Overview | Q1-Q6: KPIs, default rate by year, loan amount by purpose, employment type, defaulter income | Conditional aggregation, `SUM() OVER()` for share of total |
| 2. Underwriting & Risk Factors | Q7-Q12: credit score tier, DTI bracket, co-signer, interest rate bins, tier + DTI risk ranking | View-based segments, `RANK()`, CTE |
| 3. Demographic Segmentation | Q13-Q15: age group, education, marital status × dependents | Conditional aggregation (pivot style) |
| 4. Portfolio Growth Trends | Q16-Q19: YoY change, YTD loan amount, income bracket, final risk scorecard | `LAG()`, CTEs, `UNION ALL` + `CROSS JOIN` |

**Notes on the SQL**

* A view (`vw_loan_segments`) holds the derived segments (credit tier, DTI bracket, interest rate bin, age group, income bracket). The bin boundaries follow the Power BI definitions, with one difference: the DTI cut-offs use `<` in SQL and `<=` in Power BI, because the two tools treat values at exactly 0.30 and 0.60 differently. The SQL version is the one that reproduces the dashboard numbers.
* Queries that only need raw columns read the `loan_default` table directly.
* The interest rate bin `10+` is the top bucket and includes every rate above 9%. Most borrowers sit in it, because the average rate is 13.5%.
* Percentages use 2 decimals throughout.
* YTD (Q17) uses the latest year in the data (2018), the same as the DAX `DATESYTD` measure.

---

## 🧮 DAX Highlights

**Default rate (the base measure):**

```dax
Default Rate =
VAR Totalrecords = COUNTROWS('Loan_default')
VAR Defaultrecords = COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE()))
RETURN
DIVIDE(Defaultrecords, Totalrecords)
```

This measure divides the number of defaulted loans by the number of loans in the current filter, so the same measure works for every chart and slicer.

**Year-over-Year change in default cases:**

```dax
YOY Default amt change by year =
DIVIDE(
    CALCULATE(COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))) -
    CALCULATE(COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) - 1),
    CALCULATE(COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY])) - 1),
    0)
```

This measure counts defaults in the current year, counts defaults one year earlier, and returns the % change. `DIVIDE` returns 0 instead of an error when the previous year has no data, which is why 2013 shows 0.00%.

**YTD loan amount:**

```dax
YTD loan amount = 
    CALCULATE(SUM('Loan_default'[LoanAmount]),
    DATESYTD('Loan_default'[Loan_Date_DD_MM_YYYY].[Date]),
    ALLEXCEPT('Loan_default', Loan_default[MaritalStatus], Loan_default[Credit Score Bin]))
```

This measure sums loan amount from January 1 up to the latest date in the data, keeping only the credit score and marital status context for the ribbon chart.

---

## 📊 Dashboard Features

The dashboard puts the findings in one place for the reader.

| Page | Question it answers | What you see |
|---|---|---|
| 1. Executive Overview | How big is the portfolio, and how risky is it? | 5 KPI cards, default rate by year, loan amount by purpose, default rate and income by employment type |
| 2. Underwriting & Risk Factors | Which loan factors signal default? | Credit score tier, DTI bracket, interest rate tier, co-signer × employment matrix, 3 slicers |
| 3. Demographic Segmentation | Which borrowers default most? | Age group, education, marital status × dependents matrix |
| 4. Portfolio Growth Trends | How is the portfolio changing? | YoY loan amount and default change, YTD exposure ribbon chart, income decomposition tree |

**Page 2: Underwriting & Credit Risk Factor Analysis**

![Underwriting](images/page2_underwriting.png)

**Page 3: Demographic Profiling & Borrower Segmentation**

![Demographics](images/page3_demographics.png)

**Page 4: Financial Risk & Portfolio Growth Trends**

![Growth Trends](images/page4_growth_trends.png)

* **Slicers:** loan term, education and co-signer status, on page 2
* **Visuals:** KPI cards, column, bar and line charts, heatmap-style matrices, a donut chart, a ribbon chart and a decomposition tree

Tip: on page 2, pick a co-signer status or loan term in the slicers and watch the default rates change on every chart.

---

## ⚠️ Limitations & Next Steps

These findings should be read with the limits below in mind.

**Limitations**

* The data is a public practice dataset from Kaggle, not a real lender's portfolio, so the results show patterns in this data and should not be treated as a real bank's default experience.
* The analysis shows **patterns, not causes**. A link between a factor and default does not prove the factor causes default.
* Interest rate is set by the lender after judging risk, so a link between rate and default does not mean the rate causes default. Most borrowers are in the top interest rate bin, so the bins are uneven.
* Age is a sensitive factor in lending. This project uses it only to show where risk sits, not to suggest approving or rejecting loans by age.
* Factors overlap (for example age and co-signer status), and the dashboard does not separate their effects.
* Default rates are compared across groups without a statistical test, so small differences should be read carefully.
* Segment boundaries (credit score tiers, DTI brackets, interest rate bins, age groups) are fixed cut-offs, and changing them can move the results slightly.

**Next Steps**

* Compare the co-signer and credit score effects inside each age group.
* Build a model (for example logistic regression) that separates the effect of each factor on default.

---

## 🎓 What I Learned

Looking back, these are the main lessons from the project.

* How to turn raw columns into risk groups (credit tier, DTI, age, income) and keep the cut-offs the same in SQL and Power BI.
* That two tools can treat a boundary value differently (DTI at exactly 0.30), so I compared SQL and Power BI results before saying they match.
* Why a link between a factor and default is not a cause. For example, interest rate is set after the lender judges the risk.
* How to use `LAG` in SQL, and `CALCULATE` with year filters in DAX, to measure year-over-year change.
* The difference between a DAX measure (changes with the filters) and a calculated column (fixed for each row).
* How to treat a sensitive factor like age: use it to see where risk sits, not to approve or reject loans.

---

## 📁 Repo Structure

```
banking-loan-default-risk-analytics/
├── images/
│   ├── page1_executive_overview.png
│   ├── page2_underwriting.png
│   ├── page3_demographics.png
│   └── page4_growth_trends.png
├── Banking Loan Default & Risk Analysis.pbix
├── Banking Loan Default & Risk Analysis.pdf
├── loan_default_queries.sql
└── README.md
```

## 🚀 How to Run

1. **Power BI:** download the `.pbix` file from the link at the top and open it with Power BI Desktop (free). No Power BI? Open the PDF dashboard from the link at the top.
2. **Power BI:** use the page tabs to explore the 4 pages, and the slicers on page 2.
3. **SQL:** download the Loan Default Prediction dataset from Kaggle, and import the CSV into SQL Server using the SSMS Import Flat File wizard (table name: `loan_default`).
4. **SQL:** open `loan_default_queries.sql` in SSMS and run it from the top. The `sp_rename` line is a one-time setup step and fails if run twice.
5. **SQL:** compare each query's output with the dashboard page named above it.

---

**Sahil Bhowad** | Data Analyst | Credit Risk Analytics | Mumbai | [LinkedIn](https://www.linkedin.com/in/sahil-bhowad-7a915934a/) | [GitHub](https://github.com/SahilBhowad)
