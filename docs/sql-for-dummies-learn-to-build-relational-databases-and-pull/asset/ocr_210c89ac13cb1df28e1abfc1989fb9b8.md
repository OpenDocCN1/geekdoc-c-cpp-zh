Update anomalies arise in several ways between parent and child tables. A client moves away, for example, and you want to delete her information from your database. If she has already made some orders (which you recorded in the ORDERS table), deleting her from the CLIENT table could present a problem. You’d have records in the ORDERS (child) table for which you have no corresponding records in the CLIENT (parent) table. Similar problems can arise if you add a record to a child table without making a corresponding addition to the parent table.

![](bbox=[0.11, 0.27, 0.19, 0.34])

The corresponding foreign keys in all child tables must reflect any changes to the primary key of a row in a parent table; otherwise an update anomaly results.

# Cascading deletions — use with care

You can eliminate most referential integrity problems by carefully controlling the update procedure. In some cases, you have to cascade deletions from a parent table to its children. To cascade a deletion when you delete a row from a parent table, you also delete all the rows in its child tables whose foreign keys match the primary key of the deleted row in the parent table. Take a look at the following example:

```
CREATE TABLE CLIENT (
ClientName    CHAR (30)    PRIMARY KEY,
Address1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25)    NOT NULL,
State         CHAR (2),
PostalCode    CHAR (10),
Phone         CHAR (13),
Fax           CHAR (13),
ContactPerson CHAR (30)
);

CREATE TABLE TESTS (
TestName      CHAR (30)    PRIMARY KEY,
StandardCharge CHAR (30)
);

CREATE TABLE EMPLOYEE (
EmployeeName  CHAR (30)    PRIMARY KEY,
ADDRESS1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25),
State         CHAR (2),
PostalCode    CHAR (10),
HomePhone     CHAR (13),
OfficeExtension CHAR (4),
HireDate      DATE,
JobClassification CHAR (10),
```