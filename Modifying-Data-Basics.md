The SQL commands for modifying data such as insert, delete, and update are referred to as **data manipulation language** (DML).
- INSERT
- UPDATE
- DELETE

## INSERT
To add one or more rows into a table, you use the **INSERT** statement.

The following illustrates the most basic form of the INSERT statement:
```SQL
INSERT INTO table_name (column_list)
VALUES (value_list);
```
First, you specify the name of the table which you want to insert.
 
Second, you specify a list of one or more columns in which you want to insert data. You must enclose the column list in parentheses and separate the columns by commas.

If a column of a table does not appear in the column list, SQL Server must be able to provide a value for insertion or the row cannot be inserted.

SQL Server automatically uses the following value for the column that is available in the table but does not appear in the column list of the INSERT statement:
- The next incremental value if the column has an IDENTITY property.
- The default value if the column has a default value specified.
- The current timestamp value if the data type of the column is a timestamp data type.
- The NULL if the column is nullable.
- The calculated value if the column is a computed column.

Third, you provide a list of values to be inserted in the VALUES clause. Each column in the column list must have a corresponding value in the value list. Also, you must enclose the value list in parentheses.

**Examples:**

1. Basic INSERT example
```SQL
INSERT INTO sales.promotions (
    promotion_name,
    discount,
    start_date,
    expired_date
)
VALUES(
    '2018 Summer Promotion',
     0.15,
    '20180601',
    '20180901'
);
```
In this example, we specified values for four columns in the promotions table. We did not specify a value for the promotion_id column because SQL Server provides the value for this column automatically.

If the INSERT statement executes successfully, you will get the number of rows inserted. 

2. Insert and return inserted values

To capture the inserted values, you use the OUTPUT clause. For example, the following statement inserts a new row into the promotions table and returns the inserted value of the promotion_id column:
```SQL
INSERT INTO sales.promotions (
    promotion_name,
    discount,
    start_date,
    expired_date
) OUTPUT
    inserted.promotion_id,
    inserted.promotion_name,
    inserted.discount,
    inserted.start_date,
    inserted.expired_date
VALUES(
      '2018 Fall Promotion',
       0.15,
      '20181001',
      '20181101'
);
```

3. Insert explicit values into the identity column

Typically, you don’t specify a value for the identity column because SQL Server will provide the value automatically.

However, in some situations, you may want to insert a value into the identity column such as data migration.

To insert explicit value for the identity column, you must execute the following statement first:
```SQL
SET IDENTITY_INSERT table_name ON;
```
To switch the identity insert off, you use the similar statement:
```SQL
SET IDENTITY_INSERT table_name OFF;
```
The following statements to insert a value for the identity column:
```SQL
SET IDENTITY_INSERT sales.promotions ON;
INSERT INTO sales.promotions (
    promotion_id,
    promotion_name,
    discount,
    start_date,
    expired_date
)
VALUES(
     4,
    '2019 Spring Promotion',
     0.25,
    '20190201',
    '20190301'
    );
SET IDENTITY_INSERT sales.promotions OFF;
```

## INSERT Multiple Rows

To add multiple rows to a table at once, you use the following form of the INSERT statement:
```SQL
INSERT INTO table_name (column_list)
VALUES
    (value_list_1),
    (value_list_2),
    ...
    (value_list_n);
```
In this syntax, instead of using a single list of values, you use multiple comma-separated lists of values for insertion.

The number of rows that you can insert at a time is 1,000 rows using this form of the INSERT statement. If you want to insert more rows than that, you should consider using multiple INSERT statements, BULK INSERT or a derived table.

Note that this INSERT multiple rows syntax is only supported in SQL Server 2008 or later.

To insert multiple rows returned from a SELECT statement, you use the INSERT INTO SELECT statement.

**Examples:**

1. Inserting multiple rows example

The following statement inserts multiple rows to the sales.promotions table:
```SQL
INSERT INTO sales.promotions (
    promotion_name,
    discount,
    start_date,
    expired_date
)
VALUES
    (
        '2019 Summer Promotion',
        0.15,
        '20190601',
        '20190901'
    ),
    (
        '2019 Fall Promotion',
        0.20,
        '20191001',
        '20191101'
    ),
    (
        '2019 Winter Promotion',
        0.25,
        '20191201',
        '20200101'
    );
```

2. Inserting multiple rows and returning the inserted id list example

```SQL
INSERT INTO 
	sales.promotions ( 
		promotion_name, discount, start_date, expired_date
	)
OUTPUT inserted.promotion_id
VALUES
	('2020 Summer Promotion',0.25,'20200601','20200901'),
	('2020 Fall Promotion',0.10,'20201001','20201101'),
	('2020 Winter Promotion', 0.25,'20201201','20210101');
```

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

3. Insert the top N of rows

```SQL
INSERT TOP (10) 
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
4. Insert the top percent of rows

Instead of using an absolute number of rows, you can insert a percent number of rows into a table.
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