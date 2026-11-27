You see from this that a UDT in SQL behaves much like a class in an object-oriented programming language. Two forms of user-defined types exist: distinct types and structured types.

# Distinct types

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