# Supplement Sales EDA

Exploratory data analysis of weekly supplement sales for 2020. The project takes a messy Excel export, cleans it, and uses it to answer business questions about revenue, platforms, discounts and returns.

## Dataset

**Raw:** [data/raw/dirty_supplement_sales_data_2020.xlsx](data/raw/dirty_supplement_sales_data_2020.xlsx)
**Cleaned:** [data/processed/clean_sales_data.csv](data/processed/clean_sales_data.csv) (3,000 rows, 1 Jan – 23 Dec 2020)

| Column | Description |
|---|---|
| `date` | Week of the sale |
| `product_category` | Sleep Aids, Vitamins, Immunity Boosters, Energy Drinks, Weight Loss, Protein |
| `product_name` | Product sold (e.g. ImmunoPro, MuscleMax, SlimFast, SuperVita) |
| `units_sold` | Units sold |
| `units_returned` | Units returned |
| `price` | Unit price (USD) |
| `discount_percentage` | Discount applied, in percent |
| `revenue` | `units_sold × price × (1 − discount_percentage / 100)` |
| `platform` | Instore, Online, Mobile App |
| `location` | Los Angeles, New York, Chicago, Houston, Phoenix |

## Cleaning steps

1. Standardize column names (lowercase, snake_case, `Discount (%)` → `discount_percentage`).
2. Fix data types: parse mixed-format dates, strip currency symbols from prices, convert negative `units_returned` values.
3. Drop duplicate rows.
4. Unify inconsistent categories:
   - Products: `Slim F@st` → `SlimFast`, `SuperV!ta` → `SuperVita`
   - Platforms: `In-Store` → `Instore`, `Mob App` → `Mobile App`, `onlien` → `Online`
   - Locations: `L.A.` → `Los Angeles`, `Chi-Town` → `Chicago`, `new york` → `New York`
5. Handle missing values. Where possible, a missing value in `revenue`, `price`, `units_sold` or `discount_percentage` is recalculated from the other three using the revenue formula above. Nulls that can't be recalculated are filled with the median.

## Business questions

- Which product categories generate the highest revenue weekly?
- What is the average revenue per unit sold across all platforms?
- Can optimizing discount rates improve units sold without significantly reducing revenue?
- Which platform consistently drives the most units sold and should be prioritized in marketing?

### Findings so far

- **Protein** is the strongest revenue-generating category week to week.
- **Online** has the highest revenue per unit sold.
- **Instore** has the highest total units sold.

The end of [notebooks/sales_project.ipynb](notebooks/sales_project.ipynb) has a list of further univariate, bivariate and multivariate practice questions.

## Project structure

```
.
├── data/
│   ├── raw/                     # Original messy Excel file
│   └── processed/               # Cleaned CSV outputs
├── notebooks/
│   ├── sales_project.ipynb      # Main notebook: full cleaning + EDA
│   ├── sales_morning.ipynb      # Morning-session walkthrough
│   ├── sales_evening.ipynb      # Evening-session walkthrough
│   └── sales.ipynb              # Earlier standalone version
└── Jupyter Notebook — generated with runcell.pdf   # PDF export of a notebook
```

## Getting started

Requires Python 3.

```bash
python3 -m venv edaenv
source edaenv/bin/activate
pip install pandas numpy matplotlib seaborn openpyxl jupyter
jupyter notebook notebooks/sales_project.ipynb
```

**Note:** The notebooks load the raw Excel file from absolute paths on the author's machine. Before you run one, change the `pd.read_excel(...)` path to:

```python
pd.read_excel("../data/raw/dirty_supplement_sales_data_2020.xlsx")
```
