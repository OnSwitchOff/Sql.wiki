# Triggers

SQL Server **triggers** are special stored procedures that are executed automatically in response to the database object, database, and server events. SQL Server provides three type of triggers:
- Data manipulation language (DML) triggers which are invoked automatically in response to INSERT, UPDATE, and DELETE events against tables.
- Data definition language (DDL) triggers which fire in response to CREATE, ALTER, and DROP statements. DDL triggers also fire in response to some system stored procedures that perform DDL-like operations.
- Logon triggers which fire in response to LOGON events

## CREATE TRIGGER

The CREATE TRIGGER statement allows you to create a new trigger that is fired automatically whenever an event such as INSERT, DELETE, or UPDATE occurs against a table.

The following illustrates the syntax of the CREATE TRIGGER statement:
```SQL
CREATE TRIGGER [schema_name.]trigger_name
ON table_name
AFTER  {[INSERT],[UPDATE],[DELETE]}
[NOT FOR REPLICATION]
AS
{sql_statements}
```
In this syntax:
- The schema_name is the name of the schema to which the new trigger belongs. The schema name is optional.
- The trigger_name is the user-defined name for the new trigger.
- The table_name is the table to which the trigger applies.
- The event is listed in the AFTER clause. The event could be INSERT, UPDATE, or DELETE. A single trigger can fire in response to one or more actions against the table.
- The NOT FOR REPLICATION option instructs SQL Server not to fire the trigger when data modification is made as part of a replication process.
- The sql_statements is one or more Transact-SQL used to carry out actions once an event occurs.

### “Virtual” tables for triggers: INSERTED and DELETED

SQL Server provides two virtual tables that are available specifically for triggers called INSERTED and DELETED tables. SQL Server uses these tables to capture the data of the modified row before and after the event occurs.

**Examples:**

1.SQL Server CREATE TRIGGER example

- Create a table for logging the changes

The following statement creates a table named production.product_audits to record information when an INSERT or DELETE event occurs against the production.products table:
```SQL
CREATE TABLE production.product_audits(
    change_id INT IDENTITY PRIMARY KEY,
    product_id INT NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    brand_id INT NOT NULL,
    category_id INT NOT NULL,
    model_year SMALLINT NOT NULL,
    list_price DEC(10,2) NOT NULL,
    updated_at DATETIME NOT NULL,
    operation CHAR(3) NOT NULL,
    CHECK(operation = 'INS' or operation='DEL')
);
```
The production.product_audits table has all the columns from the production.products table. In addition, it has a few more columns to record the changes e.g., updated_at, operation, and the change_id.

- Creating an after DML trigger

First, to create a new trigger, you specify the name of the trigger and schema to which the trigger belongs in the CREATE TRIGGER clause:
```SQL
CREATE TRIGGER production.trg_product_audit
```
Next, you specify the name of the table, which the trigger will fire when an event occurs, in the ON clause:
```SQL
ON production.products
```

Then, you list the one or more events which will call the trigger in the AFTER clause:
```SQL
AFTER INSERT, DELETE
```

The body of the trigger begins with the AS keyword:
```SQL
AS
BEGIN
```

After that, inside the body of the trigger, you set the SET NOCOUNT to ON to suppress the number of rows affected messages from being returned whenever the trigger is fired.
```SQL
SET NOCOUNT ON;
```

The trigger will insert a row into the production.product_audits table whenever a row is inserted into or deleted from the production.products table. The data for insert is fed from the INSERTED and DELETED tables via the UNION ALL operator:
```SQL
INSERT INTO
    production.product_audits
        (
            product_id,
            product_name,
            brand_id,
            category_id,
            model_year,
            list_price,
            updated_at,
            operation
        )
SELECT
    i.product_id,
    product_name,
    brand_id,
    category_id,
    model_year,
    i.list_price,
    GETDATE(),
    'INS'
FROM
    inserted AS i
UNION ALL
    SELECT
        d.product_id,
        product_name,
        brand_id,
        category_id,
        model_year,
        d.list_price,
        getdate(),
        'DEL'
    FROM
        deleted AS d;
```

