# Data Dashboard

A command-line store management dashboard built with Python, PostgreSQL, and SQLAlchemy.

The application connects to a PostgreSQL database, retrieves store information, generates useful statistics, and allows users to manage products and customer orders directly from the terminal.

This project demonstrates database integration, SQL queries, data manipulation, ORM concepts, parameterized queries, and transaction management in Python.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies](#technologies)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Database Configuration](#database-configuration)
- [Database Structure](#database-structure)
- [Usage](#usage)
- [Dashboard Screenshot](#dashboard-screenshot)
- [Error Handling](#error-handling)
- [Security and Best Practices](#security-and-best-practices)
- [Future Improvements](#future-improvements)
- [License](#license)

## Project Overview

The purpose of this project is to build a simple Python application that interacts with a relational database.

The dashboard reads information from three main database tables:

- `users`
- `products`
- `orders`

It generates store statistics and provides basic product and order management functionality.

All database operations are performed using SQLAlchemy and parameterized SQL queries.

## Features

### Store Dashboard

- Display the total number of users, products, and orders.
- Show the product catalog with prices and available stock.
- Identify the top three customers based on total ordered quantities.

### Product Management

- Add new products through the command-line interface.
- Validate product information before insertion.
- Automatically retrieve the generated product ID.

### Order Management

- Create customer orders using email and product name.
- Check product availability before placing an order.
- Automatically decrease product stock after a successful order.
- Use database transactions to maintain data consistency.
- Roll back database changes if an operation fails.

### Additional Reports

- Display products with low stock (fewer than 10 items).
- Calculate total revenue for each product.
- Identify users who have not placed any orders.

## Technologies

| Technology      | Purpose                                 |
| --------------- | --------------------------------------- |
| Python 3.8+     | Application development                 |
| PostgreSQL      | Relational database                     |
| SQLAlchemy      | Database connection and query execution |
| psycopg2-binary | PostgreSQL driver                       |
| python-dotenv   | Environment variable management         |
| Docker          | PostgreSQL container management         |
| Git             | Version control                         |

## Project Structure

```text
data_dashboard/
│
├── dashboard.py          # Main application and database operations
├── README.md             # Project documentation
├── requirements.txt      # Python dependencies
├── .env.example          # Example environment configuration
├── .gitignore            # Git ignore rules
├── LICENSE               # MIT License
│
└── screenshots/
    ├── project_structure.png
    └── code_output.png
```

**Note:** The `.env` file and `.venv/` directory are created locally and must not be committed to Git.

## Requirements

Before running the application, make sure you have:

- Python 3.8 or later.
- PostgreSQL installed or running in Docker.
- A PostgreSQL database.
- The required database tables and initial data.
- The Python dependencies listed in `requirements.txt`.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/knnat7-lang/data_dashboard.git
cd data_dashboard
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## Database Configuration

### 1. Start PostgreSQL

If PostgreSQL is running in Docker, start the container:

```bash
docker start pg
```

### 2. Initialize the database

If the SQL initialization files are available, execute:

```bash
docker exec -i pg psql -U postgres < schema.sql
```

Load the initial data:

```bash
docker exec -i pg psql -U postgres < seed.sql
```

These commands assume that the SQL files are available in the current directory.

### 3. Configure environment variables

Create a `.env` file in the root directory of the project.

You can use `.env.example` as a template.

Add your database connection URL:

```env
DATABASE_URL=postgresql+psycopg2://postgres:your_password@localhost:5432/postgres
```

Replace `your_password` with your actual PostgreSQL password.

**Important:** Never upload your actual `.env` file or database credentials to GitHub.

The `.env.example` file should contain only a placeholder:

```env
DATABASE_URL=
```

## Database Structure

The application uses three relational database tables.

### Users

Stores customer information.

| Column | Description            |
| ------ | ---------------------- |
| id     | Unique user identifier |
| email  | Customer email address |

### Products

Stores product information.

| Column      | Description                |
| ----------- | -------------------------- |
| id          | Unique product identifier  |
| name        | Product name               |
| category    | Product category           |
| description | Product description        |
| price       | Product price              |
| stock       | Available product quantity |
| created_at  | Product creation date      |

### Orders

Stores customer order information.

| Column     | Description              |
| ---------- | ------------------------ |
| id         | Unique order identifier  |
| user_id    | Reference to the user    |
| product_id | Reference to the product |
| quantity   | Ordered product quantity |
| created_at | Order creation date      |

The tables are connected through foreign key relationships.

**Note:** The actual database schema must match the columns used in `dashboard.py`.

## Usage

Run the application from the project root directory:

```bash
python dashboard.py
```

The application connects to the database and displays the store dashboard.

The command-line menu provides the following options:

```text
=== Store Dashboard ===

1. Show store report
2. Add product
3. Place order
4. Exit
```

### Example: Store Report

```text
=== Store Dashboard ===

Users: 3 | Products: 4 | Orders: 4

Catalog:

Keyboard   $49.99   (stock 120)
Monitor    $199.00  (stock 35)
Mouse      $24.50   (stock 200)
Webcam     $89.90   (stock 0)

Top customers:

grace@example.com  - 3 items
ada@example.com    - 1 item
linus@example.com  - 1 item
```

The displayed values are examples. Actual results depend on the database contents.

## Dashboard Screenshot

The following screenshot shows an example of the application output in the terminal.

![Dashboard Output](screenshots/code_output.png)

## Error Handling

The application handles common errors, including:

- Missing database configuration.
- Database connection failures.
- SQL execution errors.
- Invalid product prices and quantities.
- Missing users or products.
- Insufficient product stock.
- Failed database transactions.

If an order cannot be completed, the transaction is rolled back to prevent inconsistent database updates.

## Security and Best Practices

This project follows several database development practices:

- Store database credentials in environment variables.
- Exclude `.env` and `.venv/` from version control.
- Use parameterized SQL queries to prevent SQL injection.
- Use SQLAlchemy for database operations.
- Use transactions for operations that modify related data.
- Validate user input before performing database operations.
- Handle database exceptions appropriately.

## Future Improvements

Possible improvements include:

- Adding automated unit tests with pytest.
- Improving command-line user interaction.
- Adding more detailed sales reports.
- Implementing product search and filtering.
- Developing a REST API using FastAPI.
- Adding logging for database operations.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.
