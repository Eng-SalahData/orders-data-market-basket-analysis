# Orders Data Market Basket Analysis
### Customer Purchase Pattern Discovery Using Association Rule Mining

A complete, end-to-end data science project that applies **Market Basket Analysis (MBA)**
and **Association Rule Mining** to a retail orders dataset to uncover product relationships,
frequently purchased item combinations, and customer buying patterns — with actionable
business recommendations for cross-selling, bundling, and merchandising.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458.svg)
![mlxtend](https://img.shields.io/badge/mlxtend-Apriori%20%7C%20Rules-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## Project Overview

This project analyzes **9,994 order-line transactions** across **5,009 unique orders**
from a retail dataset spanning Furniture, Office Supplies, and Technology categories.
Using the **Apriori algorithm** and **association rule mining**, it identifies which
products are frequently purchased together, quantifies the strength of those
relationships, and translates the statistical findings into concrete business strategy.

**Business questions answered:**
- Which products are purchased together most often?
- Which product combinations have the strongest statistical relationship (lift)?
- What bundling, cross-selling, and merchandising strategies could increase average
  order value?

---

## Project Structure

```
market-basket-analysis/
├── README.md                          <- You are here
├── requirements.txt                   <- Python dependencies
├── data/
│   └── orders_data_market_basket_analysis.csv
├── notebooks/
│   └── market_basket_analysis.ipynb   <- Full analysis, step by step
├── src/
│   ├── __init__.py
│   ├── data_preprocessing.py          <- Loading, cleaning, transaction building
│   ├── basket_analysis.py             <- One-hot encoding, Apriori, association rules
│   └── visualization.py               <- Reusable plotting functions
└── images/
    └── *.png                          <- All generated charts (10 figures)
```

---

## Dataset Description

| Field | Description |
|---|---|
| `Order ID` | Unique identifier for each customer order (transaction) |
| `Order Date` | Date the order was placed |
| `Product ID` | Unique SKU identifier |
| `Category` | Top-level product category (Furniture, Office Supplies, Technology) |
| `Product Subcategory` | Product subcategory (17 distinct values, e.g. Binders, Paper, Phones) |
| `Sales` | Sales amount for the order line |
| `Quantity` | Units purchased |
| `Discount` | Discount applied |
| `Profit` | Profit for the order line |

**Key granularity decision:** `Product ID` contains 1,800+ unique SKUs across only ~2
line-items per order on average — too sparse for meaningful basket mining. This project
uses **`Product Subcategory`** (17 categories) as the "item" unit, which is standard
practice when SKU-level data is too granular to reveal cross-category patterns.

---

## Methodology

1. **Data Cleaning** — removed duplicates, dropped rows with missing critical
   identifiers, parsed dates, filtered out invalid transactions (zero/negative
   quantity or sales).
2. **Transaction Construction** — collapsed order-line data into one row per order
   containing the distinct set of subcategories purchased.
3. **Basket Matrix** — one-hot encoded transactions into a boolean transaction × item
   matrix (5,009 transactions × 17 items).
4. **Frequent Itemset Mining** — applied the **Apriori algorithm** (`min_support = 0.01`)
   to discover itemsets that co-occur more often than chance.
5. **Association Rule Mining** — generated rules scored by **support**, **confidence**,
   and **lift**.
6. **Advanced Filtering** — applied data-driven thresholds (`confidence >= 0.15`,
   `lift >= 1.0`) calibrated to this dataset's actual distribution (see notebook Step 8
   for why the textbook `confidence > 0.5` threshold doesn't apply here).
7. **Visualization & Business Insights** — translated findings into 10 charts and a set
   of stakeholder-ready recommendations.

---

## Key Findings

- **Binders** and **Paper** are the most purchased subcategories and anchor most of the
  strongest association rules.
- Two natural product clusters emerged:
  - **Office restocking cluster:** Binders, Paper, Storage, Fasteners, Labels
  - **Workspace setup cluster:** Furnishings, Phones, Storage
- Lift values top out around **1.24**, which is expected and realistic for a
  small-basket, non-grocery retail dataset — not a modeling shortfall.

### Top 10 Association Rules (by Lift)

| Antecedent(s) | Consequent | Support | Confidence | Lift |
|---|---|---|---|---|
| Binders, Paper | Storage | 0.0106 | 0.193 | 1.24 |
| Binders, Paper | Phones | 0.0108 | 0.196 | 1.21 |
| Paper, Phones | Binders | 0.0108 | 0.309 | 1.17 |
| Fasteners | Paper | 0.0118 | 0.274 | 1.15 |
| Binders, Phones | Paper | 0.0108 | 0.271 | 1.14 |
| Labels | Storage | 0.0122 | 0.176 | 1.14 |
| Paper, Storage | Binders | 0.0106 | 0.298 | 1.13 |
| Binders, Storage | Paper | 0.0106 | 0.266 | 1.12 |
| Fasteners | Binders | 0.0124 | 0.288 | 1.10 |
| Appliances | Binders | 0.0260 | 0.288 | 1.10 |

*(Full rule set with 24 filtered rules is available in the notebook, Step 8.)*

---

## Visualizations

| Chart | Description |
|---|---|
| `01_basket_size_distribution.png` | Distribution of items per order |
| `02_top_products_bar.png` | Product subcategories ranked by frequency |
| `03_category_pie.png` | Share of order lines by top-level category |
| `04_itemset_length.png` | Count of frequent itemsets by length |
| `05_top_selling_products.png` | Top-selling subcategories |
| `06_frequent_itemsets.png` | Top 15 frequent itemsets by support |
| `07_support_vs_confidence.png` | Support vs. Confidence scatter (bubble = lift) |
| `08_lift_distribution.png` | Distribution of lift across all rules |
| `09_top_rules.png` | Top 10 rules ranked by lift |
| `10_network_graph.png` | Product relationship network graph |

---

## Business Recommendations

1. **Cross-sell Binders** at checkout for customers buying Paper, Phones, Furnishings,
   Appliances, or Storage — it's the most common "also-bought" item across clusters.
2. **Bundle office essentials** — Paper, Binders, Fasteners, and Labels into an
   "Office Essentials Kit" to raise average order value.
3. **Create a "New Office Setup" bundle** combining Furnishings, Phones, and Storage
   for customers outfitting a workspace.
4. **Cross-merchandise Technology and Office Supplies** — these categories co-occur more
   than random chance predicts, so joint promotions should outperform single-category
   campaigns.
5. **Use mined rules to power "frequently bought together" recommendations** online,
   prioritized by lift and confidence.

---

## Technologies Used

- **Python 3.10+**
- `pandas`, `numpy` — data manipulation
- `matplotlib`, `seaborn` — visualization
- `mlxtend` — Apriori algorithm & association rule mining
- `networkx` — product relationship network graph
- `Jupyter Notebook` — analysis environment

---

## How to Run

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd market-basket-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook notebooks/market_basket_analysis.ipynb
```

The `src/` modules can also be imported directly for use outside the notebook:

```python
import sys
sys.path.append("src")

from data_preprocessing import load_data, clean_orders_data, build_transactions
from basket_analysis import encode_basket_matrix, mine_frequent_itemsets, generate_association_rules

df = load_data("data/orders_data_market_basket_analysis.csv")
clean_df = clean_orders_data(df)
transactions = build_transactions(clean_df)
basket_matrix = encode_basket_matrix(transactions)
frequent_itemsets = mine_frequent_itemsets(basket_matrix, min_support=0.01)
rules = generate_association_rules(frequent_itemsets)
```

---

## Future Improvements

- Incorporate a true `Customer ID` field to analyze repeat-purchase behavior over time.
- Mine rules at the SKU level within high-volume subcategories for finer-grained
  recommendations.
- Experiment with **FP-Growth** for faster mining at scale.
- Incorporate `Order Date` to detect seasonal/time-varying purchase patterns.

---

## License

This project is available under the MIT License. The dataset is used for educational
and portfolio purposes.
