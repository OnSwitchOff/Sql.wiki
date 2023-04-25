# Advanced Modifying Data

- MERGE
- INSERT INTO SELECT
- SELECT INTO

## MERGE

Suppose, you have two table called source and target tables, and you need to update the target table based on the values matched from the source table. There are three cases:
- The source table has some rows that do not exist in the target table. In this case, you need to insert rows that are in the source table into the target table.
- The target table has some rows that do not exist in the source table. In this case, you need to delete rows from the target table.
- The source table has some rows with the same keys as the rows in the target table. However, these rows have different values in the non-key columns. In this case, you need to update the rows in the target table with the values coming from the source table.

If you use the INSERT, UPDATE, and DELETE statement individually, you have to construct three separate statements to update the data to the target table with the matching rows from the source table.

However, SQL Server provides the MERGE statement that allows you to perform three actions at the same time. The following shows the syntax of the **MERGE** statement:
```SQL
MERGE target_table USING source_table
ON merge_condition
WHEN MATCHED
    THEN update_statement
WHEN NOT MATCHED
    THEN insert_statement
WHEN NOT MATCHED BY SOURCE
    THEN DELETE;
```
First, you specify the target table and the source table in the MERGE clause.

Second, the merge_condition determines how the rows from the source table are matched to the rows from the target table. It is similar to the join condition in the join clause. Typically, you use the key columns either primary key or unique key for matching.

Third, the merge_condition results in three states: MATCHED, NOT MATCHED, and NOT MATCHED BY SOURCE.
- MATCHED: these are the rows that match the merge condition. In the diagram, they are shown as blue. For the matching rows, you need to update the rows columns in the target table with values from the source table.
- NOT MATCHED: these are the rows from the source table that does not have any matching rows in the target table. In the diagram, they are shown as orange. In this case, you need to add the rows from the source table to the target table. Note that NOT MATCHED is also known as NOT MATCHED BY TARGET.
- NOT MATCHED BY SOURCE: these are the rows in the target table that does not match any rows in the source table. They are shown as green in the diagram. If you want to synchronize the target table with the data from the source table, then you will need to use this match condition to delete rows from the target table.

**Examples:**

1. MERGE statement example

Suppose we have two table sales.category and sales.category_staging that store the sales by product category.
```SQL
CREATE TABLE sales.category (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(255) NOT NULL,
    amount DECIMAL(10 , 2 )
);

INSERT INTO sales.category(category_id, category_name, amount)
VALUES(1,'Children Bicycles',15000),
    (2,'Comfort Bicycles',25000),
    (3,'Cruisers Bicycles',13000),
    (4,'Cyclocross Bicycles',10000);

CREATE TABLE sales.category_staging (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(255) NOT NULL,
    amount DECIMAL(10 , 2 )
);

INSERT INTO sales.category_staging(category_id, category_name, amount)
VALUES(1,'Children Bicycles',15000),
    (3,'Cruisers Bicycles',13000),
    (4,'Cyclocross Bicycles',20000),
    (5,'Electric Bikes',10000),
    (6,'Mountain Bikes',10000);
```

To update data to the sales.category (target table) with the values from the sales.category_staging (source table), you use the following MERGE statement:
```SQL
MERGE sales.category t 
    USING sales.category_staging s
ON (s.category_id = t.category_id)
WHEN MATCHED
    THEN UPDATE SET 
        t.category_name = s.category_name,
        t.amount = s.amount
WHEN NOT MATCHED BY TARGET 
    THEN INSERT (category_id, category_name, amount)
         VALUES (s.category_id, s.category_name, s.amount)
WHEN NOT MATCHED BY SOURCE 
    THEN DELETE;
```
In this example, we used the values in the category_id columns in both tables as the merge condition.
- First, the rows with id 1, 3, 4 from the sales.category_staging table matches with the rows from the target table, therefore, the MERGE statement updates the values in category name and amount columns in the sales.category table.
- Second, the rows with id 5 and 6 from the sales.category_staging table do not exist in the sales.category table, so the MERGE statement inserts these rows into the target table.
- Third, the row with id 2 from the sales.category table does not exist in the sales.sales_staging table, therefore, the MERGE statement deletes this row.

