# LeetCode SQL 50 Practice

Solutions to my first 9 problems from the LeetCode SQL 50 study plan (MySQL). All were accepted.

## 1. Recyclable and Low Fat Products

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

**Idea:** both conditions must be true, so I used AND.

## 2. Find Customer Referee

```sql
SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;
```

**Idea:** `!= 2` skips NULL values, so customers with no referee need `IS NULL`.

## 3. Big Countries

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000 OR population >= 25000000;
```

**Idea:** one condition is enough, so I used OR.

## 4. Article Views I

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id;
```

**Idea:** an author viewed their own article when author and viewer are the same. DISTINCT removes repeats.

## 5. Invalid Tweets

```sql
SELECT tweet_id
FROM Tweets
WHERE LENGTH(content) > 15;
```

**Idea:** LENGTH counts the characters in the text.

## 6. Replace Employee ID With The Unique Identifier

```sql
SELECT EmployeeUNI.unique_id, Employees.name
FROM Employees
LEFT JOIN EmployeeUNI ON Employees.id = EmployeeUNI.id;
```

**Idea:** LEFT JOIN keeps employees without a unique ID (shown as NULL).

## 7. Product Sales Analysis I

```sql
SELECT Product.product_name, Sales.year, Sales.price
FROM Sales
JOIN Product ON Sales.product_id = Product.product_id;
```

**Idea:** join each sale to its product to get the product name.

## 8. Customer Who Visited but Did Not Make Any Transactions

```sql
SELECT Visits.customer_id, COUNT(*) AS count_no_trans
FROM Visits
LEFT JOIN Transactions ON Visits.visit_id = Transactions.visit_id
WHERE Transactions.transaction_id IS NULL
GROUP BY Visits.customer_id;
```

**Idea:** visits with no matching transaction get NULL after the LEFT JOIN. Count them per customer.

## 9. Managers with at Least 5 Direct Reports

```sql
SELECT m.name
FROM Employee AS e
JOIN Employee AS m ON e.managerId = m.id
GROUP BY m.id, m.name
HAVING COUNT(*) >= 5;
```

**Idea:** a self join links each employee (e) to their manager (m). HAVING keeps managers with 5 or more reports.
