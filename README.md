# HR Analytics & Workforce Intelligence Dashboard

An interactive 3-page **Power BI** report analyzing workforce structure, employee engagement and performance, and training investments across **3,000 employees** and **$1.68M** in total training expenditure.

---

## Repository Contents

- **Power BI Report (`.pbix`):** Interactive multi-page dashboard (`Workforce Overview`, `Engagement & Performance Analysis`, and `Training Analysis`) with slicers and page navigation.
- **Executive Report (`.pdf`):** Detailed findings, data reconciliation notes, and actionable HR recommendations.
- **Dashboard Export (`.pdf`):** Snapshot export of the dashboard pages.
- **Star Schema:** Dimensional data model structuring fact and dimension tables for clean reporting and DAX calculations.

---

## Key Highlights

- **Workforce Overview:** Tracks **3,000** employees (**1,467** active, **1,447** terminated), **48.23%** attrition vs. **48.9%** retention, departmental headcount (`Production` at **2.0K**), contract classifications (`Temporary`, `Full-Time`, `Part-Time`), gender breakdown, and hiring trends.
- **Engagement & Performance Analysis:** Evaluates average employee rating (**2.97**), engagement (**2.94**), work-life balance (**2.99**), and satisfaction (**3.02**), alongside department comparisons, pay zones (`Zone A`, `Zone B`, `Zone C`), and performance tiers (`Fully Meets` at **78.7%**).
- **Training Analysis:** Summarizes **$1.68M** in total training spend across **3K** trainings, division costs (`Field Operations` at **$0.45M**), job function breakdown (**$814.30K** across `Laborer`, `Technician`, `Engineer`, and `Foreman`), top programs, and top trainers.

---

## Data Notes & Caveats

- **Status Reconciliation:** Active (**1,467**) and terminated (**1,447**) employees sum to **2,914** out of **3,000** total employees (an **86**-employee variance, which also explains why **48.23%** attrition and **48.9%** retention sum to **97.13%**).
- **Training Spend Breakdown:** Total training cost is **$1.68M**, while the job function breakdown visual reflects **$814.30K** across its tracked roles.
- **Rounding:** Values rounded to one decimal place in thousands (`K`) may display as `0.0K` for smaller groups.

---

## How to Run

1. **Install Power BI Desktop:** Download and install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. **Clone or Download the Repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/hr-analytics-powerbi-dashboard.git](https://github.com/YOUR_USERNAME/hr-analytics-powerbi-dashboard.git)
