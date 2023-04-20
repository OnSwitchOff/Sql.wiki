# Querying Data Basics

- SELECT, DISTINCT
- WHERE, conditions (AND, OR, BETWEEN, IN, LIKE, NOT)
- ORDER BY
- JOIN
- GROUP BY, HAVING
- UNION
- TOP, OFFSET FETCH

## SELECT
To query data from a table, you use the **SELECT** statement.

When processing the SELECT statement, SQL Server processes the FROM clause first and then the SELECT clause even though the SELECT clause appears first in the query.

**Examples:**
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.customers;
```
- First, specify a list of comma-separated columns from which you want to query data in the SELECT clause.
- Second, specify the source table and its schema name on the FROM clause.

To get data from all table columns, you can specify all the columns in the select list.
You can also use SELECT * as a shorthand to save some typing.

The SELECT * is helpful in examining the columns and data of a table that you are not familiar with. It is also helpful for ad-hoc queries.

However, you **should not** use the SELECT * for production code due to the following reasons:
- First, SELECT * often retrieves more data than your application needs to function. It causes unnecessary data to transfer from the SQL Server to the client application, taking more time for data to travel across the network and slowing down the application.
- Second, if the table is added one or more new columns, the SELECT * just retrieves all columns that include the newly added columns which were not intended for use in the application. This could make the application crash.

Sometimes, you may want to get only distinct values in a specified column of a table.

To do this, you use the **SELECT DISTINCT** clause as follows:
```SQL
SELECT DISTINCT
    column_name
FROM
    table_name;
```
The query returns only distinct values in the specified column. In other words, it removes the duplicate values in the column from the result set.

If you use multiple columns the query uses the combination of values in all specified columns in the SELECT list to evaluate the uniqueness.

If you apply the DISTINCT clause to a column that has NULL, the DISTINCT clause will keep only one NULL and eliminate the other. In other words, the DISTINCT clause treats all NULL “values” as the same value.

**DISTINCT vs. GROUP BY**

The following statement uses the GROUP BY clause to return distinct cities together with state and zip code from the sales.customers table:
```SQL
SELECT 
	city, 
	state, 
	zip_code
FROM 
	sales.customers
GROUP BY 
	city, state, zip_code
ORDER BY
	city, state, zip_code
```
It is equivalent to the following query that uses the DISTINCT operator :
```SQL
SELECT 
       DISTINCT 
       city, 
       state, 
       zip_code
FROM 
	sales.customers;
```
Both DISTINCT and GROUP BY clause reduces the number of returned rows in the result set by removing the duplicates.

However, you should use the GROUP BY clause when you want to apply an aggregate function on one or more columns.
## WHERE
To get the rows from the table that satisfy one or more conditions, you use the **WHERE** clause as follows:
```SQL
SELECT
    select_list
FROM
    table_name
WHERE
    search_condition;
```

In the WHERE clause, you specify a search condition to filter rows returned by the FROM clause. The WHERE clause only returns the rows that cause the search condition to evaluate to TRUE.

The search condition is a logical expression or a combination of multiple logical expressions. In SQL, a logical expression is often called a predicate.

Note that SQL Server uses three-valued predicate logic where a logical expression can evaluate to TRUE, FALSE, or UNKNOWN. The WHERE clause will not return any row that causes the predicate to evaluate to FALSE or UNKNOWN.

**Examples:**

1. Finding rows by using a simple equality
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    category_id = 1
ORDER BY
    list_price DESC;
```

2. Finding rows that meet two conditions

The following example returns products that meet two conditions: category id is 1, and the model is 2018.
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    category_id = 1 AND model_year = 2018
ORDER BY
    list_price DESC;
```
It uses the logical operator **AND** to combine the two conditions.

3. Finding rows by using a comparison operator

The following statement finds the products whose list price is greater than 300, and the model is 2018.
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    list_price > 300 AND model_year = 2018
ORDER BY
    list_price DESC;
```

4. Finding rows that meet any of two conditions

The following query finds products whose list price is greater than 3,000 or whose model is 2018. Any product that meets one of these conditions are included in the result set.
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    list_price > 3000 OR model_year = 2018
ORDER BY
    list_price DESC;
