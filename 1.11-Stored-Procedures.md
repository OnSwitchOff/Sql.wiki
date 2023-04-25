# Stored Procedures

SQL Server stored procedures are used to group one or more Transact-SQL statements into logical units. The stored procedure is stored as a named object in the SQL Server Database Server.

When you call a stored procedure for the first time, SQL Server creates an execution plan and stores it in the cache. In the subsequent executions of the stored procedure, SQL Server reuses the plan to execute the stored procedure very fast with reliable performance.

## Creating a simple stored procedure

The following SELECT statement returns a list of products from the products table in the BikeStores sample database:
```SQL
SELECT 
	product_name, 
	list_price
FROM 
	production.products
ORDER BY 
	product_name;
```

To create a stored procedure that wraps this query, you use the CREATE PROCEDURE statement as follows:
```SQL
CREATE PROCEDURE uspProductList
AS
BEGIN
    SELECT 
        product_name, 
        list_price
    FROM 
        production.products
    ORDER BY 
        product_name;
END;
```
In this syntax:
- The uspProductList is the name of the stored procedure.
- The AS keyword separates the heading and the body of the stored procedure.
- If the stored procedure has one statement, the BEGIN and END keywords surrounding the statement are optional. However, it is a good practice to include them to make the code clear.

Note that in addition to the CREATE PROCEDURE keywords, you can use the CREATE PROC keywords to make the statement shorter.

## Executing a stored procedure

To execute a stored procedure, you use the EXECUTE or EXEC statement followed by the name of the stored procedure:
```SQL
EXECUTE sp_name;
-- or
EXEC sp_name;
```
where sp_name is the name of the stored procedure that you want to execute.

## Modifying a stored procedure

To modify an existing stored procedure, you use the ALTER PROCEDURE statement.

Second, change the body of the stored procedure by sorting the products by list prices instead of product names:
```SQL
 ALTER PROCEDURE uspProductList
    AS
    BEGIN
        SELECT 
            product_name, 
            list_price
        FROM 
            production.products
        ORDER BY 
            list_price 
    END;
```

## Deleting a stored procedure
To delete a stored procedure, you use the DROP PROCEDURE or DROP PROC statement:
```SQL
DROP PROCEDURE sp_name;
-- or
DROP PROC sp_name;
```
where sp_name is the name of the stored procedure that you want to delete.

## Creating a stored procedure with one parameter

You can create a stored procedure that wraps this query using the CREATE PROCEDURE statement:
```SQL
CREATE PROCEDURE uspFindProducts
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    ORDER BY
        list_price;
END;
```
However, this time we can add a parameter to the stored procedure to find the products whose list prices are greater than an input price:
```SQL
ALTER PROCEDURE uspFindProducts(@min_list_price AS DECIMAL)
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    WHERE
        list_price >= @min_list_price
    ORDER BY
        list_price;
END;
```
In this example:
- First, we added a parameter named @min_list_price to the uspFindProducts stored procedure. Every parameter must start with the @ sign. The AS DECIMAL -keywords specify the data type of the @min_list_price parameter. The parameter must be surrounded by the opening and closing brackets.
- Second, we used @min_list_price parameter in the WHERE clause of the SELECT statement to filter only the products whose list prices are greater than or equal to the @min_list_price.

## Executing a stored procedure with one parameter

To execute the uspFindProducts stored procedure, you pass an argument to it as follows:
```SQL
EXEC uspFindProducts 100;
```

## Creating a stored procedure with multiple parameters

Stored procedures can take one or more parameters. The parameters are separated by commas.

The following statement modifies the uspFindProducts stored procedure by adding one more parameter named @max_list_price to it:
```SQL
ALTER PROCEDURE uspFindProducts(
    @min_list_price AS DECIMAL
    ,@max_list_price AS DECIMAL
)
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    WHERE
        list_price >= @min_list_price AND
        list_price <= @max_list_price
    ORDER BY
        list_price;
END;
```
Once the stored procedure is modified successfully, you can execute it by passing two arguments, one for @min_list_price and the other for @max_list_price:
```SQL
EXECUTE uspFindProducts 900, 1000;
```
### Using named parameters

In case stored procedures have multiple parameters, it is better and more clear to execute the stored procedures using named parameters.

For example, the following statement executes the uspFindProducts stored procedure using the named parameters @min_list_priceand @max_list_price:
```SQL
EXECUTE uspFindProducts 
    @min_list_price = 900, 
    @max_list_price = 1000;
```
The result of the stored procedure is the same however the statement is more obvious.

