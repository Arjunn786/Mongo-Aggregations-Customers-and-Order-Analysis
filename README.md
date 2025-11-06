# MongoDB Aggregations - Customers and Order Analysis

This project contains MongoDB aggregation queries for analyzing customer and order data.

## Dataset

### Customers Collection
- Customer ID, Name, and City information
- 5 customers from different cities

### Orders Collection  
- Order details with customer references
- 7 orders with amounts and product information

## Queries Implemented

1. **Total Amount by Customer** - Groups orders by customer and calculates total spending
2. **Order Details with Customer Info** - Joins order and customer data using $lookup
3. **High-Value Orders** - Filters orders above Rs. 500 with customer details
4. **Average Order Amount** - Calculates average spending per customer
5. **Complete Order-Customer Join** - Ensures all orders have associated customers

## Usage

1. Import the datasets into MongoDB:
   ```bash
   mongoimport --db yourdb --collection customers --file customers.json
   mongoimport --db yourdb --collection orders --file orders.json
   ```

2. Run the queries from `query.txt` in MongoDB shell or MongoDB Compass

## File Structure
```
├── query.txt          # All aggregation queries
├── README.md          # Project documentation
├── customers.json     # Customer dataset
└── orders.json        # Orders dataset
```