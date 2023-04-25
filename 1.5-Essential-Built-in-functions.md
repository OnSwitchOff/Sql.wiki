- Null checking: COALESCE, ISNULL
- Conversion: CAST, CONVERT
- Dates: GETDATE, DATEDIFF, DATEADD
- Aggregates: COUNT, MIN, MAX, SUM
- Strings: CHARINDEX, LOWER, UPPER, TRIM, SUBSTRING, STRING_AGG, STRING_SPLIT, LEN, REPLACE

# NULL

In SQL Server, NULL represents data that is missing, or unknown. This means that NULL is not really a value; it's better described as a placeholder for a value. This is also the reason why you can't compare NULL with any value, and not even with another NULL.

## COALESCE()

**COALESCE()** Evaluates the arguments in order and returns the current value of the first expression that initially does not evaluate to NULL.

```SQL
DECLARE @MyInt int -- variable is null until it is set with value.
DECLARE @MyInt2 int -- variable is null until it is set with value.
DECLARE @MyInt3 int -- variable is null until it is set with value.

SET @MyInt3  = 3

SELECT COALESCE (@MyInt, @MyInt2 ,@MyInt3 ,5) -- Returns 3 : value of @MyInt3.
```

## ISNULL()

**ISNULL()** function accepts two parameters, and returns the second parameter if the first one is null.

```SQL
DECLARE @MyInt int -- All variables are null until they are set with values.

SELECT ISNULL(@MyInt, 3) -- Returns 3.
```

# Conversion

When you use two values with different data types, SQL Server will try to convert the lower data type to the higher one before it can process the calculation. This is known as an implicit conversion in SQL Server.

## CAST()

In contrast to implicit conversions, we have explicit conversions where you call the **CAST()** function to explicitly convert a value of one type to another.

The syntax of the CAST() function is as follows:
```SQL
CAST ( expression AS target_type [ ( length ) ] )  
```
In this syntax:
- expression can be a literal value or a valid expression of any type that will be converted.
- target_type is the target data type to which you want to convert the expression. It includes INT, BIT, SQL_VARIANT, etc. Note that it cannot be an alias data type.
- length is an optional integer that specifies the length of the target type. The length defaults to 30.

The CAST() function returns the expression converted to the target data type.

**Examples:**

1. Using the CAST() function to convert a decimal to an integer example

This example uses the CAST() function to convert the decimal number 5.95 to an integer:
```SQL
SELECT CAST(5.95 AS INT) result; -- Returns 5
```

2. Using the CAST() function to convert a decimal to another decimal with different length

The following example uses the CAST() function to convert the decimal number 5.95 to another decimal number with the zero scale:
```SQL
SELECT CAST(5.95 AS DEC(3,0)) result; -- Returns 6
```
When you convert a value of the data types in different places, SQL Server will return a truncated result or a rounded value.

3. Using the CAST() function to convert a string to a datetime value example

This example uses the CAST() function to convert the string '2019-03-14' to a datetime:
```SQL
SELECT CAST('2019-03-14' AS DATETIME) result; -- Returns 2019-03-14 00:00:00.000
```

4. Using CAST() function with arithmetic operators

The following statement uses the CAST() function to convert the monthly sales in 2017 to integer values.
```SQL
SELECT 
    MONTH(order_date) month, 
    CAST(SUM(quantity * list_price * (1 - discount)) AS INT) amount
FROM sales.orders o
    INNER JOIN sales.order_items i ON o.order_id = i.order_id
WHERE 
    YEAR(order_date) = 2017
GROUP BY 
    MONTH(order_date)
ORDER BY 
    month;
```

## CONVERT()

The **CONVERT()** function allows you to convert a value of one type to another.

The following shows the syntax of the CONVERT() function:
```SQL
CONVERT ( target_type [ ( length ) ] , expression [ , style ] )
```
In this syntax:
- target_type is the target data type to which you wan to convert the expression. It includes INT, BIT, SQL_VARIANT, etc. Note that it cannot be an alias data type.
- length is an integer that specifies the length of the target type. The length is optional and defaults to 30.
- expression is a valid expression of any type that will be converted.
- style is an optional integer that determines how the CONVERT() function will translate expression. If style is NULL, the CONVERT() function will return NULL.

