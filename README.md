# Amazon Competitor Analytics

**Amazon Competitor Analytics** is a **Streamlit web application** that enables users to scrape product information from Amazon using an ASIN, ZIP/postal code, and domain. The app displays key product details such as images, price, brand, and URL, and provides the ability to start competitor analysis. It is designed to give e-commerce sellers, analysts, and marketers a simple interface to gather insights on products and their competition.

## Features

- Input ASIN, ZIP/Postal Code, and Amazon domain to scrape product details.
- Displays product title, brand, price, currency, images, and URL.
- Provides a “Start analyzing competitors” option for further market research.
- Clean, user-friendly interface with structured product cards.

## Requirements

- Python 3.9+
- Libraries: `streamlit`, `requests`, `Pillow`  
- Local modules: `src/oxylabs_client.py` (scraping) and `src/bd.py` (database, optional)

Install dependencies:

```bash
pip install streamlit requests Pillow# Web-Scraping-part-1
# Web-Scraping-main