The following put all parts together:
```SQL
CREATE TRIGGER production.trg_product_audit
ON production.products
AFTER INSERT, DELETE
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO production.product_audits(
        product_id, 
        product_name,
        brand_id,
        category_id,
        model_year,
        list_price, 
        updated_at, 
        operation
    )
    SELECT
        i.product_id,
        product_name,
        brand_id,
        category_id,
        model_year,
        i.list_price,
        GETDATE(),
        'INS'
    FROM
        inserted i
    UNION ALL
    SELECT
        d.product_id,
        product_name,
        brand_id,
        category_id,
        model_year,
        d.list_price,
        GETDATE(),
        'DEL'
    FROM
        deleted d;
END
```

## INSTEAD OF trigger

An INSTEAD OF trigger is a trigger that allows you to skip an INSERT, DELETE, or UPDATE statement to a table or a view and execute other statements defined in the trigger instead. The actual insert, delete, or update operation does not occur at all.

In other words, an INSTEAD OF trigger skips a DML statement and execute other statements.

The following illustrates the syntax of how to create an INSTEAD OF trigger:
```SQL
CREATE TRIGGER [schema_name.] trigger_name
ON {table_name | view_name }
INSTEAD OF {[INSERT] [,] [UPDATE] [,] [DELETE] }
AS
{sql_statements}
```
In this syntax:
- First, specify the name of the trigger and optionally the name of the schema to which the trigger belongs in the CREATE TRIGGER clause.
- Second, specify the name of the table or view which the trigger associated with.
- Third, specify an event such as INSERT, DELETE, or UPDATE which the trigger will fire in the INSTEAD OF clause. The trigger may be called to respond to one or multiple events.
- Fourth, place the trigger body after the AS keyword. A trigger’s body may consist of one or more Transact-SQL statements.

**Examples:**

The trigger inserts the new brand name into the production.brand_approvals if the brand name does not exist in the production.brands
```SQL
CREATE TRIGGER production.trg_vw_brands 
ON production.vw_brands
INSTEAD OF INSERT
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO production.brand_approvals ( 
        brand_name
    )
    SELECT
        i.brand_name
    FROM
        inserted i
    WHERE
        i.brand_name NOT IN (
            SELECT 
                brand_name
            FROM
                production.brands
        );
END
```

## DDL Trigger

SQL Server DDL triggers respond to server or database events rather than to table data modifications. These events created by the Transact-SQL statement that normally starts with one of the following keywords CREATE, ALTER, DROP, GRANT, DENY, REVOKE, or UPDATE STATISTICS.

For example, you can write a DDL trigger to log whenever a user issues a CREATE TABLE or ALTER TABLE statement.

The DDL triggers are useful in the following cases:
- Record changes in the database schema.
- Prevent some specific changes to the database schema.
- Respond to a change in the database schema.

The following shows the syntax of creating a DDL trigger:
```SQL
CREATE TRIGGER trigger_name
ON { DATABASE |  ALL SERVER}
[WITH ddl_trigger_option]
FOR {event_type | event_group }
AS {sql_statement}
```

**trigger_name**

Specify the user-defined name of trigger after the CREATE TRIGGER keywords. Note that you don’t have to specify a schema for a DDL trigger because it isn’t related to an actual database table or view.

**DATABASE | ALL SERVER**

Use DATABASE if the trigger respond to database-scoped events or ALL SERVER if the trigger responds to the server-scoped events.

**ddl_trigger_option**

The ddl_trigger_option specifies ENCRYPTION and/or EXECUTE AS clause. ENCRYPTION encrypts the definition of the trigger. EXECUTE AS defines the security context under which the trigger is executed.

**event_type | event_group**

The event_type indicates a DDL event that causes the trigger to fire e.g., CREATE_TABLE, ALTER_TABLE, etc.

The event_group is a group of event_type event such as DDL_TABLE_EVENTS.

A trigger can subscribe to one or more events or groups of events.

### Creating a SQL Server DDL trigger example

Suppose you want to capture all the modifications made to the database index so that you can better monitor the performance of the database server which relates to these index changes.

First, create a new table named index_logs to log the index changes:
```SQL
CREATE TABLE index_logs (
    log_id INT IDENTITY PRIMARY KEY,
    event_data XML NOT NULL,
    changed_by SYSNAME NOT NULL
);
GO
```
Next, create a DDL trigger to track index changes and insert events data into the index_logs table:
```SQL
CREATE TRIGGER trg_index_changes
ON DATABASE
FOR	
    CREATE_INDEX,
    ALTER_INDEX, 
    DROP_INDEX
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO index_logs (
        event_data,
        changed_by
    )
    VALUES (
        EVENTDATA(),
        USER
    );
END;
GO
```
In the body of the trigger, we used the EVENTDATA() function that returns the information about server or database events. The function is only available inside DDL or logon trigger.

