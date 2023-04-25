# User Defined Functions(UDFs)

Like functions in programming languages, SQL Server user-defined functions are routines that accept parameters, perform an action, such as a complex calculation, and return the result of that action as a value. The return value can either be a single scalar value or a result set.

## Benefits of user-defined functions
- Modular programming. You can create the function once, store it in the database, and call it any number of times in your program. User-defined functions can be modified independently of the program source code.
- Faster execution. Similar to stored procedures, Transact-SQL user-defined functions reduce the compilation cost of Transact-SQL code by caching the plans and reusing them for repeated executions. This means the user-defined function doesn't need to be reparsed and reoptimized with each use resulting in much faster execution times.
- CLR functions offer significant performance advantage over Transact-SQL functions for computational tasks, string manipulation, and business logic. Transact-SQL functions are better suited for data-access intensive logic.
- Reduce network traffic. An operation that filters data based on some complex constraint that can't be expressed in a single scalar expression can be expressed as a function. The function can then be invoked in the WHERE clause to reduce the number of rows sent to the client.

Transact-SQL UDFs in queries can only be executed on a single thread (serial execution plan). Therefore using UDFs inhibits parallel query processing. For more information about parallel query processing, see the [Query Processing Architecture Guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide?view=sql-server-ver16#parallel-query-processing).

## Types of functions
- **Scalar functions**

User-defined scalar functions return a single data value of the type defined in the RETURNS clause. For an inline scalar function, the returned scalar value is the result of a single statement. For a multistatement scalar function, the function body can contain a series of Transact-SQL statements that return the single value. The return type can be any data type except text, ntext, image, cursor, and timestamp.For examples, see [Create user-defined functions (database engine)](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine?view=sql-server-ver16#Scalar).

- **Table-valued functions**

User-defined table-valued functions (TVFs) return a table data type. For an inline table-valued function, there is no function body; the table is the result set of a single SELECT statement. For examples, see [Create user-defined functions (database engine)](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine?view=sql-server-ver16#TVF).

- **System functions**

SQL Server provides many system functions that you can use to perform various operations. They can't be modified. For more information, see [Built-in Functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/functions?view=sql-server-ver16), [System Stored Functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/system-functions-category-transact-sql?view=sql-server-ver16), and [Dynamic Management Views and Functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views?view=sql-server-ver16).

## Valid statements in a function
- **DECLARE** statements can be used to define data variables and cursors that are local to the function.
- Assignments of values to objects local to the function, such as using **SET** to assign values to scalar and table local variables.
- Cursor operations that reference local cursors that are declared, opened, closed, and deallocated in the function. FETCH statements that return data to the client aren't allowed. Only **FETCH** statements that assign values to **local** variables using the **INTO** clause are allowed.
- **Control-of-flow** statements except TRY...CATCH statements.
- **SELECT** statements containing select lists with expressions that assign values to variables that are local to the function.
- **UPDATE**, **INSERT**, and **DELETE** statements modifying table variables that are **local** to the function.
- **EXECUTE** statements calling an extended stored procedure.

## Difference between Function and Procedure

The **function** is one of the fundamental thoughts in computer programming. It is used to calculate something from a given input. Hence it got its name from Mathematics. The function can be either user-defined or predefined. The function program has a block of code that performs some specific tasks or functions. 

**Syntax:**

```SQL
CREATE [OR REPLACE] FUNCTION function_name 
[(parameter_name  type [, …])]

// this statement  is must for functions 
RETURN return_datatype  
{IS | AS}

BEGIN 
   // program code

[EXCEPTION
  exception_section;

END [function_name];
```

**Example:**
create function MultiplyNumbers(@int1 as int,@int2 as int)
As
BEGIN
Return (@int1 * @int2)
end

Difference between Function and Procedure:
- Functions always return a value after the execution of queries.
- In SQL, those functions having a DML statement can not be called from SQL statements. But autonomous transaction functions can be called from SQL queries.
- Each and every time functions are compiled they provide output according to the given input.
- A Function can not return multiple result sets.
- The function can be called using Stored Procedure.
- A function used only to read data.
- The return statement of a function returns the control and function’s result value to the calling program.
- A function can be operated in the SELECT statement.
- In functions, we can use only a table variable. Temporary tables can not be created in function.