## Creating text parameters
The following statement adds the @name parameter as a character string parameter to the stored procedure.
```SQL
ALTER PROCEDURE uspFindProducts(
    @min_list_price AS DECIMAL
    ,@max_list_price AS DECIMAL
    ,@name AS VARCHAR(max)
)
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    WHERE
        list_price >= @min_list_price AND
        list_price <= @max_list_price AND
        product_name LIKE '%' + @name + '%'
    ORDER BY
        list_price;
END;
```
Once the stored procedure is altered successfully, you can execute it as follows:
```SQL
EXECUTE uspFindProducts 
    @min_list_price = 900, 
    @max_list_price = 1000,
    @name = 'Trek';
```
In this statement, we used the uspFindProducts stored procedure to find the product whose list prices are in the range of 900 and 1,000 and their names contain the word Trek.

## Creating optional parameters

SQL Server allows you to specify default values for parameters so that when you call stored procedures, you can skip the parameters with default values.
```SQL
ALTER PROCEDURE uspFindProducts(
    @min_list_price AS DECIMAL = 0
    ,@max_list_price AS DECIMAL = 999999
    ,@name AS VARCHAR(max)
)
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    WHERE
        list_price >= @min_list_price AND
        list_price <= @max_list_price AND
        product_name LIKE '%' + @name + '%'
    ORDER BY
        list_price;
END;
```
Once the stored procedure is compiled, you can execute it without passing the arguments to @min_list_price and @max_list_price parameters:
```SQL
EXECUTE uspFindProducts 
    @name = 'Trek';
```
In this case, the stored procedure used 0 for @min_list_price parameter and 999,999 for the @max_list_price parameter when it executed the query.

The @min_list_price and @max_list_price parameters are called optional parameters.

Of course, you can also pass the arguments to the optional parameters. For example, the following statement returns all products whose list prices are greater or equal to 6,000 and the names contain the word Trek:
```SQL
EXECUTE uspFindProducts 
    @min_list_price = 6000,
    @name = 'Trek';
```

## Using NULL as the default value

In the uspFindProducts stored procedure, we used 999,999 as the default maximum list price. This is not robust because in the future you may have products with the list prices that are greater than that.

A typical technique to avoid this is to use NULL as the default value for the parameters:
```SQL
ALTER PROCEDURE uspFindProducts(
    @min_list_price AS DECIMAL = 0
    ,@max_list_price AS DECIMAL = NULL
    ,@name AS VARCHAR(max)
)
AS
BEGIN
    SELECT
        product_name,
        list_price
    FROM 
        production.products
    WHERE
        list_price >= @min_list_price AND
        (@max_list_price IS NULL OR list_price <= @max_list_price) AND
        product_name LIKE '%' + @name + '%'
    ORDER BY
        list_price;
END;
```
The following statement executes the uspFindProducts stored procedure to find the product whose list prices are greater or equal to 500 and names contain the word Haro.
```SQL
EXECUTE uspFindProducts 
    @min_list_price = 500,
    @name = 'Haro';
```

## Creating output parameters

To create an output parameter for a stored procedure, you use the following syntax:
```SQL
parameter_name data_type OUTPUT
```
A stored procedure can have many output parameters. In addition, the output parameters can be in any valid data type e.g., integer, date, and varying character.

For example, the following stored procedure finds products by model year and returns the number of products via the @product_count output parameter:
```SQL
CREATE PROCEDURE uspFindProductByModel (
    @model_year SMALLINT,
    @product_count INT OUTPUT
) AS
BEGIN
    SELECT 
        product_name,
        list_price
    FROM
        production.products
    WHERE
        model_year = @model_year;

    SELECT @product_count = @@ROWCOUNT;
END;
```
In this stored procedure:
- First, we created an output parameter named @product_count to store the number of products found
- Second, after the SELECT statement, we assigned the number of rows returned by the query(@@ROWCOUNT) to the @product_count parameter.

Note that the @@ROWCOUNT is a system variable that returns the number of rows read by the previous statement.

Once you execute the CREATE PROCEDURE statement above, the uspFindProductByModel stored procedure is compiled and saved in the database catalog.

### Calling stored procedures with output parameters

To call a stored procedure with output parameters, you follow these steps:
- First, declare variables to hold the values returned by the output parameters
- Second, use these variables in the stored procedure call.

For example, the following statement executes the uspFindProductByModel stored procedure:
```SQL
DECLARE @count INT;

EXEC uspFindProductByModel
    @model_year = 2018,
    @product_count = @count OUTPUT;

SELECT @count AS 'Number of products found';
```
In this example:
- First, declare the @count variable to hold the the value of the output parameter of the stored procedure
- Then, execute the uspFindProductByModel stored procedure and passing the parameters

In this statement, the model_year is 2018 and the @count variable assigns the value of the output parameter @product_count.

Note that if you forget the OUTPUT keyword after the @count variable, the @count variable will be NULL.

Finally, show the value of the @count variable:
```SQL
SELECT @count AS 'Number of products found';
```