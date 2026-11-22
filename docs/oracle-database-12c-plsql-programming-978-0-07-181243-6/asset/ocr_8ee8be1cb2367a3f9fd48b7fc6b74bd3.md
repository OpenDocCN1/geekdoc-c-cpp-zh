Here's the CREATE TABLE statement for the knight table:

```
SQL> CREATE TABLE knight
  2   ( knight_id        NUMBER
  3   , knight_name      VARCHAR2(24)
  4   , kingdom_allegiance_id  NUMBER
  5   , allegiance_start_date  DATE
  6   , allegiance_end_date  DATE );
```

Here is its sequence:

```
CREATE SEQUENCE knight_s1;
```

Here is the CREATE TABLE statement for the kingdom_knight_import table:

```
SQL> CREATE TABLE kingdom_knight_import
  2   ( kingdom_name       VARCHAR2(8)
  3   , population         NUMBER
  4   , knight_name        VARCHAR2(24)
  5   , allegiance_start_date  DATE
  6   , allegiance_end_date  DATE)
  7   ORGANIZATION EXTERNAL
  8   ( TYPE oracle_loader
  9     DEFAULT DIRECTORY upload
 10   ACCESS PARAMETERS
 11   ( RECORDS DELIMITED BY NEWLINE CHARACTERSET US7ASCII
 12     BADFILE      'UPLOAD':'kingdom_import.bad'
 13     DISCARDFILE 'UPLOAD':'kingdom_import.dis'
 14     LOGFILE      'UPLOAD':'kingdom_import.log'
 15     FIELDS TERMINATED BY ','
 16     OPTIONALLY ENCLOSED BY '"'
 17     MISSING FIELD VALUES ARE NULL )
 18   LOCATION ('kingdom_import.csv'))
 19 REJECT LIMIT UNLIMITED;
```

There is no sequence for an external table. Recall that there is also no surrogate key in the data set or the definition of this externally managed table. Likewise, you can't assign an identity column to an externally managed table.

# Step 4: Test Configuration

You should be able to query from the externally managed table after the first three steps have completed successfully. This query should return eight rows:

```
SQL> SELECT kingdom_name AS kingdom
  2   , population
  3   , knight_name
  4   , TO_CHAR(allegiance_start_date, 'DD-MON-YYYY') AS start_date
  5   , TO_CHAR(allegiance_end_date, 'DD-MON-YYYY') AS end_date
  6   FROM kingdom_knight_import;
```