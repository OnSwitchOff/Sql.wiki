# Data types (Transact-SQL)

**Data types in SQL Server are organized into the following categories:**
- Exact numerics
- Approximate numerics
- Date and time
- Character strings
- Unicode character strings
- Binary strings
- Other data types

## Exact numerics:
 - bigint
 - int
 - smallint
 - tinyint
 - bit
 - decimal
 - numeric
 - money
 - smallmoney

### Bigint
Range: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807

Range expression: -2^63 to 2^63-1

Storage: 8 Bytes

### Int
Range: -2,147,483,648 to 2,147,483,647

Range expression: -2^31 to 2^31-1

Storage: 4 Bytes

### Smallint
Range: -32,768 to 32,767

Range expression: -2^15 to 2^15-1

Storage: 2 Bytes

### Tinyint
Range: 0 to 255

Range expression: 2^0-1 to 2^8-1

Storage: 1 Byte

### Examples
```SQL
CREATE TABLE dbo.MyTable
(  
  MyBigIntColumn BIGINT,
  MyIntColumn  INT,
  MySmallIntColumn SMALLINT,
  MyTinyIntColumn TINYINT`
);
GO 
INSERT INTO dbo.MyTable 
VALUES (9223372036854775807, 2147483647, 32767, 255);
```
### Bit
An integer data type that can take a value of 1, 0, or NULL.

### Decimal and Numeric
Numeric data types that have fixed precision and scale. Decimal and numeric are synonyms and can be used interchangeably.

**decimal[ (p[ ,s] )] and numeric[ (p[ ,s] )]**
Fixed precision and scale numbers. When maximum precision is used, valid values are from - 10^38 +1 through 10^38 - 1. The ISO synonyms for decimal are dec and dec(p, s). numeric is functionally identical to decimal.

**p (precision)**
The maximum total number of decimal digits to be stored. This number includes both the left and the right sides of the decimal point. The precision must be a value from 1 through the maximum precision of 38. The default precision is 18.

**s (scale)**
The number of decimal digits that are stored to the right of the decimal point. This number is subtracted from p to determine the maximum number of digits to the left of the decimal point. Scale must be a value from 0 through p, and can only be specified if precision is specified. The default scale is 0 and so 0 <= s <= p. Maximum storage sizes vary, based on the precision.

### Examples
```SQL
CREATE TABLE dbo.MyTable  
(  
  MyDecimalColumn DECIMAL(5,2),
  MyNumericColumn NUMERIC(10,5) 
);
GO  
INSERT INTO dbo.MyTable
VALUES (123, 12345.12);  
```

### Money and Smallmoney
Data types that represent monetary or currency values.
**Money**
Range: -922,337,203,685,477.5808 to 922,337,203,685,477.5807(-922,337,203,685,477.58 to 922,337,203,685,477.58 for Informatica. Informatica only supports two decimals, not four.)

Storage:8 bytes

**Smallmoney**
Range:  -214,748.3648 to 214,748.3647

Storage:4 bytes

### Examples
```SQL
DECLARE @mymoney_sm SMALLMONEY = 3148.29,  
        @mymoney    MONEY = 3148.29;   
```

## Approximate numerics:
 - float
 - real

Approximate-number data types for use with floating point numeric data. Floating point data is approximate; therefore, not all values in the data type range can be represented exactly. The ISO synonym for real is float(24).

**float [ (n) ]** Where n is the number of bits that are used to store the mantissa of the float number in scientific notation and, therefore, dictates the precision and storage size. If n is specified, it must be a value between 1 and 53. The default value of n is 53.

### Float
Range: - 1.79E+308 to -2.23E-308, 0 and 2.23E-308 to 1.79E+308

Storage: Depends on the value of n (4 or 8 Bytes)

### Real
Range: - 3.40E + 38 to -1.18E - 38, 0 and 1.18E - 38 to 3.40E + 38

Storage: 4 Bytes

## Date and time:
 - date YYYY-MM-DD 0001-01-01 through 9999-12-31 (1582-10-15 through 9999-12-31 for Informatica)  2007-05-08
 - datetime2 YYYY-MM-DD hh:mm:ss[.nnnnnnn] 2007-05-08 12:35:29.1234567
 - datetime 2007-05-08 12:35:29.123
 - datetimeoffset YYYY-MM-DD hh:mm:ss[.nnnnnnn] [+|-]hh:mm 2007-05-08 12:35:29.1234567 +12:15
 - time hh:mm:ss[.nnnnnnn] 12:35:29. 1234567
 - smalldatetime 2007-05-08 12:35:00

## Character strings
 - char
 - varchar
 - text

## Unicode character strings
 - nchar
 - ntext
 - nvarchar

## Binary strings:
 - binary
 - image
 - varbinary

## Other data types:
 - cursor
 - hierarchyid
 - sql_variant
 - Spatial Geometry Types
 - table
 - rowversion
 - uniqueidentifier
 - xml
 - Spatial Geografy Types