```
Note that the **OR** operator combined the predicates.

5. Finding rows with the value between two values

The following statement finds the products whose list prices are **Between** 1,899 and 1,999.99
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    list_price BETWEEN 1899.00 AND 1999.99
ORDER BY
    list_price DESC;
```

6. Finding rows that have a value in a list of values

The following example uses the **IN** operator to find products whose list price is 299.99 or 466.99 or 489.99.
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    list_price IN (299.99, 369.99, 489.99)
ORDER BY
    list_price DESC;
```

7. Finding rows whose values contain a string

The following example uses the **LIKE** operator to find products whose name contains the string "Cruiser"
```SQL
SELECT
    product_id,
    product_name,
    category_id,
    model_year,
    list_price
FROM
    production.products
WHERE
    product_name LIKE '%Cruiser%'
ORDER BY
    list_price;
```

### ORDER BY
The only way for you to guarantee that the rows in the result set are sorted is to use the **ORDER BY** clause.

The following illustrates the ORDER BY clause syntax:
```SQL
SELECT
    select_list
FROM
    table_name
ORDER BY 
    column_name | expression [ASC | DESC ];
```
First, you specify a column name or an expression on which to sort the result set of the query. If you specify multiple columns, the result set is sorted by the first column and then that sorted result set is sorted by the second column, and so on.

The columns that appear in the ORDER BY clause must correspond to either column in the select list or columns defined in the table specified in the FROM clause.

Second, use **ASC** or **DESC** to specify whether the values in the specified column should be sorted in ascending or descending order.

The ASC sorts the result from the lowest value to the highest value while the DESC sorts the result set from the highest value to the lowest one.

If you don’t explicitly specify ASC or DESC, SQL Server uses ASC as the default sort order. Also, SQL Server treats NULL as the lowest value.

When processing the SELECT statement that has an ORDER BY clause, the ORDER BY clause is the very last clause to be processed.

**Examples:**
1. Sort a result set by one column in ascending order

The following statement sorts the customer list by the first name in ascending order.
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    first_name;
```
In this example, because we did not specify ASC or DESC, the ORDER BY clause used ASC by default.

2. Sort a result set by one column in descending order

The following statement sorts the customer list by the first name in descending order.
```SQL
SELECT
	firstname,
	lastname
FROM
	sales.customers
ORDER BY
	first_name DESC;
```
In this example, because we specified the DESC explicitly, the ORDER BY clause sorted the result set by values in the first_name column in descending order.

3. Sort a result set by multiple columns

The following statement retrieves the first name, last name, and city of the customers. It sorts the customer list by the city first and then by the first name.
```SQL
SELECT
    city,
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    city,
    first_name;
```

4. Sort a result set by multiple columns and different orders

The following statement sorts the customers by the city in descending order and then sorts the sorted result set by the first name in ascending order.
```SQL
SELECT
    city,
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    city DESC,
    first_name ASC;
```
5. Sort a result set by a column that is not in the select list

It is possible to sort the result set by a column that does not appear on the select list. For example, the following statement sorts the customer by the state even though the state column does not appear on the select list.
```SQL
SELECT
    city,
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    state;
```
Note that the state column is defined in the  customers table. If it was not, then you would have an invalid query.

6. Sort a result set by an expression

The **LEN()** function returns the number of characters in a string. The following statement uses the LEN() function in the ORDER BY clause to retrieve a customer list sorted by the length of the first name.
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    LEN(first_name) DESC;
```

7. Sort by ordinal positions of columns

SQL Server allows you to sort the result set based on the ordinal positions of columns that appear in the select list.

The following statement sorts the customers by first name and last name. But instead of specifying the column names explicitly, it uses the ordinal positions of the columns.
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    1,
    2;
```
In this example, 1 means the first_name column, and 2 means the last_name column.

Using the ordinal positions of columns in the ORDER BY clause is considered a bad programming practice for a couple of reasons:
- First, the columns in a table don’t have ordinal positions and need to be referenced by name.
- Second, when you modify the select list, you may forget to make the corresponding changes in the ORDER BY clause.

Therefore, it is a good practice to always specify the column names explicitly in the ORDER BY clause.

## JOINS

In a relational database, data is distributed in multiple logical tables. To get a complete meaningful set of data, you need to query data from these tables using joins. SQL Server supports many kinds of joins, including **inner join**, **left join**, **right join**, **full outer join**, and **cross join**. Each join type specifies how SQL Server uses data from one table to select rows in another table.

