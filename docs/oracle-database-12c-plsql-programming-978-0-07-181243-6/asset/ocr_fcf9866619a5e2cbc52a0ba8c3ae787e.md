# Reverse Key Indexes

A reverse key index is a type of B-tree index that reverses the physical byte order of each index key while keeping columns in sequence. Reversing the key solves contention problems for leaf blocks in the right side of a B-tree index. Moreover, a reversal of the byte order distributes inserts across all leaf keys in the index.

# Ascending and Descending Indexes

Ascending indexes are the Oracle default, and they store character data from their binary values, store numeric data from smallest to largest number, and store dates from earliest to latest value. A descending index reverses the sort order.

You create a composite nonunique descending index by appending the DESC keyword to the creation statement:

```
CREATE INDEX common_lookup_nuidx
ON common_lookup (common_lookup_table, common_lookup_column) DESC;
```

Descending indexes are most useful when queries sort some columns in ascending order and other columns in descending order. The Oracle database searches key values to find and then use the associated ROWID values.

# B-tree Cluster Indexes

A B-tree cluster index is a table cluster that uses a cluster key to find data. You must create a cluster before you create the tables. The following shows how to create a cluster:

```
CREATE CLUSTER sales_records ( cost_center_id NUMBER(4) ) SIZE 512;
```

The syntax to create the index is

```
CREATE INDEX sales_uidx ON CLUSTER sales_records;
```

Finally, you'd create the tables like this:

```
CREATE TABLE eastern_region ( <column_list> )
CLUSTER sales_records (cost_center_id);
CREATE TABLE western_region (<column_list>)
CLUSTER sales_records (cost_center_id);
```

This type of configuration ensures rows from both tables are written inside the same file block. The database then stores the rows in a heap and locates them with the index.

# Function-based Indexes

Function-based indexes are efficient for evaluating statements that contain functions in their WHERE clauses. The Oracle Database 12c database only uses the function-based index when queries use functions in the WHERE clause.

You create a function-based index with the following syntax:

```
CREATE INDEX employee_uidx
ON employee (salary + commission_percent, salary, commission_percent);
```

The function is triggered when a query includes a like arithmetic expression:

```
SELECT employee_id
, first_name
, last_name
, (salary + commission_percent) AS annual_salary
FROM employee e
```