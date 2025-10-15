# 🧠 Financial Named Entity Recognition (NER) using spaCy

This project demonstrates how to build a **custom Named Entity Recognition (NER)** model for **financial texts** — identifying entities such as **company names, stock symbols, market indexes, and stock exchanges** — using the `spaCy` NLP library and real-world datasets.

---

## 📘 Overview

The script:

1. Loads **financial datasets** containing:
   - Stock symbols and company names  
   - Major market indexes  
   - Global stock exchanges  
2. Builds **custom entity patterns** for `spaCy`’s `EntityRuler` component.  
3. Uses these patterns to **detect financial entities** in sample financial news articles.  
4. Outputs recognized entities and their labels (e.g., `COMPANY`, `STOCK`, `INDEX`, `STOCK_EXCHANGE`).  

This approach is ideal for **financial NLP tasks** such as:
- News analytics  
- Information extraction  
- Sentiment analysis  
- Data enrichment for trading or research systems  

---

## 🧩 Entity Labels

| Label | Description |
|-------|--------------|
| `STOCK` | Stock ticker symbols (e.g., `AAPL.O`, `KR.N`) |
| `COMPANY` | Company names (e.g., `Apple`, `Kroger Co`) |
| `INDEX` | Stock market indexes (e.g., `S&P 500`, `Dow Jones Industrial Average`) |
| `STOCK_EXCHANGE` | Stock exchange names or codes (e.g., `NYSE`, `NASDAQ`, `XASX`) |

---

## 📂 Dataset Requirements
Place your TSV data files inside a `data/` directory:
data/

├── stocks.tsv

├── indexes.tsv

└── stock_exchanges.tsv

---

## 🎥 Tutorial Reference
This project was **inspired by the tutorial by Dr. William Mattingly**:  
🔗 [Natural Language Processing with spaCy & Python – Course for Beginners](https://www.youtube.com/watch?v=dIUTsFT2MeQ)
