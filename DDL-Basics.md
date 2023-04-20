# DDL Basics (Create, Modify and Remove tables and columns)

### Create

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
### Remove
```SQL
DROP TABLE Customers
```
### Rename(sp_rename)
```SQL
EXEC sp_rename 'Users', 'UserAccounts';
```
### Modify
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
	