## DISABLE TRIGGER

Sometimes, for the troubleshooting or data recovering purpose, you may want to disable a trigger temporarily. To do this, you use the DISABLE TRIGGER statement:
```SQL
DISABLE TRIGGER [schema_name.][trigger_name] 
ON [object_name | DATABASE | ALL SERVER]
```
In this syntax:
- First, specify the name of the schema to which the trigger belongs and the name of the trigger that you want to disable after the DISABLE TRIGGER keywords.
- Second, specify the table name or view that the trigger was bound to if the trigger is a DML trigger. Use DATABASE if the trigger is DDL database-scoped trigger, or SERVER if the trigger is DDL server-scoped trigger.

**Examples:**

To disable the sales.trg_members_insert trigger, you use the following DISABLE TRIGGER statement:
```SQL
DISABLE TRIGGER sales.trg_members_insert 
ON sales.members;
```
Now if you insert a new row into the sales.members table, the trigger will not be fired.

### Disable all trigger on a table

To disable all triggers on a table, you use the following statement:
```SQL
DISABLE TRIGGER ALL ON table_name;
```

### Disable all triggers on a database

To disable all triggers on the current database, you use the following statement:
```SQL
DISABLE TRIGGER ALL ON DATABASE;
```

## ENABLE TRIGGER

The ENABLE TRIGGER statement allows you to enable a trigger so that the trigger can be fired whenever an event occurs.

The following illustrates the syntax of the ENABLE TRIGGER statement:
```SQL
ENABLE TRIGGER [schema_name.][trigger_name] 
ON [object_name | DATABASE | ALL SERVER]
```
In this syntax:
- First, specify the name of the trigger that you want to enable. Optionally, you can specify the name of the schema to which the trigger belongs.
- Second, specify the table to which the trigger belongs if the trigger is a DML trigger. Use DATABASE if the trigger is a DDL database-scoped trigger or ALL SERVER if the trigger is DDL server-scoped trigger.

**Examples:**

To enable the sales.sales.trg_members_insert trigger, you use the following statement:
```SQL
ENABLE TRIGGER sales.trg_members_insert
ON sales.members;
```

### Enable all triggers of a table

To enable all triggers of a table, you use the following statement:
```SQL
ENABLE TRIGGER ALL ON table_name;
```

### Enable all triggers of a database

To enable all triggers on the current database, you use the following statement:
```SQL
ENABLE TRIGGER ALL ON DATABASE; 
```

## DROP TRIGGER

The SQL Server DROP TRIGGER statement drops one or more triggers from the database. The following illustrates the syntax of the DROP TRIGGER statement that removes DML triggers:
```SQL
DROP TRIGGER [ IF EXISTS ] [schema_name.]trigger_name [ ,...n ];
```
In this syntax:
- IF EXISTS conditionally removes the trigger only when it already exists.
- schema_name is the name of the schema to which the DML trigger belongs.
- trigger_name is the name of the trigger that you wish to remove.

If you want to remove multiple triggers at once, you need to separate triggers by commas.

To remove one or more DDL triggers, you use the following form of the DROP TRIGGER statement:
```SQL
DROP TRIGGER [ IF EXISTS ] trigger_name [ ,...n ]   
ON { DATABASE | ALL SERVER };
```
In this syntax:
- DATABASE indicates that the scope of the DDL trigger applies to the current database.
- ALL SERVER indicates the scope of the DDL trigger applies to the current server.

To remove a LOGON event trigger, you use the following syntax:
```SQL
DROP TRIGGER [ IF EXISTS ] trigger_name [ ,...n ]   
ON ALL SERVER;
```

Notice that when you drop a table, all triggers associated with the table are also removed automatically.

**Examples:**

1. SQL Server DROP TRIGGER – drop a DML trigger example

The following statement drops a DML trigger named sales.trg_member_insert:
```SQL
DROP TRIGGER IF EXISTS sales.trg_member_insert;
```

2. SQL Server DROP TRIGGER – drop a DDL trigger example

The following statement removes the trg_index_changes trigger:
```SQL
DROP TRIGGER IF EXISTS trg_index_changes;
```