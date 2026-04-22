# SuperStore Sales Analysis

Exploratory data analysis of a global retail SuperStore dataset (2011–2014)
using Python, pandas, matplotlib and seaborn.

## Dataset
- 51,290 orders across 7 global markets
- 22 columns covering sales, profit, shipping, customers and products
- Date range: January 2011 — December 2014

## Analysis Sections
1. **Sales & Revenue Trends** — YoY and quarterly growth patterns
2. **Profit & Loss** — margins, discount impact, loss-making products
3. **Geographic Performance** — markets, countries, regions
4. **Shipping & Logistics** — ship modes, delivery days, order priority
5. **Customer Segmentation** — segments, category heatmap, growth trends

## Key Findings
- Revenue grew 90% from $2.26M (2011) to $4.30M (2014)
- 22% of orders carry discounts above 20% — directly causing losses of up to $99 per order
- Tables is the only loss-making sub-category at -$64K despite $757K in revenue
- EMEA is the weakest market at 5.4% margin vs 11.6% company average
- Canada has the highest margin at 26.6% despite low order volume
- Home Office is the fastest growing customer segment at +119.5% (2011–2014)
- Technology is the most profitable category across all customer segments at 14% margin

## Business Recommendations
| Priority | Recommendation |
|----------|---------------|
| 1 | Cap discounts at 20% company-wide to stop per-order losses |
| 1 | Promote Technology products across all segments |
| 1 | Investigate EMEA cost structure urgently |
| 1 | Target Home Office segment for customer acquisition |
| 2 | Review Tables sub-category pricing or phase out |
| 2 | Set maximum 4-day SLA for Low priority orders |
| 3 | Audit First Class shipping costs vs Second Class |

## Tech Stack
- Python 3.11.9
- pandas
- matplotlib
- seaborn
- Jupyter Notebook
- Git & GitHub

## Project Structure
superstore-analysis/
├── data/
│   └── SuperStoreOrders.csv
├── charts/
│   ├── 01_sales_trends.png
│   ├── 02_profit_loss.png
│   ├── 03_geographic.png
│   ├── 04_shipping.png
│   └── 05_segmentation.png
├── main_project.ipynb
├── .gitignore
└── README.md

## How to Run
1. Clone the repository
```bash
git clone https://github.com/abhijithmvijayan2307-hub/superstore-analysis.git
cd superstore-analysis
```

2. Create and activate virtual environment
```bash
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies
```bash
pip install pandas matplotlib seaborn jupyter ipykernel
```

4. Launch Jupyter notebook
```bash
jupyter notebook main_project.ipynb
```