The CONVERT() function returns the value of expression translated to the target_type with a specified style.

The CONVERT() is similar to the CAST() function. However, it is specific to SQL Server. In contrast, the CAST() function is a part of ANSI-SQL functions, which is widely available in many other database products.

**Examples:**

1. Using the CONVERT() function to convert a decimal to an integer example

```SQL
SELECT CONVERT(INT, 9.95) result; -- result 9
```

2. Using the CONVERT() function to convert a decimal to another decimal with different length example

This example uses the CONVERT() function to convert the decimal number 9.95 to another decimal number with zero scales:
```SQL
SELECT CAST(9.95 AS DEC(2,0)) result; -- result 10
```

Notice that the rounding and truncation behaviors of the CONVERT() function are the same as the CAST() functions.

3. Using the CONVERT() function to convert a string to a datetime value example

This example uses the CONVERT() function to convert the string '2019-03-14' to a datetime value:
```SQL
SELECT CONVERT(DATETIME, '2019-03-14') result; -- result 2019-03-14 00:00:00.000
```

4. Using the CONVERT() function to convert a datetime value to a string value example

This example uses the CONVERT() function to convert the current date and time to a string with a specific style:
```SQL
SELECT CONVERT(VARCHAR, GETDATE(),13) result; -- result 14 Mar 2019 08:59:01:380
```

# Dates

## GETDATE()

The **GETDATE()** function returns the current system timestamp as a DATETIME value without the database time zone offset.

The DATETIME value is derived from the Operating System (OS) of the server on which the instance of SQL Server is running.

**Examples:**
 
1. Using SQL Server GETDATE() function to get the current system date and time example

This example uses the GETDATE() function to return the current date and time of the OS on which the SQL Server is running:
```SQL
SELECT GETDATE() current_date_time; -- current_date_time 2019-04-28 15:13:26.270
```

2. Using SQL Server GETDATE() function to get the current system date example

To get the current date, you can use the CONVERT() function to convert the DATETIME value to a DATE as follows:
```SQL
SELECT CONVERT(DATE, GETDATE()) [Current Date]; -- Current Date 2019-04-28
```
Similarly, you can use the TRY_CONVERT() and CAST() functions to convert the result of the GETDATE() function to a date:
```SQL
SELECT 
    TRY_CONVERT(DATE, GETDATE()),
    CAST(GETDATE() AS DATE);
```

3. Using SQL Server GETDATE() function to get the current system time example

To get the current time only, you can use the CONVERT(), TRY_CONVERT(), or CAST() function to convert the result of the GETDATE() function to a time:
```SQL
SELECT 
    CONVERT(TIME,GETDATE()),
    TRY_CONVERT(TIME, GETDATE()),
    CAST(GETDATE() AS TIME);
```

### DATEDIFF()

To calculate the difference between two dates in years, months, weeks, etc., you use the **DATEDIFF()** function:
```SQL
DATEDIFF( date_part , start_date , end_date)
```

The DATEDIFF() function accepts three arguments: date_part, start_date, and end_date.
 - date_part is the part of date e.g., a year, a quarter, a month, a week that you want to compare between the start_date and end_date. See the valid date parts in the table below.
- start_date and end_date are the dates to be compared. They must be resolved to values of type DATE, DATETIME, DATETIMEOFFSET, DATETIME2, SMALLATETIME, or TIME.

The DATEDIFF() function returns a value of integer indicating the difference between the start_date and end_date, with the unit specified by date_part.

The DATEDIFF() function returns an error if the result is out of range for integer (-2,147,483,648 to +2,147,483,647). In this case, you should use the DATEDIFF_BIG() function instead.

**Examples:**

1. Using DATEDIFF() function to compare the differences between two date values

