# 🍕 Pizza Sales Analysis — 2015

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7+-11557c?style=flat&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12+-4C72B0?style=flat&logo=seaborn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=flat&logo=googlecolab&logoColor=white)

> Exploratory data analysis of a US pizza restaurant's full-year 2015 transaction records — uncovering revenue patterns, peak order windows, and top-performing menu items.

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| 💰 Total Annual Revenue | **$817,860** |
| 🧾 Total Unique Orders | **21,350** |
| 🍕 Total Pizzas Sold | **49,574** |
| 💵 Average Order Value | **$38.31** |
| 🛒 Average Pizzas per Order | **2.32** |
| 🗂️ Menu Variants | **32 pizzas across 4 categories** |

---

## ❓ Business Questions

1. **When do customers order?** — Which days, hours, and months drive the most revenue?
2. **What are customers buying?** — Which categories, sizes, and individual pizzas perform best (and worst)?
3. **What's in the pizzas?** — Which ingredients are most critical to the supply chain?

---

## 🔍 Key Findings

**1. When customers order:**
- Friday is the busiest day at **$136,074 revenue** — 27% more than Monday
- Peak hours are **12:00–13:00** (lunch) and **17:00–19:00** (dinner), with a natural lull at 14:00–16:00
- July is the highest-revenue month (**$72,558**); October is the lowest (**$64,028**)

**2. What customers buy:**
- Classic pizzas lead revenue (**$220,053**), but all 4 categories are within ~$26k of each other
- Large is the most popular size (**18,956 units**), nearly 32% more than Medium
- Top earner: **The Thai Chicken Pizza ($43,434)**; bottom: **The Brie Carre Pizza ($11,589)**

**3. Ingredients:**
- **Garlic** (27,422 uses) and **Tomatoes** (26,601) appear in over half of all menu items

---

## 🗂️ Structure

```
pizza-sales-analysis/
├── data/
│   └── pizza_sales.csv       # 48,620 rows, 12 columns
├── notebook/
│   └── Pizza_Sales_Analysis.ipynb
└── README.md
```

---

## ⚙️ How to Run

Built and tested on **Google Colab** — no local setup needed.

1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `Pizza_Sales_Analysis.ipynb` via **File → Upload notebook**
3. Upload `pizza_sales.csv` to session storage (or mount Google Drive)
4. Run all cells — Pandas, Matplotlib, and Seaborn are pre-installed

---

## 📁 Dataset Schema

| Column | Type | Description |
|---|---|---|
| `pizza_id` | int | Unique row identifier |
| `order_id` | int | Order number (multiple rows per order) |
| `pizza_name_id` | str | Short code (e.g. `thai_ckn_l`) |
| `quantity` | int | Units per line item |
| `order_date` | date | Transaction date |
| `order_time` | time | Transaction time |
| `unit_price` | float | Price per pizza |
| `total_price` | float | Line total (unit × quantity) |
| `pizza_size` | str | S / M / L / XL / XXL |
| `pizza_category` | str | Classic / Supreme / Chicken / Veggie |
| `pizza_ingredients` | str | Comma-separated ingredient list |
| `pizza_name` | str | Full display name |