### Inner join
**Inner join** produces a data set that includes rows from the left table, matching rows from the right table.
**Example:**
```SQL
SELECT  
    c.id candidate_id,
    c.fullname candidate_name,
    e.id employee_id,
    e.fullname employee_name
FROM 
    hr.candidates c
    INNER JOIN hr.employees e 
        ON e.fullname = c.fullname;
```

### Left Join
**Left Join** selects data starting from the left table and matching rows in the right table. The left join returns all rows from the left table and the matching rows from the right table. If a row in the left table does not have a matching row in the right table, the columns of the right table will have nulls.

The left join is also known as the left outer join. The outer keyword is optional.
**Example:**
```SQL
SELECT  
    c.id candidate_id,
    c.fullname candidate_name,
    e.id employee_id,
    e.fullname employee_name
FROM 
    hr.candidates c
    INNER JOIN hr.employees e 
        ON e.fullname = c.fullname;
```

### Right Join
The **Right join** or **Right outer join** selects data starting from the right table. It is a reversed version of the left join.

The right join returns a result set that contains all rows from the right table and the matching rows in the left table. If a row in the right table does not have a matching row in the left table, all columns in the left table will contain nulls.

**Example:**
```SQL
SELECT  
    c.id candidate_id,
    c.fullname candidate_name,
    e.id employee_id,
    e.fullname employee_name
FROM 
    hr.candidates c
    RIGHT JOIN hr.employees e 
        ON e.fullname = c.fullname;
```

### Full Join
The **Full outer join** or **Full** join returns a result set that contains all rows from both left and right tables, with the matching rows from both sides where available. In case there is no match, the missing side will have NULL values.

**Example:**
```SQL
SELECT  
    c.id candidate_id,
    c.fullname candidate_name,
    e.id employee_id,
    e.fullname employee_name
FROM 
    hr.candidates c
    FULL JOIN hr.employees e 
        ON e.fullname = c.fullname;
```

### Self Join
A **Self join** allows you to join a table to itself. It helps query hierarchical data or compare rows within the same table.

A self join uses the inner join or left join clause. Because the query that uses the self join references the same table, the table alias is used to assign different names to the same table within the query.

Note that referencing the same table more than one in a query without using table aliases will result in an error.

**Example:**
```SQL
SELECT
    e.first_name + ' ' + e.last_name employee,
    m.first_name + ' ' + m.last_name manager
FROM
    sales.staffs e
INNER JOIN sales.staffs m ON m.staff_id = e.manager_id
ORDER BY
    manager;
```
In this example, we referenced to the  staffs table twice: one as e for the employees and the other as m for the managers. The join predicate matches employee and manager relationship using the values in the e.manager_id and m.staff_id columns.

### Cross Join
The **CROSS JOIN** joined every row from the first table (T1) with every row from the second table (T2). In other words, the cross join returns a Cartesian product of rows from both tables.

Unlike the INNER JOIN or LEFT JOIN, the cross join does not establish a relationship between the joined tables.

The CROSS JOIN gets a row from the first table (T1) and then creates a new row for every row in the second table (T2). It then does the same for the next row for in the first table (T1) and so on.

**Examples:**

The following statement returns the combinations of all products and stores. The result set can be used for stocktaking procedure during the month-end and year-end closings.
```SQL
SELECT
    product_id,
    product_name,
    store_id,
    0 AS quantity
FROM
    production.products
CROSS JOIN sales.stores
ORDER BY
    product_name,
    store_id;
```

The following statement finds the products that have no sales across the stores.
```SQL
SELECT
    s.store_id,
    p.product_id,
    ISNULL(sales, 0) sales
FROM
    sales.stores s
CROSS JOIN production.products p
LEFT JOIN (
    SELECT
        s.store_id,
        p.product_id,
        SUM (quantity * i.list_price) sales
    FROM
        sales.orders o
    INNER JOIN sales.order_items i ON i.order_id = o.order_id
    INNER JOIN sales.stores s ON s.store_id = o.store_id
    INNER JOIN production.products p ON p.product_id = i.product_id
    GROUP BY
        s.store_id,
        p.product_id
) c ON c.store_id = s.store_id
AND c.product_id = p.product_id
WHERE
    sales IS NULL
ORDER BY
    product_id,
    store_id;
```