This example uses the DATEDIFF() function to compare the difference between two dates in various date parts:
```SQL
DECLARE 
    @start_dt DATETIME2= '2019-12-31 23:59:59.9999999', 
    @end_dt DATETIME2= '2020-01-01 00:00:00.0000000';

SELECT 
    DATEDIFF(year, @start_dt, @end_dt) diff_in_year, 
    DATEDIFF(quarter, @start_dt, @end_dt) diff_in_quarter, 
    DATEDIFF(month, @start_dt, @end_dt) diff_in_month, 
    DATEDIFF(dayofyear, @start_dt, @end_dt) diff_in_dayofyear, 
    DATEDIFF(day, @start_dt, @end_dt) diff_in_day, 
    DATEDIFF(week, @start_dt, @end_dt) diff_in_week, 
    DATEDIFF(hour, @start_dt, @end_dt) diff_in_hour, 
    DATEDIFF(minute, @start_dt, @end_dt) diff_in_minute, 
    DATEDIFF(second, @start_dt, @end_dt) diff_in_second, 
    DATEDIFF(millisecond, @start_dt, @end_dt) diff_in_millisecond;
```

2. Using DATEDIFF() function with table column example

The following example uses the DATEDIFF() function to compare the requested delivery date with the ship date in days and return if the order is on-time or late:
```SQL
SELECT
    order_id, 
    required_date, 
    shipped_date,
    CASE
        WHEN DATEDIFF(day, required_date, shipped_date) < 0
        THEN 'Late'
        ELSE 'OnTime'
    END shipment
FROM 
    sales.orders
WHERE 
    shipped_date IS NOT NULL
ORDER BY 
    required_date;
```

## DATEADD()

The DATEADD() function adds a number to a specified date part of an input date and returns the modified value.

The following shows the syntax of the DATEADD() function:
```SQL
DATEADD (date_part , value , input_date ) 
```

The DATEADD() function accepts three arguments:
- date_part is the part of date to which the DATEADD() function will add the value. (See the valid date parts in the table below)
- value is an integer number to be added to the date_part of the input_date. If the value evaluates to a decimal or float, the function DATEADD() will truncate the decimal fraction part. It will not round the number in this case.
- input_date is a literal date value or an expression which can resolve to a value of type DATE, DATETIME, DATETIMEOFFSET, DATETIME2, SMALLATETIME, or TIME

The function DATEADD() function returns a new date value after adding the value to the date_part.

**Examples:**

1. Add 1 second to 2018-12-31 23:59:59
```SQL
SELECT DATEADD(second, 1, '2018-12-31 23:59:59') result; -- result 2019-01-01 00:00:00.000
```

2. Adding 1 day to 2018-12-31 00:00:00:
```SQL
SELECT DATEADD(day, 1, '2018-12-31 23:59:59') result; -- result 2019-01-01 23:59:59.000
```

3. This example uses the DATEADD() function to calculate the estimated shipped date based on the ordered date:
```SQL
SELECT 
    order_id, 
    customer_id, 
    order_date,
    DATEADD(day, 2, order_date) estimated_shipped_date
FROM 
    sales.orders
WHERE 
    shipped_date IS NULL
ORDER BY 
    estimated_shipped_date DESC;
```

**Handling month examples**

If you add a number of months to a date and the day of the date result does not exist, the DATEADD() function will return the last day of the return month.

```SQL
SELECT DATEADD(month, 4, '2019-05-31') AS result; -- result 2019-09-30 00:00:00.000 
```
In this example, the month of the return date is September. However, day 31 does not exist in September, therefore, the DATEADD() function returns the last day of September (30) as the day for the result date.

Notice that the following query returns the same result:
```SQL
SELECT DATEADD(month,4,'2019-05-30') AS result;
```

# Aggregates

An aggregate function performs a calculation on a set of values, and returns a single value. Except for COUNT(*), aggregate functions ignore null values. Aggregate functions are often used with the GROUP BY clause of the SELECT statement.

All aggregate functions are deterministic. In other words, aggregate functions return the same value each time that they are called, when called with a specific set of input values. The OVER clause may follow all aggregate functions, except the STRING_AGG, GROUPING or GROUPING_ID functions.

Use aggregate functions as expressions only in the following situations:
- The select list of a SELECT statement (either a subquery or an outer query).
- A HAVING clause.

## COUNT()

SQL Server **COUNT()** is an aggregate function that returns the number of items found in a set.

