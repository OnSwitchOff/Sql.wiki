# Querying Data Basics

- SELECT, DISTINCT
- WHERE, conditions (AND, OR, BETWEEN, IN, LIKE, NOT)
- ORDER BY
- JOIN
- GROUP BY, HAVING
- UNION
- TOP, OFFSET FETCH

### SELECT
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
### WHERE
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