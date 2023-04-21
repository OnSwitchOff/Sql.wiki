## Computed Columns
Let’s create a new table named persons for the demonstrations:
```SQL
CREATE TABLE persons
(
    person_id  INT PRIMARY KEY IDENTITY, 
    first_name NVARCHAR(100) NOT NULL, 
    last_name  NVARCHAR(100) NOT NULL, 
    dob        DATE
);
```
And insert two rows into the the persons table:
```SQL
INSERT INTO 
    persons(first_name, last_name, dob)
VALUES
    ('John','Doe','1990-05-01'),
    ('Jane','Doe','1995-03-01');
```
To query the full names of people in the persons table, you normally use the CONCAT() function or the + operator as follows:
```SQL
SELECT
    person_id,
    first_name + ' ' + last_name AS full_name,
    dob
FROM
    persons
ORDER BY
    full_name;
```

Adding the full_name expression first_name + ' ' + last_name in every query is not convenient.

Fortunately, SQL Server provides us with a feature called **computed columns** that allows you to add a new column to a table with the value derived from the values of other columns in the same table.

For example, you can add the full_name column to the persons table by using the ALTER TABLE ADD column as follows:
```SQL
ALTER TABLE persons
ADD full_name AS (first_name + ' ' + last_name);
```
Every time you query data from the persons table, SQL Server computes the value for the full_name column based on the expression first_name + ' ' + last_name and returns the result.

Here is the new query, which is more compact:
```SQL
SELECT 
    person_id, 
    full_name, 
    dob
FROM 
    persons
ORDER BY 
    full_name;
```

### Persisted computed columns

Computed columns can be persisted. It means that SQL Server physically stores the data of the computed columns on disk.

When you change data in the table, SQL Server computes the result based on the expression of the computed columns and stores the results in these persisted columns physically. When you query the data from the persisted computed columns, SQL Server just needs to retrieve data without doing any calculation. This avoids calculation overhead with the cost of extra storage.

Note that a computed column is persisted only if its expression is deterministic. It means that for a set of inputs, the expression always returns the same result.

To add a new computed column to an existing table, you use the following syntax:
```SQl
ALTER TABLE table_name
ADD column_name AS expression [PERSISTED];
```

In this syntax:
- First, specify the name of the table to which you want to add the computed column.
- Second, specify the computed column name with the expression that returns the values for the column.
- Third, if the expression is deterministic and you want to store the data of the computed column physically, you can use the PERSISTED property.

Note that you can create an index on a persisted computed column to improve the speed of data retrieval from the computed column. It is a good alternative solution for function-based indexes of Oracle or indexes on expressions of PostgreSQL.

To define a computed column when you create a table, you use the following syntax:
```SQL
CREATE TABLE table_name(
    ...,
    column_name AS expression [PERSISTED],
    ...
);
```

**Examples:**

1. Add a new computed column to an existing table

```SQL
ALTER TABLE persons
ADD full_name AS (first_name + ' ' + last_name) PERSISTED;
```