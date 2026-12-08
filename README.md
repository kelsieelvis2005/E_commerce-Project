# E-commerce Orders Analysis (MySQL)

A SQL project that builds an e-commerce database from CSV files, cleans the data, adds table relationships and answers business questions about customers, products and sales.

## Skills Demonstrated

- Database and table design
- Bulk loading with `LOAD DATA LOCAL INFILE`
- Data cleaning and type conversion (dates and booleans)
- Primary and foreign keys
- Joins, self-joins, aggregation, `GROUP BY` and `HAVING`

## Database Schema

| Table | Description | Links to |
|---|---|---|
| `categories` | Product categories | `categories` (parent) |
| `customers` | Customer profiles and loyalty tier | |
| `products` | SKU, price, cost and discontinued date | `categories` |
| `orders` | Order dates, status, channel and coupon | `customers` |
| `order_items` | Products, quantities and discounts per order | `orders`, `products` |
| `payments` | Payment attempts and failure reasons | `orders` |
| `returns` | Returned items and refunds | `order_items` |

```mermaid
erDiagram
    categories ||--o{ categories : parent_of
    categories ||--o{ products : contains
    customers ||--o{ orders : places
    orders ||--o{ order_items : has
    products ||--o{ order_items : appears_in
    orders ||--o{ payments : paid_by
    order_items ||--o{ returns : returned_as
```

## How to Run

