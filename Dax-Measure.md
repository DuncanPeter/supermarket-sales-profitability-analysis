# DAX Measures – Supermarket Sales Analysis

## 1. Total Sales Revenue

```dax
Total Sales Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPrice]
)
```

Calculates total sales revenue from quantity sold multiplied by selling price.

## 2. Total Quantity Sold

```dax
Total Quantity Sold =
SUM(Sales[Quantity])
```

Calculates the total number of units sold.

## 3. Total Transactions

```dax
Total Transactions =
COUNT(Sales[SaleID])
```

Counts the number of sales transactions.

## 4. Average Transaction Value

```dax
Average Transaction Value =
DIVIDE(
    [Total Sales Revenue],
    [Total Transactions]
)
```

Calculates average revenue per transaction.

## 5. Revenue Contribution %

```dax
Revenue Contribution % =
DIVIDE(
    [Total Sales Revenue],
    CALCULATE(
        [Total Sales Revenue],
        ALL(Products)
    )
) * 100
```

Calculates each product's contribution to overall revenue.

## 6. Total Cost

```dax
Total Cost =
SUMX(
    Sales,
    Sales[Quantity] *
    RELATED(ProductCosts[CostPrice])
)
```

Calculates total cost of goods sold.

## 7. Total Profit

```dax
Total Profit =
[Total Sales Revenue] - [Total Cost]
```

Calculates profit after deducting product costs.

## 8. Profit Margin %

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales Revenue]
) * 100
```

Calculates profit as a percentage of total sales revenue.
