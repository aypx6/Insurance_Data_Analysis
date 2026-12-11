# Prism Insurance Pvt. Ltd. — Power BI Dashboard

An interactive Power BI analytics dashboard for **Prism Insurance Pvt. Ltd.** analyzing policy portfolio performance, premium revenue, coverage exposure, customer demographics, and claim settlements.

## Dashboard Preview

![Prism Insurance Pvt. Ltd. Power BI Dashboard](assets/dashboard.jpg)

---

## Repository Structure

| File                                 | Description                                                                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DRAFT.pbix`                       | Power BI Desktop report file (built with the `Innovate` theme) containing the executive dashboard (`Page 1`) and a detailed record-level table (`Page 2`), modeled on `InsuranceData`. |
| `InsuranceData.csv`                | Primary policy and claims dataset (`10,004` raw rows representing `10,000` unique policies, customers, and claims after deduplication).                                                    |
| `Insurance+Customer+Feedback.xlsx` | Supplementary customer feedback workbook (`Sheet1`, `97` records with `Customer Name` and `Feedback` columns).                                                                         |
| `assets/dashboard.jpg`             | Screenshot preview of the main dashboard (`Page 1`).                                                                                                                                         |

---

## Key Metrics & Snapshot Insights

Based on the deduplicated dataset (`10,000` unique policies) shown in the dashboard:

- **Total Premium Amount:** `5.97M` (`5,974,060.08`)
- **Total Coverage Amount:** `600.33M` (`600,331,176.46`)
- **Total Claim Amount:** `16.90M` (`16,904,295.27`)
- **Customer Gender Split:** `5,000` Female / `5,000` Male (`10,000` total)
- **Policy Activity Status:** `5.81K` Active (`58.11%`) vs. `4.19K` Inactive (`41.89%`)
- **Premium by Policy Type:**
  - **Travel:** `2.5M` (`2,475,660.83`)
  - **Health:** `1.2M` (`1,199,727.04`)
  - **Auto:** `1.0M` (`959,623.10`)
  - **Life:** `0.7M` (`734,816.05`)
  - **Home:** `0.6M` (`604,233.06`)
- **Claims by Status:**
  - **Rejected:** `4.4K` (`4,354` records)
  - **Settled:** `3.4K` (`3,386` records)
  - **Pending:** `2.3K` (`2,260` records)
- **Claim Amount by Age Group:**
  - **Adult:** `8.8M`
  - **Elder:** `6.4M`
  - **Young Adult:** `1.7M`

---

## Dashboard Pages & Visuals (`DRAFT.pbix`)

### Page 1 — Executive Overview

- **Interactive Slicers:** Filter across `PolicyNumber`, `CustomerID`, and `ClaimNumber`.
- **KPI Cards:** High-level totals for `Premium Amount`, `Coverage Amount`, and `Claim Amount`.
- **Multi-Row Card:** Policyholder count split by `Gender`.
- **Bar Chart (`PremiumAmount by PolicyType`):** Ranks insurance lines by total premium collected.
- **Donut Chart (`Count of Active/Inactive Policies`):** Compares active vs. inactive policy share.
- **Ribbon Chart (`Number of Claims by ClaimStatus`):** Compares claim volume across `Rejected`, `Settled`, and `Pending`.
- **Area/Line Chart (`Claim Amount by Age Group`):** Highlights claim payouts across `Adult`, `Elder`, and `Young Adult` segments.
- **Matrix Table (`PolicyType` × `ClaimStatus`):** Summarizes `CoverageAmount` across policy types and claim statuses.

### Page 2 — Detailed Records View

- Full interactive table displaying all `15` modeled fields (`PolicyNumber`, `CustomerID`, `ClaimNumber`, `Age`, `Gender`, `CoverageAmount`, `PremiumAmount`, `PolicyEndDate`, `PolicyStartDate`, `PolicyType`, `ClaimStatus`, `ClaimDate`, `ClaimAmount`, `Age Group`, and `Active/Inactive`) for record-level inspection and drill-through.

---

## Dataset Overview

### `InsuranceData.csv`

- **Source Columns (13):** `PolicyNumber`, `CustomerID`, `Gender`, `Age`, `PolicyType`, `PolicyStartDate`, `PolicyEndDate`, `PremiumAmount`, `CoverageAmount`, `ClaimNumber`, `ClaimDate`, `ClaimAmount`, `ClaimStatus`
- **Derived Fields in Power BI:** `Age Group` (`Young Adult`, `Adult`, `Elder`) and `Active/Inactive`
- **Coverage & Date Ranges (Deduplicated):**
  - Age range: `18` to `87`
  - Policy Start Dates: `2023-07-14` to `2024-07-12`
  - Policy End Dates: `2024-07-14` to `2025-07-12`
  - Claim Dates: `2023-07-21` to `2025-07-08` (`5,646` records with non-null claim dates)
  - Note: `InsuranceData.csv` contains `10,004` rows with 4 duplicate `PolicyNumber` entries (`P1`, `P2`, `P4`); the Power BI model reflects the deduplicated `10,000` unique policies.

### `Insurance+Customer+Feedback.xlsx`

- **Columns (2):** `Customer Name`, `Feedback` (`97` qualitative customer feedback entries).

---

## Getting Started

1. **Prerequisites:** Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. **Clone the repository:**
   ```bash
   git clone https://github.com/aypx6/Insurance_Data_Analysis.git
   cd Insurance_Data_Analysis
   ```
3. **Open the report:** Double-click `DRAFT.pbix` to launch it in Power BI Desktop.
4. **Refresh data (if needed):** If Power BI prompts for the CSV file path, go to **Transform data → Data source settings**, update the `InsuranceData.csv` path to your local clone directory, and click **Refresh**.

