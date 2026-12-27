# Confirmili

An AI assistant that helps online shops answer customers and confirm their orders.

## Problem

Shop staff can't answer customers around the clock. Customers who write outside
working hours may wait a long time just to learn whether an item is available.
Manual handling can also lead to orders being processed out of arrival order.

## Users

- **Customers** who want to check products and place orders.
- **Shop owners** who want to receive and follow those orders.

## What the MVP does

1. The customer sends a text message in Darija (Arabizi), French or English.
2. The assistant searches the shop's database for the product.
3. If the product isn't sold by the shop, it says so.
4. If the requested variant is out of stock, it says so and can suggest
   another color or size.
5. If it is available, the assistant asks for any missing details and shows
   the product, color, size, quantity and price.
6. The customer confirms or refuses. If they refuse, nothing changes.
7. If they confirm, the application checks the stock again, saves the order
   and updates the stock.
8. The order is then copied to Google Sheets for the shop staff.

Version 1 will start with a web chat, then add Messenger and WhatsApp.

## Not in the MVP

- Voice messages and voice calls
- TikTok and Instagram
- n8n automations

## Status

Design in progress. Development is starting.


## Project structure

```
Confirmili/
├── backend/
│   ├── src/
│   │   ├── agent/        # conversation workflow, LLM calls, RAG, text-to-SQL
│   │   ├── api/          # FastAPI routes
│   │   └── db/           # database connection, table classes, transactions
│   ├── tests/            # automated tests
│   └── pyproject.toml    # Python dependencies and project settings
├── data/
│   ├── sample_data/      # example products used to fill the database
│   └── test_data/        # test questions with their expected results
├── frontend/             # web chat
├── .env                  # the virtual env
├── .gitignore            # files Git must not track
└── README.md
```
