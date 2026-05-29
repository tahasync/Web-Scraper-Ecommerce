# 🛍️ E-Commerce Web Scraper

![Python](https://img.shields.io/badge/python-3.14+-blue?logo=python)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.14-green)
![Requests](https://img.shields.io/badge/Requests-2.32-orange)
![Pandas](https://img.shields.io/badge/Pandas-3.0-purple)

A modular Python web scraper built with **Requests** and **BeautifulSoup** that collects product information from the [WebScraper test e-commerce site](https://webscraper.io/test-sites/e-commerce/static). Features automatic category discovery, pagination handling, data cleaning, and CSV export.

---

## ✨ Features

- ✅ Automatic category & subcategory discovery
- ✅ Pagination handling across multiple pages
- ✅ Detailed product page scraping with error handling
- ✅ Data cleaning, price normalization & deduplication
- ✅ CSV export with per-category statistics
- ✅ Rate limiting for ethical scraping
- ✅ Modular architecture for easy extension

---

## 🛠 Tech Stack

- **Language:** Python 3.14+
- **Libraries:** requests, beautifulsoup4, pandas, lxml
- **Package Manager:** uv (or pip)
- **Parsing:** CSS Selectors via BeautifulSoup

---

## ⚡ Quick Setup

```bash
# Install uv (or use pip)
pip install uv

# Install dependencies
uv sync

# Run the scraper
uv run python src/main.py
```

CSV output will be generated in `data/`:
- `products.csv` — all scraped products
- `category_summary.csv` — statistics by subcategory

---

## 📁 Project Structure

```
Web.Scraper.for.E-Commerce.Site/
├── data/                          # Output CSV files
│   ├── products.csv
│   └── category_summary.csv
│
├── src/
│   ├── main.py                    # Entry point
│   └── scraper/
│       ├── crawler.py             # Website navigation & crawling
│       ├── parsers.py             # HTML parsing & extraction
│       ├── exporters.py           # CSV export
│       └── utils.py               # Utilities
│
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

---

## 📊 Data Fields

| Field | Description |
|-------|-------------|
| `category` | Top-level product category |
| `subcategory` | Product subcategory |
| `product_title` | Product name |
| `price` | Normalized numeric price |
| `product_url` | Link to product page |
| `image_url` | Product image URL |
| `description` | Product description |
| `rating` | Customer rating |
| `review_count` | Number of reviews |
| `spec` | Product specifications |
| `page_number` | Page where found |

---

## 📈 Sample Output

```
============================================================
Scraping Statistics
============================================================
Total Products: 92
Unique Categories: 2
Unique Subcategories: 4
Avg Price: 546.84
Min Price: 24.99
Max Price: 1799.0
Products with Description: 92
Avg Review Count: 7.1
============================================================
```

### `data/category_summary.csv`

```
category,subcategory,total_products,average_price,min_price,max_price
Computers,Home,3,948.63,484.23,1259.0
Computers,Laptops,59,660.76,295.99,1799.0
Computers,Tablets,21,232.04,69.99,603.99
Phones,Touch,9,400.66,24.99,899.99
```

---

## 👨‍💻 Author

**Muhammad Taha Naeem** — [muhamadtahanaeem.pro@gmail.com](mailto:muhamadtahanaeem.pro@gmail.com)  
University of Central Punjab · T&T Quiz 1 · 2026

---

*Built for educational purposes as part of Tools & Tech for Data Science.*
