
## Data Catalog DIRECTORY Qualifies a LIBRARY Object

LIBRARY objects are repositories for external libraries. External libraries are written in C or a C-callable programming language. They require you to put the physical files in a directory and then specify the name of that directory in the listener.ora file and the CREATE LIBRARY statement.

Oracle Database 12c adds the capability to replace a physical directory with a virtual directory. The following syntax shows you how to create a library with a physical directory:

```
SQL> CREATE OR REPLACE LIBRARY demo IS
 2  '/oracle_home_directory/<custom_library>/<file_name>.<file_ext>'; 
 3 /
```

You can create a LIBRARY object by using this new syntax against a virtual directory:

```
SQL> CREATE OR REPLACE LIBRARY demo IS '<library_name.so>' IN
 2 virtual_directory_name;
```

The second argument is a virtual directory. You can learn how to create virtual directories in the “Virtual Directories” section of Appendix B. That process remains unchanged with the Oracle Database 12c release.

## Define Tables with Valid-Time (VT) Support

A valid-time (VT) support dimension is now available in Oracle Database 12c. Valid time differs from transaction time (TT). VT maps the effective date of a business event, such as a hiring, promotion, or termination. TT maps to the physical point at which a row is inserted or updated.

Oracle Database 11g introduced Flashback Data Archive, which uses TT. Flashback lets you look back in time to see query trends, report differences, and audit trails. These are flashback dimensions because they segment data by time intervals.

Oracle Database 12c introduces a VT support dimension by formalizing two approaches in table definitions. One defines periods with explicit column assignments. The other defines periods with implicit columns. The new SQL phrase for VT is PERIOD FOR, as qualified in the CREATE TABLE examples presented in the following subsections.

It's important to note that VT rather than TT drives flashback operations. You use VT to manage your Information Lifecycle Management (ILM) process.

## Table with Explicit VT Columns

Let's examine an example rental table. It has both check_out_date and return_date columns. Prior to Oracle Database 12c, these columns were managed by your application programming interface (API). They contain important business logic for how a video store, like Redbox, bills customers. The VT feature can now identify these critical columns explicitly, like this:

```
SQL> CREATE TABLE rental
 2  ( rental_id NUMBER GENERATED ALWAYS AS IDENTITY
 3  , customer_id NUMBER CONSTRAINT nn_rental_01 NOT NULL
 4  , check_out_date DATE CONSTRAINT nn_rental_02 NOT NULL
 5  , return_date DATE
 6  , creation_by NUMBER CONSTRAINT nn_rental_03 NOT NULL
 7  , creation_date DATE CONSTRAINT nn_rental_04 NOT NULL
 8  , last_updated_by NUMBER CONSTRAINT nn_rental_05 NOT NULL
 9 , last_update_date DATE CONSTRAINT nn_rental_06 NOT NULL
10 , PERIOD FOR rental_event (check_out_date, return_date)
11 , CONSTRAINT pk_rental PRIMARY KEY(rental_id)
12 , CONSTRAINT fk_rental_01 FOREIGN KEY(customer_id)
13 REFERENCES contact(contact_id)
14 , CONSTRAINT fk_rental_02 FOREIGN KEY(created_by)
15 REFERENCES system_user(system_user_id)
16 , CONSTRAINT fk_rental_03 FOREIGN KEY(last_updated_by)
17 REFERENCES system_user(system_user_id);
```

Lines 4 and 5 hold the business logic VT columns. Line 10 explicitly assigns an identifier to the period matching the business rule. This enables flashback queries against the period.

An example query with VT logic is

```
SQL> SELECT *
 2  FROM rental AS OF PERIOD FOR rental_event
 3  TO_TIMESTAMP('04-AUG-2013 12:00:00 AM');
```

You also have options to use the AS OF field against VT intervals when you're using the dbms_flashback_archive package. I recommend the explicit VT column approach.

## Table with Implicit VT Columns

Options are always available when Oracle introduces features, VT columns aren't an exception. You can define a table with implicit columns by removing any reference to columns in the table. In our preceding rental table example, that would mean changing line 10, like this:

```
10 , PERIOD FOR rental_event
```

Line 10 omits the columns from the CREATE TABLE statement.

## Enhanced Oracle Native LEFT OUTER JOIN Syntax

The Oracle Database 12c database now supports LEFT OUTER JOIN syntax, which enables you to have two or more tables on the left side of the join. Prior to the new release, you were limited to a single table on the left side of a join. Any attempt to use two tables in Oracle Database 11g release raised an ORA-01417 error.

The benefits of this new feature include the following:

- Merging joins on the left side of the join allows more reordering, which also improves possible execution plans.
- Supporting multiple views simplifies the effort of developers writing outer join operations.

The downside of the enhanced Oracle native LEFT OUTER JOIN statement is that it's not portable. The upside is that you get more effective outer join operations.

## Default Values for Columns Based on Sequences

Oracle Database 12c provides the capability to associate sequences directly with tables. There are two alternatives. One lets you create a sequence and directly map it to a column of a table. The other lets you leverage identity columns (another new feature). While the latter approach doesn't benefit well from default independent sequence values, the former does.

Let's examine an example customer table, which, to keep it simple, has only two columns. The first column is a surrogate key column, and it holds a sequence value. Sequence values are unrelated to the data of any table, and should have a one-to-one mapping to the table's natural key. Natural keys are one or more (generally more) not-null columns that uniquely identify each row in that table. The customer_name column is our natural key in the example. While it's clearly unlikely that a single customer_name column could ever be a legitimate natural key, it simplifies our example and lets us focus on the default column values.

Before we create the table, we need to create the sequence for this example. That's a departure from what we've done historically in the Oracle database, but this is our brave new world of Oracle Database 12c. We create a generic sequence that starts with the number 1 like

```
SQL> CREATE SEQUENCE customer_s;
```

The sequence needs to be created first because we reference it when we create the table with a default column value:

```
SQL> CREATE TABLE customer
   2  ( customer_id   NUMBER DEFAULT customer_s.nextval
   3  , customer_name VARCHAR2(20) );
```

Since we want to demonstrate how to manage primary and foreign key values in the scope of a transaction, we need to create another sequence and table. The example creates the preference_s sequence and preference table.
Rather than separate it, like we did before, the code is combined:

```
SQL> CREATE SEQUENCE preference_s;
SQL> CREATE TABLE preference
   2  ( preference_id   NUMBER DEFAULT preference_s.nextval
   3  , customer_id     NUMBER DEFAULT customer_s.curval
   4  , preference_name VARCHAR2(20) );
```

The DEFAULT sequence values eliminate the need to write ON INSERT triggers. They also avoid requiring us to explicitly reference the .nextval and .curval pseudocolumns in sequenced INSERT statements. However, it's critical to understand that the dependency between .nextval and .curval hasn't changed. You must call .nextval for a sequence before you call .curval for the same sequence in a session.

> **NOTE**
> I recommend caution when deciding whether to adopt this technique, because of the dependency between the two sequence pseudocolumns.

We can now insert rows into both tables by using override signatures. Override signatures are lists of all mandatory and desired optional columns that we want to insert into a table. The inserts into these two tables should ensure that the customer_id columns hold values that match. That way, they support equijoins between the customer and preference tables.

```
SQL> INSERT INTO customer (customer_name) VALUES ('Mr. Scott');
SQL> INSERT INTO preference (preference_name) VALUES ('Romulan Ale');
```
