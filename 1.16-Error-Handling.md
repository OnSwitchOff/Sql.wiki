# Error Handling

- Exception types (System Defined, User Defined)
- Nested TRY CATCH constructs
- Error Handling and transactions

## TRY CATCH

The **TRY CATCH** construct allows you to gracefully handle exceptions in SQL Server. To use the TRY CATCH construct, you first place a group of Transact-SQL statements that could cause an exception in a BEGIN TRY...END TRY block as follows:
```SQL
BEGIN TRY  
   -- statements that may cause exceptions
END TRY  
```

Then you use a BEGIN CATCH...END CATCH block immediately after the TRY block:
```SQL
BEGIN CATCH  
   -- statements that handle exception
END CATCH  
```

If the statements between the TRY block complete without an error, the statements between the CATCH block will not execute. However, if any statement inside the TRY block causes an exception, the control transfers to the statements in the CATCH block.

### The CATCH block functions

Inside the CATCH block, you can use the following functions to get the detailed information on the error that occurred:

- ERROR_LINE() returns the line number on which the exception occurred.
- ERROR_MESSAGE() returns the complete text of the generated error message.
- ERROR_PROCEDURE() returns the name of the stored procedure or trigger where the error occurred.
- ERROR_NUMBER() returns the number of the error that occurred.
- ERROR_SEVERITY() returns the severity level of the error that occurred.
- ERROR_STATE() returns the state number of the error that occurred.
Note that you only use these functions in the CATCH block. If you use them outside of the CATCH block, all of these functions will return NULL.

### Nested TRY CATCH constructs

You can nest TRY CATCH construct inside another TRY CATCH construct. However, either a TRY block or a CATCH block can contain a nested TRY CATCH, for example:
```SQL
BEGIN TRY
    --- statements that may cause exceptions
END TRY
BEGIN CATCH
    -- statements to handle exception
    BEGIN TRY
        --- nested TRY block
    END TRY
    BEGIN CATCH
        --- nested CATCH block
    END CATCH
END CATCH
```

**Examples:**

```SQL
CREATE PROC usp_divide(
    @a decimal,
    @b decimal,
    @c decimal output
) AS
BEGIN
    BEGIN TRY
        SET @c = @a / @b;
    END TRY
    BEGIN CATCH
        SELECT  
            ERROR_NUMBER() AS ErrorNumber  
            ,ERROR_SEVERITY() AS ErrorSeverity  
            ,ERROR_STATE() AS ErrorState  
            ,ERROR_PROCEDURE() AS ErrorProcedure  
            ,ERROR_LINE() AS ErrorLine  
            ,ERROR_MESSAGE() AS ErrorMessage;  
    END CATCH
END;
GO
```
In this stored procedure, we placed the formula inside the TRY block and called the CATCH block functions ERROR_* inside the CATCH block.

### SQL Serer TRY CATCH with transactions

Inside a CATCH block, you can test the state of transactions by using the XACT_STATE() function.
- If the XACT_STATE() function returns -1, it means that an uncommittable transaction is pending, you should issue a ROLLBACK TRANSACTION statement.
- In case the XACT_STATE() function returns 1, it means that a committable transaction is pending. You can issue a COMMIT TRANSACTION statement in this case.
- If the XACT_STATE() function return 0, it means no transaction is pending, therefore, you don’t need to take any action.
- It is a good practice to test your transaction state before issuing a COMMIT TRANSACTION or ROLLBACK TRANSACTION statement in a CATCH block to ensure consistency.

**Examples:**

1. Using TRY CATCH with transactions example

First, set up two new tables sales.persons and sales.deals for demonstration:
```SQL
CREATE TABLE sales.persons
(
    person_id  INT
    PRIMARY KEY IDENTITY, 
    first_name NVARCHAR(100) NOT NULL, 
    last_name  NVARCHAR(100) NOT NULL
);

CREATE TABLE sales.deals
(
    deal_id   INT
    PRIMARY KEY IDENTITY, 
    person_id INT NOT NULL, 
    deal_note NVARCHAR(100), 
    FOREIGN KEY(person_id) REFERENCES sales.persons(
    person_id)
);

insert into 
    sales.persons(first_name, last_name)
values
    ('John','Doe'),
    ('Jane','Doe');

insert into 
    sales.deals(person_id, deal_note)
values
    (1,'Deal for John Doe');
```

Next, create a new stored procedure named usp_report_error that will be used in a CATCH block to report the detailed information of an error:
```SQL
CREATE PROC usp_report_error
AS
    SELECT   
        ERROR_NUMBER() AS ErrorNumber  
        ,ERROR_SEVERITY() AS ErrorSeverity  
        ,ERROR_STATE() AS ErrorState  
        ,ERROR_LINE () AS ErrorLine  
        ,ERROR_PROCEDURE() AS ErrorProcedure  
        ,ERROR_MESSAGE() AS ErrorMessage;  
GO
```

