# Brand Market Share in Amazon Cleaning Supplies

**IE6600: Computation and Visualization for Analytics** | Northeastern University | Spring 2026

**Team:** Billy Saputra | Ladityarsa Ilyankusuma

---

## Project Overview

This project analyzes brand competition on Amazon's cleaning supplies category using 9,994 unique products scraped from Keepa.com. We built an interactive six-dashboard Tableau workbook that maps demand, price, portfolio, and revenue across 2,452 brands, answering the question: **who wins the cleaning supplies market on Amazon and why?**

Key output: a published Tableau Public dashboard with two advanced interactive components (Top N parameter slider, global brand filter) that recompute all panels in real time.

---

## Repository Contents

```
.
├── README.md                                       # this file
├── KeepaExport-2026-04-13-ProductFinder_1.xlsx     # Keepa export batch 1 (5,000 rows)
├── KeepaExport-2026-04-13-ProductFinder_2.xlsx     # Keepa export batch 2 (5,000 rows)
└── (notebook hosted on Google Drive, see below)
```

### Data Files

Both Excel files are direct exports from Keepa.com Product Finder for the Amazon US Cleaning Supplies category on **April 13, 2026**. Keepa limits each export to 5,000 rows, which is why the data was split across two files. After combining and deduplicating on ASIN, the final dataset contains **9,994 unique products** across **179 raw columns**.

| File | Rows | Size | Description |
|---|---|---|---|
| `KeepaExport-2026-04-13-ProductFinder_1.xlsx` | 5,000 | ~7.7 MB | First Keepa export batch |
| `KeepaExport-2026-04-13-ProductFinder_2.xlsx` | 5,000 | ~6.5 MB | Second Keepa export batch |

### Notebook

The main Python notebook lives on Google Drive, not in this repo, because it is designed to run directly in Google Colab with the two Keepa Excel files mounted from Drive.

**Notebook filename:** `milestone_eda_real_data_final.ipynb`

**Notebook location on Google Drive:**
```
/content/drive/MyDrive/Project Milestone/milestone_eda_real_data_final.ipynb
```

The notebook is organized into 8 sections:

1. **Setup** — install libraries, define the shared brand color palette
2. **Load and Combine Data** — auto-detect path, mount Google Drive, combine both Keepa files, deduplicate on ASIN
3. **Select Columns** — pick the 25 fields aligned to research questions from the 179-column raw export
4. **Exploratory Data Analysis** — missing value map, dataset overview, price and rank distributions, correlation heatmap
5. **Data Wrangling** — brand normalization, subcategory parsing, four-group missing value strategy, demand and market share computation, Tableau export to `amazon_cleaning_supplies_clean.xlsx`
6. **Dashboard Charts** — six final chart panels using consistent brand colors
7. **Unified Interactive Dashboard** — combined widget with filters that update all 6 panels in real time
8. **Summary** — known limitations and next steps

The Tableau export step in Section 5 produces a single clean Excel file (`amazon_cleaning_supplies_clean.xlsx`) which is the data source for the published Tableau dashboard.

---

## Methodology

**Demand Proxy** following Bach et al. (2025):
```
demand(i) = 1 / Sales Rank: 90-day avg.
```

**Brand-Level Market Share**:
```
Market Share(B) = Σ demand(i ∈ B) / Σ demand(i, all brands)
```

**Estimated Monthly Revenue** calibrated to Jungle Scout benchmark for the Home and Kitchen category:
```
Est. Monthly Revenue(B) = Σ [ (475,000 / rank^0.85) × price ]
```

Parameters:
- `k = 475,000` calibrated from Jungle Scout (2025) benchmark: BSR 100,000 ≈ 30 units/month
- `a = 0.85` power law exponent from Chevalier & Goolsbee (2003)

See Section 3 of the final report for full derivations and limitations.

---

## How to Run

### Option 1: Google Colab (recommended)

1. Add the shared **Project Milestone** folder to your Google Drive (right-click the folder under "Shared with me" → Organize → Add shortcut → My Drive)
2. Open `milestone_eda_real_data_final.ipynb` in Colab
3. Run all cells sequentially. The notebook auto-detects your Google account and loads the correct Drive path.

The notebook uses this account-aware path detection logic:

```python
PATH_MAP = {
    'saputra.b@husky.neu.edu': ['/content/drive/MyDrive/Project Milestone'],
    'imawan.l@husky.neu.edu':  ['/content/drive/MyDrive/Project Milestone'],
}
```

### Option 2: Local Python

If you want to run locally, download both Excel files from this repo and update the file paths near the top of Section 2:

```python
FILE_1 = 'path/to/KeepaExport-2026-04-13-ProductFinder_1.xlsx'
FILE_2 = 'path/to/KeepaExport-2026-04-13-ProductFinder_2.xlsx'
```

**Required Python libraries:**

```bash
pip install pandas numpy plotly ipywidgets openpyxl
```

---

## Tableau Dashboard

The interactive dashboard is hosted on Tableau Public. It contains six linked pages navigated by a top bar:

| Page | Content |
|---|---|
| Overview | Background, problem statement, KPI tiles |
| Data Source | Keepa.com documentation and export details |
| Demand & Price | Top selling brands and average price comparison |
| Portfolio & Revenue | Product type mix and estimated revenue treemap |
| Brand Positioning | Price vs rating and video engagement charts |
| Key Findings | Summary insights and recommendations |

Two persistent global filters apply to all six pages: a Top N parameter slider (5, 10, 15) and a brand multi-select dropdown.

**Tableau Public link:** https://public.tableau.com/app/profile/ladityarsa.ilyankusuma.imawan/viz/final_project_17769800496090/DashboardOverview

---

## Key Findings

1. Amazon Basics dominates with 32.84% demand share at the lowest average price ($14.75)
2. Top 4 brands control 76% of total estimated demand
3. Premium pricing does not guarantee demand (Bissell: $30.19 price, under 2% share)
4. Total estimated monthly market revenue: $31.3 million
5. No clear correlation between video investment and market share

---

## References

- Bach, P., Chernozhukov, V., Klaassen, S., Spindler, M., Teichert-Kluge, J., & Vijaykumar, S. (2025). *Adventures in Demand Analysis Using AI.* arXiv:2501.00382
- Chevalier, J. & Goolsbee, A. (2003). Measuring Prices and Price Competition Online. *Quantitative Marketing and Economics*, 1(2), 203–222
- Jungle Scout. (2024). *The State of the Amazon Seller 2024.* Jungle Scout
- Jungle Scout. (2025). *Amazon Best Sellers Rank Guide: Home and Kitchen category.* junglescout.com
- Munzner, T. (2014). *Visualization Analysis and Design.* CRC Press
- Keepa GmbH. (2026). Product Finder Export, Amazon.com Cleaning Supplies

---

## AI Tool Disclosure

This project used Claude (Anthropic) for assistance with Python notebook structure, Tableau step-by-step guidance, and report drafting. All analytical decisions, formula derivations, and dashboard design choices were made by the project team. All AI-generated content was reviewed and validated before incorporation, in compliance with the course AI Use Policy.

---

## Contact

- **Billy Saputra** — saputra.b@husky.neu.edu
- **Ladityarsa Ilyankusuma** — imawan.l@husky.neu.edu
