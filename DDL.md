# DDL Basics (Create, Modify and Remove tables and columns)

**Data Definition Language (DDL):**
- Data Definition Language (DDL) is used to define database objects such as tables, synonyms, views, procedures, functions, triggers, etc. that means DDL statements are used to alter/modify a database or table structure and schema
- DDL commands are working on the structure of a table, not on the data of a table.
- This language contains five commands. Those are (CREATE, ALTER, SP_RENAME, TRUNCATE, DROP)

### Create
The **CREATE** command is used to create a new database object in a database such as tables, views, functions, etc.

While creating a database in SQL Server, you need to follow the below rules.
- The table name should be unique under a database.
- The column name should be unique within the table definition.
- A Table name should not start with numeric and special characters except the underscore symbol.
- Don’t provide space in the table name. If you want to provide space in a table name then you can use the underscore symbol.
- A table name should contain a minimum of 1 character and a maximum of 128 characters.
- A table should contain a minimum of 1 column and a maximum of 1024 columns.

**Examples:**
```SQL
CREATE TABLE Customers
(
    Id INT,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30),
    Phone VARCHAR(20)
)
```
### Alter
This command is used to change or modify the structure of a table. 
In SQL Server, using the **ALTER** command we can perform the following operations on an existing table.
- Increase/decrease the width of a column.
- Change the data type of a column.
- Change the NOT NULL to NULL or NULL to NOT NULL.
- Used to add a new column to an existing table.
- Used to drop an existing column.
- We can add a new constraint.
- It can drop an existing constraint on a table.
- Disable or re-enable check constraint of a table.
- Changing a column name in the table.

**Examples:**
```SQL
ALTER TABLE Customers
ADD Address NVARCHAR(50) NULL;

ALTER TABLE Customers
DROP COLUMN Address;

ALTER TABLE Customers
ALTER COLUMN FirstName NVARCHAR(200);

ALTER TABLE Customers WITH NOCHECK
ADD CHECK (Age > 21);

ALTER TABLE Orders
ADD FOREIGN KEY(CustomerId) REFERENCES Customers(Id);

ALTER TABLE Orders
DROP FK_Orders_To_Customers;
```
### Rename(sp_rename)
SP stands for the stored procedure and here **SP_RENAME** is a system-defined stored procedure. This stored procedure is used to change the column name.

**Examples:**
```SQL
EXEC sp_rename 'Users', 'UserAccounts';
```
### Truncate
Whenever you want to delete all the records or rows from a table without any condition, then you need to use the **Truncate** command in SQL Server. So, using this command you cannot delete specific records from the table because the truncate command does not support the “where” clause.

**Examples:**
```SQL
TRUNCATE TABLE Student
```
### Drop
If you want to delete the table from the database, then you need to use the **DROP** command in SQL Server. 

**Examples:**
```SQL
DROP TABLE Customers
```	