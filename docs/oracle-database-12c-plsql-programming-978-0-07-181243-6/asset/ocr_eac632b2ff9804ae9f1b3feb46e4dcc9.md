The program now prints the number 4 because there are four unique elements in the set derived from the six-element collection.

# EMPTY Operator

The EMPTY operator is covered in the SET subsection.

# MULTISET Operator

The MULTISET operator lets you gather a set of scalar variables into a collection within a SQL statement. To demonstrate how it works, we need to create a table and object type. For the object type, we'll reuse the street_list ADT (Attribute Data Type) from Appendix B:

```
SQL> CREATE OR REPLACE TYPE street_list IS TABLE OF VARCHAR2(30);
2  TYPE street_list IS TABLE OF VARCHAR2(30);
3  /

Type created.
```

then, we create a table to hold the scalar strings:

```
SQL> CREATE TABLE street_multiset
2   ( street_multiset_id NUMBER
3   , address_id NUMBER
4   , line_id NUMBER
5   , street_element VARCHAR2(30)
6  );

Table created.
```

Finally, we insert a couple of related rows:

```
SQL> INSERT INTO street_multiset VALUES ( 1, 1, 1,'1111 Broadway');
SQL> INSERT INTO street_multiset VALUES ( 2, 1, 2,'Suite 521');

2 rows created.
```

The following MULTISET operator groups the two rows together into a street_list collection structure based on the shared address_id column:

```
SQL> SELECT CAST(
2   MULTISET(
3   SELECT street_element
4   FROM street_multiset
5   WHERE address_id = 1) AS STREET_LIST) AS collection
6  FROM dual;

COLLECTION
-----------------------------------------------
STREET_LIST('1111 Broadway', 'Suite 521')
```

It displays

```
COLLECTION
-----------------------------------------------
STREET_LIST('1111 Broadway', 'Suite 521')
```

The MULTISET operator groups scalar values into collections. The TABLE operator performs the opposite action, exploding object types into standard result sets—made of columns and rows. The MULTISET operator can also work inside an UPDATE statement. For example, let's update the street_address column nested inside a home_address column of our employee table, which you can find in Appendix B. The UPDATE statement assembles the rows of a column value into a street_list ADT and then assigns them to the nested street_address