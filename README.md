# Global-Movie-Financials-End-to-End-Box-Office-P-L-Dashboard-Excel-Power-Pivot-DAX-
# Global Cinema & Studio P&L Analysis (Bollywood vs. Hollywood)

An end-to-end financial and relational data modeling project built in **Microsoft Excel** using **Power Query**, **Power Pivot**, and **DAX**. This analysis evaluates box office performance, studio profitability, return on investment (ROI), and IMDb audience reception across major Bollywood and Hollywood productions.

---

## Final Report Preview

[![Final Studio P&L Report](<movies_All_Studio_P&L Final Report.png>)](<movies_All_Studio_P&L Final Report.pdf>)

---

## Project Overview

Entertainment studios operate across vastly different production scales, currencies, and regional markets. This project consolidates fragmented movie metadata, cast rosters, language mappings, and raw multi-currency box office figures into a unified **Star/Snowflake relational data model** to answer key business questions:

- Which production studios generate the highest absolute profit versus the highest percentage ROI?
- How do Bollywood and Hollywood compare in budget efficiency and profit margins?
- Does higher production spending or commercial box office success correlate with stronger IMDb ratings?

---

## Data Model & Architecture

The workbook connects **5 core relational tables** inside the Excel Power Pivot Data Model:

- **`movies` (Dimension / Core Table):** Contains 39 unique titles (41 rows prior to deduplication) with release year, industry classification (`Bollywood` vs. `Hollywood`), production studio, IMDb rating, and `language_id`.
- **`financials` (Fact Table):** Stores production budgets and box office revenues recorded in mixed currencies (`INR`, `USD`) and units (`Millions`, `Billions`).
- **`languages` (Dimension Table):** Maps `language_id` across 8 regional and international languages (Hindi, Telugu, Kannada, Tamil, English, French, Bengali, Gujarati).
- **`actors` (Dimension Table):** Profiles 67 actors along with birth years.
- **`movie_actor` (Bridge Table):** Resolves the many-to-many relationship between movies and cast members (85 mappings).

---

## Data Preparation & Transformation (Power Query & Calculated Columns)

Before building P&L reports, raw tables required standardization and cleaning:

1. **Key Extraction & Deduplication:** Split combined `movie_id_title` strings (e.g., `101:K.G.F: Chapter 2`) into clean `movie_id` primary keys and movie titles, and handled duplicate entries (such as *Parasite* and *Thor: Love and Thunder*).
2. **Unit Standardization:** Normalized figures reported in `Billions` (e.g., ₹12.5B for *K.G.F: Chapter 2*, ₹12.0B for *RRR*) into `Millions` so all financial records share a consistent scale.
3. **Currency Conversion (INR to USD):** Converted Indian Rupee (`INR`) budgets and revenues into standardized **USD Millions (`$_mi`)** (using a conversion factor of 80 INR = 1 USD) to enable apples-to-apples comparisons between Bollywood and Hollywood studios.

---

## DAX Measures & Financial Metrics

Custom **DAX** measures were created in Power Pivot to drive dynamic PivotTable reporting:

- **Total Revenue (`Revenue $_mi`):** `SUM(financials[revenue_usd_mi])`
- **Total Budget (`Budget $_mi`):** `SUM(financials[budget_usd_mi])`
- **Net Profit (`Profit $_mi`):** `[Revenue $_mi] - [Budget $_mi]`
- **Profit / Loss % (ROI):** `DIVIDE([Profit $_mi], [Budget $_mi], 0)`
- **Average IMDb Rating:** `AVERAGE(movies[imdb_rating])`

---

## Key Business Insights

- **Overall Portfolio Performance:** Across all tracked productions, total revenue reached **$19,589.26M** against a combined budget of **$3,302.46M**, yielding **$16,286.81M** in net profit (**493.2% overall ROI**).
- **Hollywood Revenue Leaders:** **Marvel Studios** dominated total box office volume with **$9,054.60M** in revenue and **$7,065.90M** in profit (355.3% ROI), followed by **20th Century Fox** ($2,847.00M revenue; 1,101.3% ROI) and **Paramount Pictures** ($2,493.00M revenue; 1,103.2% ROI).
- **Bollywood High-ROI Outliers:** While operating on smaller budgets, Indian studios achieved exceptional percentage returns—led by **Zee Studios** (**1,263.6% ROI**, $39.49M profit on a $3.13M budget) and **Hombale Films** (**1,150.0% ROI**, $143.75M profit on a $12.50M budget). **Vinod Chopra Films** led Bollywood in total profit at **$200.50M** (668.3% ROI).
- **Critical Acclaim vs. Box Office:** High-budget blockbusters drove the largest dollar profits (*Avatar* at $2,610M profit, *Avengers: Endgame* at $2,398M profit), whereas top IMDb-rated films (*The Shawshank Redemption* at 9.3, *The Godfather* at 9.2, *The Dark Knight* at 9.0) spanned both modest and large production budgets.

---

## Repository Structure

```text
├── movies_power_pivot_Project.xlsx   # Complete Excel workbook with Data Model, DAX measures & PivotTables
├── movies_All_Studio_P&L Final Report.pdf         # Exported Studio-wise P&L summary report
├── movies_All_Studio_P&L Final Report.png                  # Final Studio P&L report preview
└── README.md                         # Project documentation