## GROUP BY

The **GROUP BY** clause allows you to arrange the rows of a query in groups. The groups are determined by the columns that you specify in the GROUP BY clause.

**Example:**
```SQL
SELECT
    customer_id,
    YEAR (order_date) order_year
FROM
    sales.orders
WHERE
    customer_id IN (1, 2)
GROUP BY
    customer_id,
    YEAR (order_date)
ORDER BY
    customer_id;
```
The GROUP BY clause arranged the first three rows into two groups and the next three rows into the other two groups with the unique combinations of the customer id and order year.

In practice, the GROUP BY clause is often used with aggregate functions for generating summary reports.

The GROUP BY clause arranges rows into groups and an aggregate function returns the summary (count, min, max, average, sum, etc.,) for each group.

**Example:**
The following query returns the number of orders placed by the customer by year
```SQL
SELECT
    customer_id,
    YEAR (order_date) order_year,
    COUNT (order_id) order_placed
FROM
    sales.orders
WHERE
    customer_id IN (1, 2)
GROUP BY
    customer_id,
    YEAR (order_date)
ORDER BY
    customer_id; 
```

If you want to reference a column or expression that is not listed in the GROUP BY clause, you must use that column as the input of an aggregate function. Otherwise, you will get an error because there is no guarantee that the column or expression will return a single value per group.

## HAVING
The HAVING clause is often used with the GROUP BY clause to filter groups based on a specified list of conditions.

Because SQL Server processes the HAVING clause after the GROUP BY clause, you cannot refer to the aggregate specified in the select list by using the column alias.

**Examples:**
1. HAVING with the COUNT function example

The following statement uses the HAVING clause to find the customers who placed at least two orders per year.
```SQL
SELECT
    customer_id,
    YEAR (order_date),
    COUNT (order_id) order_count
FROM
    sales.orders
GROUP BY
    customer_id,
    YEAR (order_date)
HAVING
    COUNT (order_id) >= 2
ORDER BY
    customer_id;
```
In this example:
- First, the GROUP BY clause groups the sales order by customer and order year. The COUNT function returns the number of orders each customer placed in each year.
- Second, the HAVING clause filtered out all the customers whose number of orders is less than two.

2. HAVING clause with the SUM() function example

The following statement finds the sales orders whose net values are greater than 20,000.
```SQL
SELECT
    order_id,
    SUM (
        quantity * list_price * (1 - discount)
    ) net_value
FROM
    sales.order_items
GROUP BY
    order_id
HAVING
    SUM (
        quantity * list_price * (1 - discount)
    ) > 20000
ORDER BY
    net_value;
```
In this example:
- First, the SUM() function returns the net values of sales orders.
- Second, the HAVING clause filters the sales orders whose net values are less than or equal to 20,000.

3. HAVING clause with MAX and MIN functions example

The following statement first finds the maximum and minimum list prices in each product category. Then, it filters out the category which has the maximum list price greater than 4,000 or the minimum list price less than 500.
```SQL
SELECT
    category_id,
    MAX (list_price) max_list_price,
    MIN (list_price) min_list_price
FROM
    production.products
GROUP BY
    category_id
HAVING
    MAX (list_price) > 4000 OR MIN (list_price) < 500;
```
4. HAVING clause with AVG() function example

The following statement finds product categories whose average list prices are between 500 and 1,000.
```SQL
SELECT
    category_id,
    AVG (list_price) avg_list_price
FROM
    production.products
GROUP BY
    category_id
HAVING
    AVG (list_price) BETWEEN 500 AND 1000;
```

## UNION
SQL Server UNION is one of the set operations that allow you to combine results of two SELECT statements into a single result set which includes all the rows that belong to the SELECT statements in the union.

The following are requirements for the queries in the syntax above:
- The number and the order of the columns must be the same in both queries.
- The data types of the corresponding columns must be the same or compatible.

By default, the UNION operator removes all duplicate rows from the result sets. However, if you want to retain the duplicate rows, you need to specify the ALL keyword is explicitly.

**Examples:**

The following example combines names of staff and customers into a single list
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.staffs
UNION
SELECT
    first_name,
    last_name
FROM
    sales.customers;
