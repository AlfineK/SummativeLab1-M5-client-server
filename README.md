# Retail Inventory Admin Portal

A full-stack retail inventory management system that lets you track stock levels, set product prices, and look up real product details (brands, categories, and ingredients) using the OpenFoodFacts public API—complete with an offline backup database so it works even without an internet connection.

## This project comes with three main parts

* Flask Backend API (app.py) – Handles storing inventory data in memory, processing updates, and fetching external product data.

* React Web Dashboard (App.jsx) – A clean browser interface for viewing, adding, editing, and deleting products.

* Interactive Terminal CLI (cli.py) – A menu-driven command-line tool for managing inventory straight from your terminal.

## Features

* View Inventory: See all products in stock, total item counts, quantities, and formatted prices.

* Smart Product Lookup: Search by barcode (e.g., 3017620422003) or product name to automatically fill in brand and category details from OpenFoodFacts (falls back to a built-in mock database if offline).

* Full CRUD Operations: Create new products, update prices/quantities, and delete items through either the web app or the terminal CLI.

* Pre-Loaded Starter Stock: Starts with 3 sample items (Silk Organic Almond Milk, Nutella Hazelnut Spread, and Oatly Barista Edition) so you can test features right away.

## Project Structure

```bash
├── backend/                 # Python Flask API & CLI
│   ├── app.py               # Main Flask server & API routes (runs on port 5555)
│   ├── cli.py               # Terminal menu client to interact with the API
│   ├── product.py           # Product data model class
│   ├── mock_db.py           # Starter inventory & offline OpenFoodFacts fallback data
│   └── requirements.txt     # Python dependencies
│
└── frontend/                # React + Vite Web Portal
    ├── index.html           # Main HTML entry point
    ├── package.json         # Node/React dependencies & scripts
    └── src/
        ├── main.jsx         # React root renderer
        ├── App.jsx          # Main UI component & API calls
        └── App.css          # Portal styling
```

## Prerequisites

Before running this project, make sure you have the following installed on your computer:

Python 3.8+

Node.js (v18+) & npm

## How to Run the Project

Because this is a full-stack app, you will run the Backend and Frontend in separate terminal windows.

Create and activate the virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

1. Start the Backend Server (Flask)

Open a terminal in your backend folder and install the required Python packages.

```bash
pip install -r requirements.txt
```

Start the Flask server.

```bash
python3 ./server/app.py
```

The API will start running at [http://127.0.0.1:5555](http://127.0.0.1:5555). Leave this terminal open!

2.Start the Web Frontend (React)

Open a second terminal in your frontend folder, install dependencies, and start the development server.

```bash
cd ./client/client/src/
npm install
npm run dev
```

Open the local URL shown in your terminal (usually <http://localhost:5173>) in your browser to use the Retail Inventory Admin Portal.

3.(Optional) Use the Terminal CLI

If you prefer managing your inventory from the command line instead of the browser, open a third terminal (while app.py is still running) and run:

```bash
python3  ./server/cli.py
```

Follow the numbered on-screen prompts (0–5) to add, view, update, delete, or search for products.

## API Endpoints Reference

If you want to test the backend directly with tools like Postman or Insomnia

## API Endpoints

Base URL: `http://127.0.0.1:5555`

| Method | Endpoint | Description | Request Body / Query Params |
| :--- | :--- | :--- | :--- |
| `GET` | `/inventory` | Get a list of all items currently in stock | *None* |
| `GET` | `/inventory/<id>` | Get details for a single item by its ID | *None* |
| `POST` | `/inventory` | Add a new product to the inventory | JSON Body — Required: `product_name`, `barcode`; Optional: `quantity`, `price`, `brands`, `categories`, `ingredients_text` |
| `PATCH` | `/inventory/<id>` | Update an existing item's details | JSON Body — Optional: `product_name`, `barcode`, `quantity`, `price`, `brands`, `categories` |
| `DELETE` | `/inventory/<id>` | Remove a product from the inventory | *None* |
| `GET` | `/external/lookup` | Search OpenFoodFacts (or mock database) for product metadata | Query Params: `barcode` and/or `name` |