The following shows the syntax of the COUNT() function:
```SQL
COUNT([ALL | DISTINCT  ] expression)
```
In this syntax:
- ALL instructs the COUNT() function to applies to all values. ALL is the default.
- DISTINCT instructs the COUNT() function to return the number of unique non-null values.
- expression is an expression of any type but image, text, or ntext. Note that you cannot use a subquery or an aggregate function in the expression.

The **COUNT(*)** returns the number of rows in a specified table. COUNT(*) does not support DISTINCT and takes no parameters. It counts each row separately and includes rows that contain NULL values.

In summary:
- COUNT(*) counts the number of items in a set. It includes NULL and duplicate values
- COUNT(ALL expression) evaluates the expression for each row in a set and returns the number of non-null values.
- COUNT(DISTINCT expression) evaluates the expression for each row in a set, and returns the number of unique, non-null values.

**Examples:**

1. The COUNT(*) returns all rows in a specified table as illustrated in the following statement:
```SQL
SELECT COUNT(*) val_count
FROM t;
```

2. COUNT(DISTINCT expression) example

The following example uses the COUNT(DISTINCT expression) to return the number of unique, non-null values in the t table:
```SQL
SELECT COUNT(DISTINCT val) val_count
FROM t;
```

3. COUNT(expression) example

The following example uses the COUNT(expression) to return the number of non-null values in the t table:
```SQL
SELECT COUNT(val)
FROM t;
```

4. COUNT() with GROUP BY clause example

The following statement uses the COUNT(*) function to find the number of products in each product category:
```SQL
SELECT 
    category_name,
    COUNT(*) product_count
FROM
    production.products p
    INNER JOIN production.categories c 
    ON c.category_id = p.category_id
GROUP BY 
    category_name
ORDER BY
    product_count DESC;
```
In this example, first, the GROUP BY clause divided the products into groups using category name then the COUNT() function is applied to each group.

5. COUNT() with HAVING clause example

The following statement returns the brand and the number of products for each. In addition, it returns only the brands that have the number of products greater than 20:
```SQL
SELECT 
    brand_name,
    COUNT(*) product_count
FROM
    production.products p
    INNER JOIN production.brands c 
    ON c.brand_id = p.brand_id
GROUP BY 
    brand_name
HAVING
    COUNT(*) > 20
ORDER BY
    product_count DESC;
```

## SUM()

The SQL Server **SUM()** function is an aggregate function that calculates the sum of all or distinct values in an expression.

The syntax of the SUM() function is as follows:
```SQL
SUM([ALL | DISTINCT ] expression)
```
In this syntax:
- ALL instructs the SUM() function to return the sum of all values including duplicates. ALL is used by default.
- DISTINCT instructs the SUM() function to calculate the sum of the only distinct values.
- expression is any valid expression that returns an exact or approximate numeric value. Note that aggregate functions or subqueries are not accepted in the expression.

The SUM() function ignores NULL values.

**Examples:**

1. Simple SQL Server SUM() function example
```SQL
SELECT 
    SUM(quantity) total_stocks
FROM 
    production.stocks;
```

2. SQL Server SUM() function with GROUP BY example

The following statement finds total stocks by store id:
```SQL
SELECT
    store_id,
    SUM(quantity) store_stocks
FROM
    production.stocks
GROUP BY
    store_id;
```
In this example:
- First, the GROUP BY clause divided the stocks by store id into groups.
- Second, the SUM() function is applied to each group to calculate the total stocks for each.

3. SQL Server SUM() function with HAVING clause example

The following statement finds stocks for each product and returns only products whose stocks are greater than 100:
```SQL
SELECT
    product_name,
    SUM(quantity) total_stocks
FROM
    production.stocks s
    INNER JOIN production.products p
        ON p.product_id = s.product_id
GROUP BY
    product_name
HAVING
    SUM(quantity) > 100
ORDER BY
    total_stocks DESC;
```

4. SQL Server SUM() function with expression example

