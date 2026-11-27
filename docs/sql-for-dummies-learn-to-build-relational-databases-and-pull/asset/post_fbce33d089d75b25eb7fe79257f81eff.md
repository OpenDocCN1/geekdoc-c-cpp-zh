
You see from this that a UDT in SQL behaves much like a class in an object-oriented programming language. Two forms of user-defined types exist: distinct types and structured types.

## Distinct types

Distinct types are the simpler of the two forms of user-defined types. A distinct type's defining feature is that it's expressed as a single data type. It is constructed from one of the predefined data types, called the source type. Multiple distinct types that are all based on a single source type are distinct from each other; thus, they are not directly comparable. For example, you can use distinct types to distinguish between different currencies. Consider the following type definition:

```
CREATE DISTINCT TYPE USdollar AS DECIMAL (9,2) ;
```

This definition creates a new data type for U.S. dollars (USdollar), based on the predefined DECIMAL data type. You can create another distinct type in a similar manner:

```
CREATE DISTINCT TYPE Euro AS DECIMAL (9,2) ;
```

You can now create tables that use these new types:

```
CREATE TABLE USInvoice (
InvID INTEGER PRIMARY KEY,
CustID INTEGER,
EmpID INTEGER,
TotalSale USdollar,
Tax USdollar,
Shipping USdollar,
GrandTotal USdollar
);
```

```
CREATE TABLE EuroInvoice (
InvID INTEGER PRIMARY KEY,
CustID INTEGER,
EmpID INTEGER,
TotalSale Euro,
Tax Euro,
Shipping Euro,
GrandTotal Euro
);
```

The USdollar type and the Euro type are both based on the DECIMAL type, but instances of one cannot be directly compared with instances of the other or with instances of the DECIMAL type. In SQL, as in the real world, it is possible to convert U.S. dollars into euros, but doing so requires a special operation (CAST). After conversion is complete, comparisons are possible.

## Structured types

The second form of user-defined type — the structured type — is expressed as a list of attribute definitions and methods instead of being based on a single predefined source type.

### Constructors

When you create a structured UDT, the DBMS automatically creates a constructor function for it, giving it the same name as the UDT. The constructor's job is to initialize the attributes of the UDT to their default values.

### Mutators and observers

When you create a structured UDT, the DBMS automatically creates a mutator function and an observer function. A mutator, when invoked, changes the value of an attribute of a structured type. An observer function is the opposite of a mutator function; its job is to retrieve the value of an attribute of a structured type. You can include observer functions in SELECT statements to retrieve values from a database.

### Subtypes and supertypes

A hierarchical relationship can exist between two structured types. For example, a type named MusicCDudt has a subtype named RockCDudt and another subtype named ClassicalCDudt. MusicCDudt is the supertype of those two subtypes. RockCDudt is a proper subtype of MusicCDudt if there is no subtype of MusicCDudt that is a supertype of RockCDudt. If RockCDudt has a subtype named HeavyMetalCDudt, HeavyMetalCDudt is also a subtype of MusicCDudt, but it is not a proper subtype of MusicCDudt.

A structured type that has no supertype is called a maximal supertype, and a structured type that has no subtypes is called a leaf subtype.

### Example of a structured type

You can create structured UDTs in the following way:

```
/* Create a UDT named MusicCDudt */
CREATE TYPE MusicCDudt AS
/* Specify attributes */
Title        CHAR(40),
Cost         DECIMAL(9,2),
SuggestedPrice DECIMAL(9,2)
/* Allow for subtypes */
NOT FINAL ;

CREATE TYPE RockCDudt UNDER MusicCDudt NOT FINAL ;
```

The subtype RockCDudt inherits the attributes of its supertype MusicCDudt.

```
CREATE TYPE HeavyMetalCDudt UNDER RockCDudt FINAL ;
```

Now that you have the types, you can create tables that use them. Here's an example:

```
CREATE TABLE METALSKU (
 Album HeavyMetalCDudt,
 SKU INTEGER );
```

Now you can add rows to the new table:

