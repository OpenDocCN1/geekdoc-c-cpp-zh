
## Maintaining Data Integrity

A database is valuable only if you're reasonably sure that the data it contains is correct. In medical, aircraft, and spacecraft databases, for example, incorrect data can lead to loss of life. Incorrect data in other applications may have less severe consequences but can still prove damaging. Database designers must do their best to make sure that incorrect data never enters the databases they produce. This isn't always possible, but it's possible to at least make sure that the data that isn't valid is maintained. A database system satisfies the constraints that have been established for it. For example, if a database field is of the Date type, the DBMS should reject any entry into that field that is not a valid date.

Some problems can't be stopped at the database level. The application programmer must intercept these problems before they can damage the database. Everyone responsible for dealing with the database in any way must remain conscious of the threats to data integrity and take appropriate action to nullify those threats.

Databases can experience several distinctly different kinds of integrity — and a number of problems that can affect integrity. In the following sections, I discuss three types of integrity: entity, domain, and referential. I also look at some of the problems that can threaten database integrity.

### Entity integrity

Every table in a database corresponds to an entity in the real world. That entity may be physical or conceptual, but in some sense, the entity's existence is independent of the database. A table has entity integrity if the table is entirely consistent with the entity that it models. To have entity integrity, a table must have a primary key that uniquely identifies each row in the table. Without a primary key, you can't be sure that the row retrieved is the one you want.

To maintain entity integrity, be sure to specify that the column (or group of columns) making up the primary key is NOT NULL. In addition, you must constrain the primary key to be UNIQUE. Some SQL implementations enable you to add such constraints to the table definition. With other implementations, however, you must apply the constraint later, after you specify how to add, change, or delete data from the table.

The best way to ensure that your primary key is both NOT NULL and UNIQUE is to give the key the PRIMARY KEY constraint when you create the table, as shown in the following example:

```
CREATE TABLE CLIENT (
    ClientName   CHAR (30)   PRIMARY KEY,
    Address1     CHAR (30),
    Address2     CHAR (30),
    City         CHAR (25),
    State        CHAR (2),
    PostalCode   CHAR (10),
    Phone        CHAR (13),
    Fax          CHAR (13),
    ContactPerson CHAR (30)
);
```

An alternative is to use NOT NULL in combination with UNIQUE, as shown in the following example:

```
CREATE TABLE CLIENT (
    ClientName   CHAR (30)   NOT NULL,
    Address1     CHAR (30),
    Address2     CHAR (30),
    City         CHAR (25),
    State        CHAR (2),
    PostalCode   CHAR (10),
    Phone        CHAR (13),
    Fax          CHAR (13),
    ContactPerson CHAR (30),
    UNIQUE (ClientName) );
```

### Domain integrity

You usually can't guarantee that a particular data item in a database is correct, but you can determine whether a data item is valid. Many data items have a limited number of possible values. If you make an entry that is not one of the possible values, that entry must be an error. The United States, for example, has 50 states plus the District of Columbia, Puerto Rico, and a few possessions. Each of these areas has a two-character code that the U.S. Postal Service recognizes. If your database has a State column, you can enforce domain integrity by requiring that any entry into that column be one of the recognized two-character codes. If an operator enters a code that's not on the list of valid codes, that entry breaches domain integrity. If you test for domain integrity, you can refuse to accept any operation that causes such a breach.

Domain integrity concerns arise if you add new data to a table by using either the INSERT statement or the UPDATE statement. You can specify a domain for a column by using a CREATE DOMAIN statement before you use that column in a CREATE TABLE statement, as shown in the following example, which creates a table for major league baseball teams:

```
CREATE DOMAIN LeagueDom CHAR (8)
    CHECK (VALUE IN ('American', 'National'));
CREATE TABLE TEAM (
    TeamName    CHAR (20)    NOT NULL,
    League      LeagueDom    NOT NULL
);
```

The domain of the League column includes only two valid values: American and National. Your DBMS doesn't enable you to commit an entry or update to the TEAM table unless the League column of the row you're adding has a value of either 'American' or 'National'.

### Referential integrity

Even if every table in your system has entity integrity and domain integrity, you may still have a problem because of inconsistencies in the way one table relates to another. In most well-designed multitable databases, every table contains at least one column that refers to a column in another table in the database. These references are important for maintaining the overall integrity of the database. The same references, however, make update anomalies possible. Update anomalies are problems that can occur after you update the data in a row of a database table. The next several sections look at a typical example and suggest how to deal with it.

### Trouble between parent and child tables

The relationships among tables are generally not bidirectional. One table is usually dependent on the other. Say, for example, that you have a database with a CLIENT table and an ORDERS table. You may conceivably enter a client into the CLIENT table before she makes any orders. You can't, however, enter an order into the ORDERS table unless you already have an entry in the CLIENT table for the client who's making that order. The ORDERS table is dependent on the CLIENT table. This kind of arrangement is often called a parent-child relationship, where CLIENT is the parent table and ORDERS is the child table. The child is dependent on the parent.

![](img/53aa434bb0522d8a751315156b105fa3_135_0.png)

Generally, the primary key of the parent table is a column (or group of columns) that appears in the child table. Within the child table, that same column (or group) is a foreign key. Keep in mind, however, that a foreign key need not be unique.

Update anomalies arise in several ways between parent and child tables. A client moves away, for example, and you want to delete her information from your database. If she has already made some orders (which you recorded in the ORDERS table), deleting her from the CLIENT table could present a problem. You’d have records in the ORDERS (child) table for which you have no corresponding records in the CLIENT (parent) table. Similar problems can arise if you add a record to a child table without making a corresponding addition to the parent table.

![](img/53aa434bb0522d8a751315156b105fa3_136_0.png)

The corresponding foreign keys in all child tables must reflect any changes to the primary key of a row in a parent table; otherwise an update anomaly results.

### Cascading deletions — use with care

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
Address1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25),
State         CHAR (2),
PostalCode    CHAR (10),
HomePhone     CHAR (13),
OfficeExtension CHAR (4),
HireDate      DATE,
JobClassification CHAR (10),
```