The following example uses an expression in the SUM() function to calculate the net value for each sales order:
```SQL
SELECT
    order_id,
    SUM(
        quantity * list_price * (1 - discount)
    ) net_value
FROM
    sales.order_items
GROUP BY
    order_id
ORDER BY
    net_value DESC;
```

## MAX()

SQL Server **MAX()** function is an aggregate function that returns the maximum value in a set.

The following shows the syntax of the MAX() function:
```SQL
MAX(expression)
```
The MAX() function accepts an expression that can be a column or a valid expression.

Similar to the MIN() function, the MAX() function ignores NULL values and considers all values in the calculation.

**Examples:**

1. SQL Server MAX() with HAVING clause example

The following example finds the brand names and the highest list price for each. In addition, it uses the HAVING clause to filter out all brands whose highest list price are less than or equal 1,000:
```SQL
SELECT
    brand_name,
    MAX(list_price) max_list_price
FROM
    production.products p
    INNER JOIN production.brands b
        ON b.brand_id = p.brand_id 
GROUP BY
    brand_name
HAVING 
    MAX(list_price) > 1000
ORDER BY
    max_list_price DESC;
```

## MIN()

SQL Server **MIN()** function is an aggregate function that allows you to find the minimum value in a set. The following illustrates the syntax of the MIN() function:
```SQL
MIN(expression)
```

The MIN() function accepts an expression that can be a column or a valid expression. The MIN() function applies to all values in a set. It means that the DISTINCT modifier has no effect for the MIN() function.

Note that the MIN() function ignores NULL values.

**Examples:**
 1. SQL Server MIN() with HAVING clause example

The following example uses the MIN() function in the HAVING clause to get the product category with the minimum list price greater than 500.
```SQL
SELECT
    category_name,
    MIN(list_price) min_list_price
FROM
    production.products p
    INNER JOIN production.categories c 
        ON c.category_id = p.category_id 
GROUP BY
    category_name
HAVING
    MIN(list_price) > 500
ORDER BY
    category_name;
```

# Strings

## CHARINDEX()

SQL Server **CHARINDEX()** function searches for a substring inside a string starting from a specified location. It returns the position of the substring found in the searched string, or zero if the substring is not found. The starting position returned is 1-based, not 0-based.

The following shows the syntax of the CHARINDEX() function:
```SQL
CHARINDEX(substring, string [, start_location])
```
In this syntax:
- substring is the substring to search for. Its length is limited to 8,000 characters.
- string can be a literal string, expression or column. It is a string to search.
- start_location is the location at which the search starts. The start_location is an integer, big integer or an expression that evaluates to a value of those data types.

The start_location parameter is optional. If it is skipped, zero, or negative value, the search starts at the beginning of the string.

Note that the CHARINDEX() function can perform both case-sensitive and case-insensitive searches based on the specified collation.

**Examples:**

1. Using CHARINDEX() to perform a single search

The following example uses the CHARINDEX() function to perform a simple search of the string 'SQL' in the 'SQL Server CHARINDEX'
```SQL
SELECT CHARINDEX('SQL', 'SQL Server CHARINDEX') position; -- result 1
```

2. Using CHARINDEX() function to perform a case-insensitive search

This statement shows a case-insensitive search for the string 'SERVER' in 'SQL Server CHARINDEX':
```SQL
SELECT 
    CHARINDEX(
        'SERVER', 
        'SQL Server CHARINDEX'
    ) position;
```

3. Using CHARINDEX() function to perform a case-sensitive search

The following example shows a case-sensitive search for the string 'SERVER' in searched string SQL Server CHARINDEX.
```SQL
SELECT 
    CHARINDEX(
        'SERVER', 
        'SQL Server CHARINDEX' 
        COLLATE Latin1_General_CS_AS
    ) position;
```

4. Using CHARINDEX() function to search for a nonexistent substring

The following example illustrates a search for the substring 'needle' in the string 'This is a haystack'
```SQL
DECLARE @haystack VARCHAR(100);  
SELECT @haystack = 'This is a haystack';  
SELECT CHARINDEX('needle', @haystack); -- position 0
```

5. Using CHARINDEX() function to searching from a specific position

