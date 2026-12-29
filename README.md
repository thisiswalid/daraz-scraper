# Daraz Product Scraper — 2,000 Products to Clean CSV

A Python scraper that collects product data from Daraz search results and saves it as a clean, organized CSV file — no duplicates.

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![Playwright](https://img.shields.io/badge/Playwright-browser%20automation-green)
![Output](https://img.shields.io/badge/Output-CSV%20%2F%20Excel-orange)

![Searching Daraz automatically](images/img-search.png)

## What it does

- Searches a keyword on Daraz (for example: `fashion`)
- Goes page by page automatically, like a real user
- Collects up to **2,000 products** in one run
- Saves everything to a clean CSV file, ready to open in Excel or Google Sheets

## Data collected

| Field | Example |
|---|---|
| Title | Product name |
| Price | ৳ 1,250 |
| Image | Product image link |
| Location | Seller location |

## How it works

1. Opens Daraz in a real browser with Playwright
2. Types the search keyword character by character, with natural pauses
3. Scrolls each page slowly, then moves to the next page
4. Reads the product title, price, image, and location from every card
5. Stops when the target count is reached and writes the CSV file

The scraper uses human-like behaviour — random waits, natural typing, slow scrolling, and rotating user agents — so the website sees normal browsing, not a robot hammering pages.

## Result

One run collected **2,000 fashion products** from 50 pages into a single CSV file:

```text
Page 50 | Total 2000
Done: 2000 products collected
```

![Scraper running page by page](images/img-terminal.png)

![Clean CSV output in Excel](images/img-csv.png)

## Tech stack

- **Python** — main language
- **Playwright** — browser automation
- **CSV** — clean data output (opens in Excel / Google Sheets)

## Also possible

- Any keyword or category, not just fashion
- More fields: rating, reviews, discount, product link
- Price and stock monitoring with instant alerts on Telegram, email, or WhatsApp
- Data delivered as an API instead of a file

## Note

This project collects only public data that anyone can see on the website. It does not bypass logins or CAPTCHAs.

---

Built by **Md. Walid Hosen** — Python Web Scraping and Automation
