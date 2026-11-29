# Data Dashboard

A command-line store management dashboard built with Python and SQLAlchemy. It connects to a SQL database, displays store and sales statistics, and lets users add products or place orders.

![Dashboard screenshot](Screenshot%202026-11-16%20013301.png)

## Features

- View store totals for users, products, and orders
- Show the product catalog and available stock
- Identify the top three customers
- Display low-stock products
- Calculate revenue by product
- Find users without orders
- Add new products with validated input
- Place orders while automatically reducing stock
- Use database transactions to keep order and inventory updates consistent

## Requirements

- Python 3.8 or later
- PostgreSQL or another SQLAlchemy-compatible database
- A database containing `users`, `products`, and `orders` tables

The required Python packages are listed in [`requirements.txt`](requirements.txt).

## Installation

1. Clone the repository:

```bash
git clone https://github.com/knnat7-lang/data_dashboard.git
cd data_dashboard
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Set the `DATABASE_URL` value to a SQLAlchemy database URL:

```dotenv
DATABASE_URL=postgresql://username:password@localhost:5432/database_name
```

The database must provide the following columns:

- `users`: `id`, `email`
- `products`: `id`, `name`, `category`, `price`, `stock`
- `orders`: `id`, `user_id`, `product_id`, `quantity`, `status`

> Never commit `.env` or database credentials to source control.

## Usage

Run the dashboard:

```bash
python dashboard.py
```

Choose one of the menu options:

```text
1. Show store report
2. Add product
3. Place order
4. Exit
```

The report also runs automatically when the program starts and establishes a connection to the database.

## Project Structure

```text
.
├── dashboard.py        # CLI dashboard and database operations
├── requirements.txt    # Python dependencies
├── .env.example        # Example environment configuration
├── LICENSE             # MIT license
└── Screenshot ...      # Application screenshots
```

## Error Handling

The application checks for:

- A missing `DATABASE_URL`
- Database connection and SQL errors
- Invalid prices and quantities
- Unknown users or products
- Insufficient product stock
- Interrupted execution

## License

This project is licensed under the [MIT License](LICENSE).