This example uses the start_location parameter to start the search for 'is' at the fifth and tenth character of the string 'This is a my sister':
```SQL
SELECT 
    CHARINDEX('is','This is a my sister',5) start_at_fifth,
    CHARINDEX('is','This is a my sister',10) start_at_tenth;
```

## LOWER()

The **LOWER()** function converts a string into lowercase. The following illustrates the syntax of the LOWER() function:
```SQL
LOWER(input_string)
```
In this syntax, the input_string can be a literal character string, variable, character string expression, or table column.

The type of the input_string must be implicitly convertible to VARCHAR. Otherwise, you must use the CAST() function to convert the input_string explicitly.

The LOWER() function returns the lowercase of the input_string.

**Examples:**

1. Using the LOWER() function with table column

The following statement uses the LOWER() function to convert the first and last names of customers to lowercase before concatenation:
```SQL
SELECT 
    first_name, 
    last_name, 
    CONCAT_WS(
        ' ', 
        LOWER(first_name), 
        LOWER(last_name)
    ) full_name_lowercase
FROM 
    sales.customers
ORDER BY 
    first_name, 
    last_name;
```

## UPPER()

The **UPPER()** function converts an input string into uppercase. The following shows the syntax of the UPPER() function:
```SQL
UPPER(input_string)
```
In this syntax, the input_string can be a literal character string, variable, character string expression, or table column.

The type of the input_string must be implicitly convertible to VARCHAR. Otherwise, you must use the CAST() function to convert the input_string explicitly.

The UPPER() function returns the uppercase form of the input_string.

**Examples:**

1. Using the UPPER() function with table column

The following statement uses the UPPER() function to convert product names uppercase:
```SQL
SELECT 
    product_name, 
    UPPER(product_name) product_name_upper
FROM 
    production.products
ORDER BY 
    product_name;
```

## TRIM()