```
The following example sorts the first names and last names of customers and staff
```SQL
SELECT
    first_name,
    last_name
FROM
    sales.staffs
UNION ALL
SELECT
    first_name,
    last_name
FROM
    sales.customers
ORDER BY
    first_name,
    last_name;
```

## TOP
The **SELECT TOP** clause allows you to limit the number of rows or percentage of rows returned in a query result set.

Because the order of rows stored in a table is unspecified, the SELECT TOP statement is always used in conjunction with the ORDER BY clause. Therefore, the result set is limited to the first N number of ordered rows.

The following shows the syntax of the TOP clause with the SELECT statement:
```SQL
SELECT TOP (expression) [PERCENT]
    [WITH TIES]
FROM 
    table_name
ORDER BY 
    column_name;
```
In this syntax, the SELECT statement can have other clauses such as WHERE, JOIN, HAVING, and GROUP BY.

**expression**

Following the TOP keyword is an expression that specifies the number of rows to be returned. The expression is evaluated to a float value if PERCENT is used, otherwise, it is converted to a BIGINT value.

**PERCENT**

The PERCENT keyword indicates that the query returns the first N percentage of rows, where N is the result of the expression.

**WITH TIES**

The WITH TIES allows you to return more rows with values that match the last row in the limited result set. Note that WITH TIES may cause more rows to be returned than you specify in the expression.

For example, if you want to return the most expensive products, you can use the TOP 1. However, if two or more products have the same prices as the most expensive product, then you miss the other most expensive products in the result set.

To avoid this, you can use TOP 1 WITH TIES. It will include not only the first expensive product but also the second one, and so on.

**Examples:**

1. Using TOP with a constant value

The following example uses a constant value to return the top 10 most expensive products.

```SQL
SELECT TOP 10
    product_name, 
    list_price
FROM
    production.products
ORDER BY 
    list_price DESC;
```

2. Using TOP to return a percentage of rows

The following example uses PERCENT to specify the number of products returned in the result set. The production.products table has 321 rows, therefore, one percent of 321 is a fraction value (3.21), SQL Server rounds it up to the next whole number which is four ( 4) in this case.

```SQL
SELECT TOP 1 PERCENT
    product_name, 
    list_price
FROM
    production.products
ORDER BY 
    list_price DESC;
```

3. Using TOP WITH TIES to include rows that match the values in the last row

TThe following statement returns the top three most expensive products.

```SQL
SELECT TOP 3 WITH TIES
    product_name, 
    list_price
FROM
    production.products
ORDER BY 
    list_price DESC;
```

## OFFSET FETCH

The **OFFSET** and **FETCH** clauses are the options of the ORDER BY clause. They allow you to limit the number of rows to be returned by a query.

The following illustrates the syntax of the OFFSET and FETCH clauses:
```SQL
ORDER BY column_list [ASC |DESC]
OFFSET offset_row_count {ROW | ROWS}
FETCH {FIRST | NEXT} fetch_row_count {ROW | ROWS} ONLY
```
In this syntax:
- The OFFSET clause specifies the number of rows to skip before starting to return rows from the query. The offset_row_count can be a constant, variable, or parameter that is greater or equal to zero.
- The FETCH clause specifies the number of rows to return after the OFFSET clause has been processed. The offset_row_count can a constant, variable or scalar that is greater or equal to one.
- The OFFSET clause is mandatory while the FETCH clause is optional. Also, the FIRST and NEXT are synonyms respectively so you can use them interchangeably. Similarly, you can use the FIRST and NEXT interchangeably.

**Examples:**

To skip the first 10 products and select the next 10 products, you use both OFFSET and FETCH clauses as follows:
```SQL
SELECT
    product_name,
    list_price
FROM
    production.products
ORDER BY
    list_price,
    product_name 
OFFSET 10 ROWS 
FETCH NEXT 10 ROWS ONLY;
```

To get the top 10 most expensive products you use both OFFSET and FETCH clauses:
```SQL
SELECT
    product_name,
    list_price
FROM
    production.products
ORDER BY
    list_price DESC,
    product_name 
OFFSET 0 ROWS 
FETCH FIRST 10 ROWS ONLY;
```
In this example, the ORDER BY clause sorts the products by their list prices in descending order. Then, the OFFSET clause skips zero row and the FETCH clause fetches the first 10 products from the list.