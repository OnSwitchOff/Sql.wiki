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

## CAST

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