The **TRIM()** function removes spaces or specified characters from both ends of a string. The following is the syntax of the TRIM() function:
```SQL
TRIM([removed_characters FROM] input_string)
```
In this syntax:
- The removed_characters is a literal, variable, or table column of any non-LOB character type NVARCHAR, VARCHAR, NCHAR, or CHAR that contains characters which will be removed. Note that the NVARCHAR(MAX) and VARCHAR(MAX) types are not allowed. The remove_characters argument is optional. If you skip it, the TRIM() function will return a string after truncating all leading and trailing spaces from the input_string. It has the same effect as using both LTRIM() and RTRIM() function:RTRIM(LTRIM(input_string).
- The input_string is an expression of any character type (NVARCHAR, VARCHAR, NCHAR, or CHAR) where the removed_characters should be removed.

The TRIM() function returns a string where the removed_characters are removed from both left and right sides. It returns NULL if the input_string is NULL.

**Examples:**

1. Remove leading and trailing spaces from a string

```SQL
SELECT 
    TRIM('  Test string    ');
```

2. Using TRIM() function to remove specified characters from both sides of a string

```SQL
SELECT 
    TRIM('.$' FROM '$$$Hello..') result
```

3. Using TRIM() function to clean up leading and trailing spaces in a column of a table

```SQL
UPDATE 
    sales.customers
SET  
    street = TRIM(street);
```

## SUBSTRING()

The **SUBSTRING()** extracts a substring with a specified length starting from a location in an input string.

The following shows the syntax of the SUBSTRING() function:
```SQL
SUBSTRING(input_string, start, length);
```
In this syntax:
- input_string can be a character, binary, text, ntext, or image expression.
- start is an integer that specifies the location where the returned substring starts. Note that the first character in the input_string is 1, not zero.
- length is a positive integer that specifies the number of characters of the substring to be returned. The SUBSTRING() function raises an error if the length is negative. If start + length > the length of input_string, the substring will begin at the start and include the remaining characters of the input_string.

**Examples:**
 1. Using SUBSTRING() function with literal strings

This example extracts a substring with the length of 6, starting from the fifth character, in the 'SQL Server SUBSTRING' string.
```SQL
SELECT SUBSTRING('SQL Server SUBSTRING', 5, 6) result; -- result Server
```

2. Using  SUBSTRING() function with table columns

This example uses the SUBSTRING() function to extract domain from email addresses of customers:
```SQL
SELECT 
    email, 
    SUBSTRING(
        email, 
        CHARINDEX('@', email)+1, 
        LEN(email)-CHARINDEX('@', email)
    ) domain
FROM 
    sales.customers
ORDER BY 
    email;
```
How it works.

First, we used the CHARINDEX() function to search for the ‘@’ character in the email. The domain will start from the @ character plus one.

Then, we used the result of the CHARINDEX() function to determine:

The starting location of the domain: CHARINDEX('@', email) + 1
The length of the domain: LEN(email)-CHARINDEX('@', email)
To count the number of emails per domain, you can use the following query:
```SQL
SELECT 
    SUBSTRING(
        email, 
        CHARINDEX('@', email)+1, 
        LEN(email)-CHARINDEX('@', email)
    ) domain,
    COUNT(email) domain_count
FROM 
    sales.customers
GROUP BY
    SUBSTRING(
            email, 
            CHARINDEX('@', email)+1, 
            LEN(email)-CHARINDEX('@', email)
        );
```

## STRING_AGG()

The **STRING_AGG()** is an aggregate function that concatenates rows of strings into a single string, separated by a specified separator. It does not add the separator at the end of the result string.

The following shows the syntax of the STRING_AGG() function:
```SQL
STRING_AGG ( input_string, separator ) [ order_clause ]
```
In this syntax:
- input_string is any type that can be converted VARCHAR and NVARCHAR when concatenation.
- separator is the separator for the result string. It can be a literal or variable.
- order_clause specifies the sort order of concatenated results using WITHIN GROUP clause:
```SQL
WITHIN GROUP ( ORDER BY expression [ ASC | DESC ] )
```
The STRING_AGG() ignores NULL and it does not add the separator for NULL when performing concatenation.

**Examples:**

1. Using STRING_AGG() function to generate comma-separated values

This example uses the STRING_AGG() function to generate lists of emails of customers by the city:
```SQL
SELECT
    city, 
    STRING_AGG(email,';') email_list
FROM
    sales.customers
GROUP BY
    city;
```

To sort the email list, you use the WITHIN GROUP clause:
```SQL
SELECT
    city, 
    STRING_AGG(email,';') 
        WITHIN GROUP (ORDER BY email) email_list
FROM
    sales.customers
GROUP BY
    city;
```

## STRING_SPLIT()

The **STRING_SPLIT()** function is a table-valued function that splits a string into a table that consists of rows of substrings based on a specified separator.

The following shows the syntax of the STRING_SPLIT() function:
```SQL
STRING_SPLIT ( input_string , separator )  
```
In this syntax:
- input_string is a character-based expression that evaluates to a string of NVARCHAR, VARCHAR, NCHAR, or CHAR.
- separator is a single character used as a separator for splitting.

The STRING_SPLIT() function returns a single-column table, whose column name is value. This result table contains rows which are the substrings.

Note that the values in the value column can be in any sort order. To get the expected order, you need to add the ORDER clause to the SELECT statement:
```SQL
ORDER BY value [ASC|DESC]
```

**Examples:**

1. Using the STRING_SPLIT() function to split comma-separated value string

This example uses the STRING_SPLIT() function to parse a comma-separated list of values:
```SQL
SELECT 
    value  
FROM 
    STRING_SPLIT('red,green,,blue', ',');
```
The third row is empty because the input string contains two consecutive commas (,,). To get non-empty substrings, you add a WHERE clause to the SELECT statement as shown in the following query:
```SQL
SELECT 
    value  
FROM 
    STRING_SPLIT('red,green,,blue', ',')
WHERE
    TRIM(value) <> '';
```

2. Using STRING_SPLIT() function to split a comma-separated string in a column

Sometimes, database tables are not normalized. A typical example of this is when a column can store multiple values separated by a comma (,).

The STRING_SPLIT() can help normalize the data by splitting these multi-valued columns.

Let’s set up a sample table for the demonstration.

First, create a new table named sales.contacts that stores contact information:
```SQL
CREATE TABLE sales.contacts (
    id INT PRIMARY KEY IDENTITY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phones VARCHAR(500)
);
```
Second, insert some contacts into the sales.contacts table:
```SQL
INSERT INTO 
    sales.contacts(first_name, last_name, phones)
VALUES
    ('John','Doe','(408)-123-3456,(408)-123-3457'),
    ('Jane','Doe','(408)-987-4321,(408)-987-4322,(408)-987-4323');
```
Third, use the STRING_SPLIT() function to split the phone numbers and CROSS APPLY to join with the sales.contacts table:
```SQL
SELECT 
    first_name, 
    last_name,
    value phone
FROM 
    sales.contacts
    CROSS APPLY STRING_SPLIT(phones, ',');
```

3. Using the STRING_SPLIT() function with an aggregate function

The following example returns the contacts and the number of phones for each contact:
```SQL
SELECT 
    CONCAT_WS(' ',first_name,last_name) full_name,
    COUNT(value) number_of_phones
FROM 
    sales.contacts
    CROSS APPLY STRING_SPLIT(phones, ',')
GROUP BY 
    CONCAT_WS(' ',first_name,last_name);
```

## LEN()

The **LEN()** function returns the number of characters of an input string, excluding the trailing blanks.

The following shows the syntax of the LEN() function:
```SQL
LEN(input_string)
```
In this syntax, the input_string can be a literal character string, string expression or a column of either character or binary data.

The LEN() function returns a value whose data type is BIGINT if input_string is of the VARCHAR(max), NVARCHAR(max) or VARBINARY(max) data type; otherwise, INT.

**Examples:**

1. Using LEN() function with a literal string

The following example uses the LEN function to return the number of character of the string SQL Server LEN and the same string with trailing blanks.
```SQL
SELECT
    LEN('SQL Server LEN') length, -- 14
    LEN('SQL Server LEN   ') length_with_trailing_blanks; -- 14
```
As you can see, the LEN() function skip the trailing blanks.

2. Using LEN() function with a column

The following statement uses the LEN() function to return the product name, its length, and sorts the products by the length of the product name.
```SQL
SELECT
    product_name,
    LEN(product_name) product_name_length
FROM
    production.products
ORDER BY
    LEN(product_name) DESC;
```

## REPLACE()

To replace all occurrences of a substring within a string with a new substring, you use the **REPLACE()** function as follows:
```SQL
REPLACE(input_string, substring, new_substring);
```
In this syntax:
- input_string is any string expression to be searched.
- substring is the substring to be replaced.
- new_substring is the replacement string.

The REPLACE() function returns a new string in which all occurrences of the substring
are replaced by the new_substring. It returns NULL if any argument is NULL.

**Examples:**

1. Using REPLACE() function with literal strings

The following example uses the REPLACE() function to replace the tea with the coffee in the string 'It is a good tea at the famous tea store.':
```SQL
SELECT 
    REPLACE(
        'It is a good tea at the famous tea store.', 
        'tea', 
        'coffee'
    ) result; -- result It is a good coffee at the famous coffee store.
```

2. Using REPLACE() function with table columns

This example calls the REPLACE() function twice to format the phone number in a new format:
```SQL
SELECT    
	first_name, 
	last_name, 
	phone, 
	REPLACE(REPLACE(phone, '(', ''), ')', '') phone_formatted
FROM    
	sales.customers
WHERE phone IS NOT NULL
ORDER BY 
	first_name, 
	last_name;
```
How it works.
- The first call REPLACE(phone, '(', '') replaces the character ‘(‘ in the phone number by a space e.g., (916) 381-6003 -> 916) 381-6003
- The second call reuses the result of the first call and replaces the character ‘)’ by a space e.g., 916) 381-6003 -> 916 381-6003.

3. Using REPLACE() function to correct data in tables

The REPLACE() function is often used to correct data in a table. For example, replacing the outdated link with the new one.

For example, to change the city code of the phone numbers from 916 to 917, you use the following statement:
```SQL
UPDATE
    sales.customers
SET
    phone = REPLACE(phone,'(916)','(917)')
WHERE
    phone IS NOT NULL;
```
Notice that you should back up the table before performing replacements.