As a result of the merger, the data in the sales.category table is fully synchronized with the data in the sales.category_staging table.

## INSERT INTO SELECT

To insert data from other tables into a table, you use the following SQL Server **INSERT INTO SELECT** statement:
```SQL
INSERT  [ TOP ( expression ) [ PERCENT ] ] 
INTO target_table (column_list)
query
```
In this syntax, the statement inserts rows returned by the query into the target_table.

The query is any valid SELECT statement that retrieves data from other tables. It must return the values that are corresponding to the columns specified in the column_list.

The TOP clause part is optional. It allows you to specify the number of rows returned by the query to be inserted into the target table. If you use the PERCENT option, the statement will insert the percent of rows instead. Note that it is a best practice to always use the TOP clause with the ORDER BY clause.

**Examples:**

1. Insert all rows from another table example

The following statement inserts all addresses from the customers table into the addresses table:
```SQL
INSERT INTO sales.addresses (street, city, state, zip_code) 
SELECT
    street,
    city,
    state,
    zip_code
FROM
    sales.customers
ORDER BY
    first_name,
    last_name; 
```

2. Insert some rows from another table example

Sometimes, you just need to insert some rows from another table into a table. In this case, you limit the number of rows returned from the query by using conditions in the WHERE clause.

The following statement adds the addresses of the stores located in Santa Cruz and Baldwin to the addresses table:
```SQL
INSERT INTO 
    sales.addresses (street, city, state, zip_code) 
SELECT
    street,
    city,
    state,
    zip_code
FROM
    sales.stores
WHERE
    city IN ('Santa Cruz', 'Baldwin')
```

3.  Insert the top percent of rows

The following statement inserts the top 10 percent of rows from the customers table sorted by first names and last names into the addresses table:
```SQL
INSERT TOP (10) PERCENT  
INTO sales.addresses (street, city, state, zip_code) 
SELECT
    street,
    city,
    state,
    zip_code
FROM
    sales.customers
ORDER BY
    first_name,
    last_name;
```

## SELECT INTO

The SELECT INTO statement creates a new table and inserts rows from the query into it.

The following SELECT INTO statement creates the destination table and copies rows, which satisfy the WHERE condition, from the source table to the destination table:
```SQL
SELECT 
    select_list
INTO 
    destination
FROM 
    source
[WHERE condition]
```
If you want to copy the partial data from the source table, you use the WHERE clause to specify which rows to copy. Similarly, you can specify which columns from the the source table to copy to the destination table by specifying them in the select list.

Note that SELECT INTO statement does not copy constraints such as primary key and indexes from the source table to the destination table.

**Examples:**

1. Using SQL Server SELECT INTO to copy table within the same database example

First, create a new schema for storing the new table.
```SQL
CREATE SCHEMA marketing;
GO
```

Second, create the marketing.customers table like the sales.customers table and copy all rows from the sales.customers table to the marketing.customers table:
```SQL
SELECT 
    *
INTO 
    marketing.customers
FROM 
    sales.customers;
```

Third, query data from the the marketing.customers table to verify the copy:
```SQL
SELECT 
    *
FROM 
    marketing.customers;
```

2. Using SQL Server SELECT INTO statement to copy table across databases

First, create a new database named TestDb for testing:
```SQL
CREATE DATABASE TestDb;
GO
```

Second, copy the sales.customers from the current database (BikeStores) to the TestDb.dbo.customers table. This time, we just copy the customer identification, first name, last name, and email of customers who locate in California:
```SQL
SELECT    
    customer_id, 
    first_name, 
    last_name, 
    email
INTO 
    TestDb.dbo.customers
FROM    
    sales.customers
WHERE 
    state = 'CA';
```

Third, query data from the TestDb.dbo.customers to verify the copy:
```SQL
SELECT 
    * 
FROM 
    TestDb.dbo.customers;
```