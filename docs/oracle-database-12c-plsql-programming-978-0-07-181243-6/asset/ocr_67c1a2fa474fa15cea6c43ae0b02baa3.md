database is dd-mon-rr or dd-mon-yyyy. The rr stands for relative date, and the database server chooses whether the date belongs in the current or last century. The yyyy format mask requires that you explicitly assign the four-digit year to dates.

Here's the syntax to create a DATE column:

```
SQL> CREATE TABLE sample_date
2   ( column_name DATE DEFAULT SYSDATE );
```

A DATE data type can be assigned a date-time value that is equal to midnight by enclosing the date column in a TRUNC function. The TRUNC function shaves off any decimal value from the date-time value. The SYSDATE is a current date-time function available inside an Oracle database. You would define a date-only value as a default value with this syntax:

```
SQL> CREATE TABLE sample_date
2   ( column_name DATE DEFAULT TRUNC(SYSDATE) );
```

A more accurate timestamp and timestamps with local or general time zone are also available starting with the release of Oracle Database 11g. They're more accurate because they measure time beyond hundredths of a second. You would define a TIMESTAMP like this:

```
SQL> CREATE TABLE sample_timestamp
2   ( column_name TIMESTAMP DEFAULT SYSTIMESTAMP );
```

You also have INTERVAL DAY TO SECOND and INTERVAL DAY TO MONTH data types. They measure intervening time (like the number of minutes or seconds between two timestamps), which is similar to measuring the difference between two decimal parts of DATE data types.

# Character Data Type

Character data types have several subgroups in an Oracle database. They can be summarized as fixed-length, long, Unicode, row identifiers, and variable-length strings. In all cases, character data types work very much alike. You specify how many characters you plan to store as the maximum number.

This is the syntax for a fixed-length string:

```
SQL> CREATE TABLE variable_string
2   ( column_name CHAR(20) CONSTRAINT nn_varstr_01 NOT NULL );
```

This variable-length string is the EQUIVALENT:

```
SQL> CREATE TABLE variable_string
2   ( column_name VARCHAR(20) CONSTRAINT nn_varstr_01 NOT NULL );
```

This definition allocates 20 bytes of space. An alternative syntax lets you define space by the number of characters, which supports Unicode strings. That syntax requires including a CHAR flag inside the parentheses. Here's the syntax for a fixed-length string:

Here's the syntax for a fixed-length string:

```
SQL> CREATE TABLE variable_string
2   ( column_name CHAR(20 CHAR) CONSTRAINT nn_varstr_01 NOT NULL );
```

The variable-length equivalent is shown here:

```
SQL> CREATE TABLE variable_string
2   ( column_name VARCHAR(20 CHAR) CONSTRAINT nn_varstr_01 NOT NULL );
```