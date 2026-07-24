# WebScraper.io E-Commerce Scraper

A modular Python scraper using Requests + BeautifulSoup + lxml that discovers categories and subcategories on WebScraper.io's test e-commerce site, paginates through product listings, scrapes detail pages, deduplicates, normalizes prices, and exports clean CSV files with per-category statistics.

## What it does

Navigates `https://webscraper.io/test-sites/e-commerce/static`, discovers all categories/subcategories, paginates up to 10 pages per section, scrapes product title, price, description, rating, review count, specifications, and image URL from each detail page. Outputs two CSVs: `products.csv` (92 products) and `category_summary.csv` with per-subcategory stats. Includes rate limiting (0.5s delay) and encoding detection.

**Targets only the WebScraper.io test site — not a general-purpose e-commerce scraper.**

## Tech stack

Python 3.11+, requests, beautifulsoup4, lxml, pandas

## Setup

```bash
pip install uv
uv sync
uv run python src/main.py
```

Output goes to `data/products.csv` and `data/category_summary.csv`.

## Status

**Complete — academic project.** All scraping, parsing, deduplication, and export logic works. 92 products scraped across 2 categories and 4 subcategories. Created for T&T Quiz 1 at University of Central Punjab. Note: `validate_product_data()` in `utils.py` is defined but never called.