1. Use MySQL 8.0 or later (for example, with MySQL Workbench).
2. Place the CSV files in a folder and replace `path/to/data/` below with its location.
3. Enable local file loading on both the server and the client (in Workbench, add `OPT_LOCAL_INFILE=1` to the connection's advanced settings).
4. Run the steps below in order.

## 1. Create the Database and Tables

Dates and booleans are first loaded as text, then converted in step 3.

```sql
CREATE DATABASE ecommerce_orders;
USE ecommerce_orders;

CREATE TABLE categories (
  category_id INT NOT NULL,
  category_name VARCHAR(255) NOT NULL,
  parent_category_id INT NULL,
  PRIMARY KEY (category_id)
);

CREATE TABLE customers (
  customer_id INT NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  city VARCHAR(255) NOT NULL,
  country VARCHAR(255) NOT NULL,
  signup_date VARCHAR(255) NULL,
  loyalty_tier VARCHAR(255) NULL,
  marketing_opt_in VARCHAR(255) NULL,
  PRIMARY KEY (customer_id)
);

CREATE TABLE products (
  product_id INT NOT NULL,
  sku VARCHAR(255) NOT NULL,
  product_name VARCHAR(255) NOT NULL,
  category_id INT NOT NULL,
  unit_price DECIMAL(12,2) NOT NULL,
  unit_cost DECIMAL(12,2) NOT NULL,
  discontinued_at VARCHAR(255) NULL,
  PRIMARY KEY (product_id)
);

CREATE TABLE orders (
  order_id INT NOT NULL,
  customer_id INT NOT NULL,
  ordered_at VARCHAR(255) NOT NULL,
  shipped_at VARCHAR(255) NULL,
  status VARCHAR(255) NOT NULL,
  channel VARCHAR(255) NOT NULL,
  shipping_country VARCHAR(255) NOT NULL,
  coupon_code VARCHAR(255) NULL,
  PRIMARY KEY (order_id)
);

CREATE TABLE order_items (
  order_item_id INT NOT NULL,
  order_id INT NOT NULL,
  product_id INT NOT NULL,
  quantity INT NOT NULL,
  unit_price DECIMAL(12,2) NOT NULL,
  discount_amount DECIMAL(12,2) NOT NULL,
  PRIMARY KEY (order_item_id)
);

CREATE TABLE payments (
  payment_id INT NOT NULL,
  order_id INT NOT NULL,
  method VARCHAR(255) NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  paid_at VARCHAR(255) NOT NULL,
  status VARCHAR(255) NOT NULL,
  failure_reason VARCHAR(255) NULL,
  PRIMARY KEY (payment_id)
);

CREATE TABLE returns (
  return_id INT NOT NULL,
  order_item_id INT NOT NULL,
  returned_at VARCHAR(255) NOT NULL,
  reason VARCHAR(255) NOT NULL,
  refund_amount DECIMAL(12,2) NOT NULL,
  restocked VARCHAR(255) NOT NULL,
  PRIMARY KEY (return_id)
);
```

## 2. Load the Data

```sql
INSERT INTO categories (category_id, category_name, parent_category_id)
VALUES
(1, 'Garden Tools', NULL),
(2, 'Outdoor Living', NULL),
(3, 'Plants', NULL),
(4, 'Irrigation', NULL),
(5, 'Soil & Compost', NULL),
(6, 'Lighting', NULL);

SET GLOBAL local_infile = 1;

LOAD DATA LOCAL INFILE 'path/to/data/customers.csv'
INTO TABLE customers
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(customer_id, first_name, last_name, email, city, country, signup_date, @loyalty_tier, marketing_opt_in)
SET loyalty_tier = NULLIF(@loyalty_tier, '');

LOAD DATA LOCAL INFILE 'path/to/data/products.csv'
INTO TABLE products
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(product_id, sku, product_name, category_id, unit_price, unit_cost, @discontinued_at)
SET discontinued_at = NULLIF(@discontinued_at, '');

LOAD DATA LOCAL INFILE 'path/to/data/orders.csv'
INTO TABLE orders
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(order_id, customer_id, ordered_at, @shipped_at, status, channel, shipping_country, @coupon_code)
SET shipped_at = NULLIF(@shipped_at, ''),
    coupon_code = NULLIF(@coupon_code, '');

LOAD DATA LOCAL INFILE 'path/to/data/order_items.csv'
INTO TABLE order_items
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(order_item_id, order_id, product_id, quantity, unit_price, discount_amount);

LOAD DATA LOCAL INFILE 'path/to/data/payments.csv'
INTO TABLE payments
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(payment_id, order_id, method, amount, paid_at, status, @failure_reason)
SET failure_reason = NULLIF(@failure_reason, '');

LOAD DATA LOCAL INFILE 'path/to/data/returns.csv'
INTO TABLE returns
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(return_id, order_item_id, returned_at, reason, refund_amount, restocked);

-- Check row counts
SELECT 'categories' AS table_name, COUNT(*) AS total_rows FROM categories
UNION ALL SELECT 'customers', COUNT(*) FROM customers
UNION ALL SELECT 'products', COUNT(*) FROM products
UNION ALL SELECT 'orders', COUNT(*) FROM orders
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL SELECT 'payments', COUNT(*) FROM payments
UNION ALL SELECT 'returns', COUNT(*) FROM returns;
```

## 3. Clean the Data

Each date is converted into a new column and checked for failed conversions before the old text column is replaced.

### Customers

```sql
ALTER TABLE customers ADD COLUMN signup_date_new DATE AFTER signup_date;

UPDATE customers
SET signup_date_new = STR_TO_DATE(signup_date, '%W, %M %e, %Y')
WHERE customer_id > 0;

SELECT COUNT(*) FROM customers WHERE signup_date_new IS NULL;

ALTER TABLE customers DROP COLUMN signup_date;
ALTER TABLE customers CHANGE COLUMN signup_date_new signup_date DATE NOT NULL;

-- Run this conversion once only
UPDATE customers
SET marketing_opt_in = CASE WHEN marketing_opt_in = 'TRUE' THEN '1' ELSE '0' END
WHERE customer_id > 0;

ALTER TABLE customers MODIFY COLUMN marketing_opt_in TINYINT(1) NOT NULL;
```

### Products

```sql
ALTER TABLE products ADD COLUMN discontinued_at_new DATE AFTER discontinued_at;

UPDATE products
SET discontinued_at_new = STR_TO_DATE(discontinued_at, '%e-%b-%y')
WHERE product_id > 0;

SELECT COUNT(*) FROM products
WHERE discontinued_at IS NOT NULL AND discontinued_at_new IS NULL;

ALTER TABLE products DROP COLUMN discontinued_at;
ALTER TABLE products CHANGE COLUMN discontinued_at_new discontinued_at DATE NULL;
```

### Orders

```sql
ALTER TABLE orders
  ADD COLUMN ordered_at_new DATETIME AFTER ordered_at,
  ADD COLUMN shipped_at_new DATETIME AFTER shipped_at;

UPDATE orders
SET ordered_at_new = STR_TO_DATE(ordered_at, '%c/%e/%Y %H:%i'),
    shipped_at_new = STR_TO_DATE(shipped_at, '%c/%e/%Y %H:%i')
WHERE order_id > 0;

SELECT
  SUM(ordered_at_new IS NULL) AS bad_ordered,
  SUM(shipped_at IS NOT NULL AND shipped_at_new IS NULL) AS bad_shipped
FROM orders;

ALTER TABLE orders
  DROP COLUMN ordered_at,
  DROP COLUMN shipped_at;

ALTER TABLE orders
  CHANGE COLUMN ordered_at_new ordered_at DATETIME NOT NULL,
  CHANGE COLUMN shipped_at_new shipped_at DATETIME NULL;
```

### Payments

```sql
ALTER TABLE payments ADD COLUMN paid_at_new DATETIME AFTER paid_at;

UPDATE payments
SET paid_at_new = STR_TO_DATE(paid_at, '%c/%e/%Y %H:%i')
WHERE payment_id > 0;

SELECT COUNT(*) FROM payments WHERE paid_at_new IS NULL;

ALTER TABLE payments DROP COLUMN paid_at;
ALTER TABLE payments CHANGE COLUMN paid_at_new paid_at DATETIME NOT NULL;
```

### Returns

```sql
ALTER TABLE returns ADD COLUMN returned_at_new DATETIME AFTER returned_at;

UPDATE returns
SET returned_at_new = STR_TO_DATE(returned_at, '%c/%e/%Y %H:%i')
WHERE return_id > 0;

SELECT COUNT(*) FROM returns WHERE returned_at_new IS NULL;

ALTER TABLE returns DROP COLUMN returned_at;
ALTER TABLE returns CHANGE COLUMN returned_at_new returned_at DATETIME NOT NULL;

UPDATE returns
SET restocked = CASE WHEN restocked = 'TRUE' THEN '1' ELSE '0' END
WHERE return_id > 0;

ALTER TABLE returns MODIFY COLUMN restocked TINYINT(1) NOT NULL;
```

## 4. Add Foreign Keys

```sql
ALTER TABLE categories ADD CONSTRAINT fk_categories_parent
  FOREIGN KEY (parent_category_id) REFERENCES categories (category_id);

ALTER TABLE products ADD CONSTRAINT fk_products_category
  FOREIGN KEY (category_id) REFERENCES categories (category_id);

ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customers (customer_id);

ALTER TABLE order_items ADD CONSTRAINT fk_order_items_order
  FOREIGN KEY (order_id) REFERENCES orders (order_id);

ALTER TABLE order_items ADD CONSTRAINT fk_order_items_product
  FOREIGN KEY (product_id) REFERENCES products (product_id);

ALTER TABLE payments ADD CONSTRAINT fk_payments_order
  FOREIGN KEY (order_id) REFERENCES orders (order_id);

ALTER TABLE returns ADD CONSTRAINT fk_returns_order_item
  FOREIGN KEY (order_item_id) REFERENCES order_items (order_item_id);

-- Verify the relationships
SELECT table_name, column_name, referenced_table_name, referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'ecommerce_orders'
  AND referenced_table_name IS NOT NULL
ORDER BY table_name;
```

## 5. Analysis

### Customer Analysis

```sql
-- Full name and email
SELECT CONCAT(first_name, ' ', last_name) AS full_name, email
FROM customers;

-- Customers who signed up in 2024
SELECT customer_id, first_name, last_name, signup_date
FROM customers
WHERE YEAR(signup_date) = 2024;

-- Top 5 countries by customers
SELECT country, COUNT(*) AS total_customers
FROM customers
GROUP BY country
ORDER BY total_customers DESC
LIMIT 5;

-- Customers per loyalty tier
SELECT loyalty_tier, COUNT(*) AS total_customers
FROM customers
GROUP BY loyalty_tier;

-- Customers without a loyalty tier
SELECT customer_id, first_name, last_name
FROM customers
WHERE loyalty_tier IS NULL;

-- Customers opted in to marketing
SELECT customer_id, first_name, last_name, email
FROM customers
WHERE marketing_opt_in = 1;

-- Duplicate emails
SELECT email, COUNT(*) AS total_accounts
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;

-- Customers who never ordered
SELECT c.customer_id, c.first_name, c.last_name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- Top 20 customers by number of orders
SELECT c.customer_id, c.first_name, c.last_name,
       COUNT(o.order_id) AS total_orders
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_orders DESC
LIMIT 20;
```

### Product Analysis

```sql
-- Products with their categories
SELECT p.product_id, p.product_name, c.category_name
FROM products p
JOIN categories c ON p.category_id = c.category_id;

-- Top 5 categories by number of products
SELECT c.category_name, COUNT(p.product_id) AS total_products
FROM categories c
JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_name
ORDER BY total_products DESC
LIMIT 5;

-- 10 most expensive products
SELECT product_id, product_name, unit_price
FROM products
ORDER BY unit_price DESC
LIMIT 10;

-- Average price by category
SELECT c.category_name, ROUND(AVG(p.unit_price), 2) AS avg_price
FROM categories c
JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_name
ORDER BY avg_price DESC;

-- Discontinued products
SELECT product_id, product_name, discontinued_at
FROM products
WHERE discontinued_at IS NOT NULL;

-- Active products
SELECT product_id, product_name, unit_price
FROM products
WHERE discontinued_at IS NULL;

-- Profit margin per product
SELECT product_id, product_name, unit_price, unit_cost,
       ROUND((unit_price - unit_cost) / unit_price * 100, 2) AS profit_margin_pct
FROM products;

-- Products sold at a price different from the current price
SELECT DISTINCT p.product_id, p.product_name, p.unit_price AS current_price
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
WHERE p.unit_price <> oi.unit_price;

-- Parent categories and subcategories
SELECT parent.category_name AS parent_category,
       child.category_name AS subcategory
FROM categories child
JOIN categories parent ON child.parent_category_id = parent.category_id
ORDER BY parent.category_name, child.category_name;
```

### Sales Analysis

```sql
-- Total quantity sold
SELECT SUM(quantity) AS total_quantity_sold
FROM order_items;

-- Gross revenue
SELECT ROUND(SUM(quantity * unit_price), 2) AS gross_revenue
FROM order_items;

-- Top 10 products by revenue
SELECT p.product_id, p.product_name,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS product_revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_id, p.product_name
ORDER BY product_revenue DESC
LIMIT 10;

-- Revenue by category
SELECT c.category_name,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS category_revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_name
ORDER BY category_revenue DESC;

-- Monthly revenue
SELECT DATE_FORMAT(o.ordered_at, '%Y-%m') AS order_month,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS monthly_revenue
FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
GROUP BY order_month
ORDER BY order_month;

-- Best month
SELECT DATE_FORMAT(o.ordered_at, '%Y-%m') AS order_month,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS monthly_revenue
FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
GROUP BY order_month
ORDER BY monthly_revenue DESC
LIMIT 1;

-- Average order value
SELECT ROUND(SUM(quantity * unit_price) / COUNT(DISTINCT order_id), 2) AS avg_order_value
FROM order_items;

-- Total discounts
SELECT ROUND(SUM(discount_amount), 2) AS total_discount
FROM order_items;

-- Top 10 customers by revenue
SELECT c.customer_id, c.first_name, c.last_name,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS customer_revenue
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY customer_revenue DESC
LIMIT 10;
```

## Notes

- Revenue figures are **gross**: they include every order status and do not subtract discounts or refunds.
- All six categories are top-level, so the subcategory query returns no rows.