Then, develop a new stored procedure that deletes a row from the sales.persons table:
```SQL
CREATE PROC usp_delete_person(
    @person_id INT
) AS
BEGIN
    BEGIN TRY
        BEGIN TRANSACTION;
        -- delete the person
        DELETE FROM sales.persons 
        WHERE person_id = @person_id;
        -- if DELETE succeeds, commit the transaction
        COMMIT TRANSACTION;  
    END TRY
    BEGIN CATCH
        -- report exception
        EXEC usp_report_error;
        
        -- Test if the transaction is uncommittable.  
        IF (XACT_STATE()) = -1  
        BEGIN  
            PRINT  N'The transaction is in an uncommittable state.' +  
                    'Rolling back transaction.'  
            ROLLBACK TRANSACTION;  
        END;  
        
        -- Test if the transaction is committable.  
        IF (XACT_STATE()) = 1  
        BEGIN  
            PRINT N'The transaction is committable.' +  
                'Committing transaction.'  
            COMMIT TRANSACTION;     
        END;  
    END CATCH
END;
GO
```

In this stored procedure, we used the XACT_STATE() function to check the state of the transaction before performing COMMIT TRANSACTION or ROLLBACK TRANSACTION inside the CATCH block.

After that, call the usp_delete_person stored procedure to delete the person id 2:
```SQL
EXEC usp_delete_person 2;
```

Finally, call the stored procedure usp_delete_person to delete person id 1:
```SQL
EXEC usp_delete_person 1;
```

## Raising and Throwing Errors

We also have the ability to raise errors of our own. SQL Server provides two functions to raise errors: **RAISERROR()** and **THROW()**.

```SQL
RAISERROR ( { msg_id | msg_str | @local_variable }       
{ ,severity ,state }
[ ,argument [ ,...n ] ] )
[ WITH option [ ,...n ] ]
```
Within the RAISERROR() function, we have multiple parameters for the message ID, the severity and state of the error, as well as additional arguments such as strings or numbers.

In the following example, we are attempting to select a product of a given product_id from the products table. If the SELECT statement does not find the product, it will raise an error stating that “No product with id 5” was found, with a severity level of 11 and a state of 1. Note that in RAISERROR(), we are allowed to use parameter placeholder such as %s and %d unlike THROW.
```SQL
DECLARE @product_id INT = 5;
IF NOT EXISTS (SELECT * FROM products WHERE product_id = @product_id)
    RAISERROR('No product with id %d.', 11, 1, @product_id);
ELSE
    SELECT * FROM products WHERE product_id = @product_id;
```

For a THROW statement, the parameters we pass in are the error number, error message, and error state. If we do not specify parameters for our THROW statement, it will re-throw the original error statement. One key note about the syntax is that THROW does not allow you to specify the severity of the error, setting it to 16 for all.
```SQL
THROW [ { error_number },  
        { message },  
        { state } ]   
[ ; ]
```

Another key note about THROW when using it within CATCH statements is that order matters. If we place our THROW before any lines of code within the CATCH statement, it will re-throw the original error, ignoring the lines of code after it within the CATCH statement. If it is placed after, however, any code preceding it will run and then it will THROW the error.

In the following example, we are trying to SELECT all information about a member from staff with a particular staff_id. If the statement does not find a member with that corresponding staff_id, we THROW an error with error number 50001, error message stating ‘No staff member with such id’, and a state of 1.

```SQL
DECLARE @staff_id INT = 4;
IF NOT EXISTS (SELECT * FROM staff WHERE staff_id = @staff_id)
    -- Invoke the THROW statement with parameters
    THROW 50001, 'No staff member with such id', 1;
ELSE
    SELECT * FROM staff WHERE staff_id = @staff_id
```

I previously mentioned that THROW does not allow for placeholder parameters when generating an error message. We are, however, able to generate customized error messages through other means. If we generate our custom error message and declare it as a variable, we can then pass that variable within the message parameter. We can achieve this by either utilizing CONCAT() or FORMATMESSAGE() to help generate our messages with parameters.
```SQL
DECLARE @first_name NVARCHAR(20) = 'Pedro';
-- Concat the message
DECLARE @my_message NVARCHAR(500) =
    CONCAT('There is no staff member with ', @first_name, ' as the first name.');
IF NOT EXISTS (SELECT * FROM staff WHERE first_name = @first_name)
    -- Throw the error
    THROW 50000, @my_message, 1;
```


