# RioCan Buildings Scraper

https://www.riocan.com/English/our-properties/leasing/all-properties/

This project scrapes building information from the RioCan properties website and exports the data to both **Excel** (local) and **JSON** (for GitHub). It's built using Python with `requests` and `pandas`.

## Features

- Fetch property data using RioCan API.
- Extract fields:
  - Owner
  - Address
  - GLA
  - Tenants
  - Contact Name
  - Contact Number
- Export data:
  - `Excel (.xlsx)` → for local use
  - `JSON (.json)` → easy to push to GitHub
- Ready to extend for other property websites.

## Requirements

- Python 3.8+
- Packages:
  ```bash
  pip install requests pandas openpyxl
  ```
