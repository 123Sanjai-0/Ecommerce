
# Ecommerce
# Simple E-Commerce Store

A console-based e-commerce application built in Python. It simulates a basic online shopping experience — browsing products, managing a cart, and checking out — all from the command line.

## Features

- Browse a product catalog with prices and stock levels
- Add and remove items from a shopping cart
- View cart with live subtotal and total calculation
- Stock validation (prevents ordering more than available)
- Checkout flow with customer details and payment method selection
- Automatic stock deduction after a successful order

## Requirements

- Python 3.6 or higher (no external libraries required)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Simple-Ecommerce-Store.git
   cd Simple-Ecommerce-Store
   ```

2. Run the application:
   ```bash
   python ecommerce.py
   ```

## Usage

When you run the script, you'll see a menu like this:

```
========== SIMPLE E-COMMERCE STORE ==========
1. View Products
2. Add to Cart
3. View Cart
4. Remove from Cart
5. Checkout
0. Exit
==============================================
```

- **View Products** – See all available items with price and stock.
- **Add to Cart** – Enter a product ID and quantity to add it to your cart.
- **View Cart** – See everything currently in your cart along with the total.
- **Remove from Cart** – Remove an item you no longer want.
- **Checkout** – Enter your name, address, and payment method to place the order.

## Project Structure

```
Simple-Ecommerce-Store/
├── ecommerce.py    # Main application script
└── README.md       # Project documentation
```

## Possible Enhancements

- Persist product/order data using a database (SQLite, PostgreSQL)
- Add user authentication (login/signup)
- Build a web front-end using Flask or Django
- Add discount codes and tax calculation
- Generate downloadable order invoices (PDF)

## Contributing

Contributions are welcome! Feel free to fork this repository, make changes, and submit a pull request.

## License

This project is open-source and available under the [MIT License](LICENSE).