```
BEGIN /* Declare a temporary variable a */
DECLARE a = HeavyMetalCDudt ;
/* Execute the constructor function */
SET a = HeavyMetalCDudt ( );
/* Execute first mutator function */
SET a = a.title('Edward the Great') ;
/* Execute second mutator function */
SET a = a.cost(7.50) ;
/* Execute third mutator function */
SET a = a.suggestedprice(15.99) ;
INSERT INTO METALSKU VALUES (a, 31415926) ;
END
```

## User-defined types sourced from collection types

In the earlier section “Distinct types,” I illustrate how you can create a user-defined type from a predefined type, using the example of creating a USDollar type from the DECIMAL type. This capability was introduced in SQL:1999. SQL:2011 expands on this capability by enabling you to create a new user-defined type from a collection type. This enables the developer to define methods on the array as a whole, not just on the individual elements of the array, as allowed by SQL:1999.

## Data type summary

Table 2-2 lists various data types and displays literals that conform to each type.

## Table 2-2 Data Types

| Data Type | Example Value |
|---|---|
| CHARACTER (20) | 'Amateur Radio ' |
| VARCHAR (20) | 'Amateur Radio' |
| CLOB (1000000) | 'This character string is a million characters long ... .' |
| SMALLINT, BIGINT, or INTEGER | 7500 |
| NUMERIC or DECIMAL | 3425.432 |
| REAL, FLOAT, or DOUBLE PRECISION | 6.626E-34 |
| BINARY (1) | '01100011' |
| VARBINARY (4) | '01000011100011011100110' |
| BLOB (1000000) | '10010011101010101010101010101...' |
| BOOLEAN | 'TRUE' |
| DATE | DATE '1957-08-14' |
| TIME (2) WITHOUT TIME ZONE | TIME '12:46:02.43' WITHOUT TIME ZONE |
| TIME (3) WITH TIME ZONE | TIME '12:46:02.432-08:00' WITH TIME ZONE |
| TIMESTAMP WITHOUT TIME ZONE (0) | TIMESTAMP '1957-08-14 12:46:02' WITHOUT TIME ZONE |
| TIMESTAMP WITH TIME ZONE (0) | TIMESTAMP '1957-08-14 12:46:02-08:00' WITH TIME ZONE |
| INTERVAL DAY | INTERVAL '4' DAY |
| XML (SEQUENCE) | <client>Vince Tenetria</client> |
| ROW | ROW (Street VARCHAR (25), City VARCHAR (20), State CHAR (2), PostalCode VARCHAR (9)) |
| ARRAY | INTEGER ARRAY [15] |
| MULTISET | No literals applies to the MULTISET type. |
| REF | Not a type, but a pointer |
| USER DEFINED TYPE | Currency type based on DECIMAL |

1 Argument specifies number of fractional digits.

Your SQL implementation may not support all the data types that I describe in this section. Furthermore, your implementation may support nonstandard data types that I don't describe here. (Your mileage may vary, and so on. You know the drill.)

## Null Values

If a database field contains a data item, that field has a specific value. A field that does not contain a data item is said to have a null value. Keep in mind that

- In a numeric field, a null value is not the same as a value of zero.
- In a character field, a null value is not the same as a blank.

Both a numeric zero and a blank character are definite values. A null value indicates that a field's value is undefined — its value is not known.

A number of situations exist in which a field may have a null value. The following list describes a few of these situations and gives an example of each:

- The value exists, but you don't know what the value is yet. You set NUMBER to null in the Lifeforms row of the Exoplanets table before astronomers have discovered unequivocal evidence of life beyond our solar system in the Milky Way galaxy.
- The value doesn't exist yet. You set TOTAL_SOLD to null in the SQL For Dummies, 8th Edition row of the BOOKS table because the first set of quarterly sales figures is not yet reported.
- The field isn't applicable for this particular row. You set SEX to null in the C3PO row of the EMPLOYEE table because C3PO is a droid that has no gender. (You knew that.)
- The value is out of range. You set SALARY to null in the Oprah Winfrey row of the EMPLOYEE table because you designed the SALARY column as type NUMERIC (8,2) and Oprah's contract calls for pay in excess of $999,999.99. (You knew that too.)

A field can have a null value for many different reasons. Don't jump to any hasty conclusions about what any particular null value means.

## Constraints

Constraints are restrictions that you apply to the data that someone can enter into a database table. You may know, for example, that entries in a particular numeric column must fall within a certain range. If anyone makes an entry
