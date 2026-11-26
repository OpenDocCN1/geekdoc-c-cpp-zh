
proc sql;
   insert into work.discount3
      values ('CDG','03MAR2000'd,'10MAR2000'd,.15)
      values ('LHR','10MAR2000'd,'12MAR2000'd,.55);

When this PROC SQL step is submitted, the following messages are displayed in the SAS log.

### Table 5.14 SAS Log

```
ERROR: Add/Update failed for data set WORK.DISCOUNT3
       because data value(s) do not comply with integrity constraint
       OK_Discount.
NOTE: This insert failed while attempting to add data from
      VALUES clause 2 to the data set.
NOTE: Deleting the successful inserts before error noted above
      to restore table to a consistent state.
```

The three parts of this message explain what the problem is:

- The error message indicates that this attempt to add rows failed. One or more of the data values for Discount does not comply with the integrity constraint OK_Discount, which specifies that values in the column Discount must be less than or equal to .5.

- The first note indicates that there is a problem with the second VALUES clause. This clause specifies a value of .55 for the column Discount, which does not comply.

CAUTION:
Even if multiple VALUES clauses specify non-compliant data values, the SAS log lists only the first VALUES clause that violates the constraint.

- The second note indicates that SAS is "deleting the successful inserts" before the error. Even though all the other specified data is valid, none of the data has been added to the table.

We need to consider why SAS prevented any of the data from being added to the table.

## Using the UNDO_POLICY= Option to Control UNDO Processing

When you use the INSERT or UPDATE statement to add or modify data in a table, you can control how PROC SQL handles updated data if any errors occur during the insertion or update process. You can use the UNDO_POLICY= option in the PROC SQL statement to specify whether PROC SQL will make or undo the changes you submitted up to the point of the error.

You can specify one of the following values for the UNDO_POLICY= option.

| UNDO_POLICY=Setting | Description |
|---|---|
| REQUIRED | PROC SQL performs UNDO processing for INSERT and UPDATE statements. If the UNDO operation cannot be done reliably, PROC SQL does not execute the statement and issues an ERROR message. This is the PROC SQL default. |
| NONE | PROC SQL skips records that cannot be inserted or updated, and writes a warning message to the SAS log similar to that written by PROC APPEND. Any data that meets the integrity constraints is added or updated. |
| OPTIONAL | PROC SQL performs UNDO processing if it can be done reliably. If the UNDO cannot be done reliably, then no UNDO processing is attempted. |

This action is a combination of REQUIRED and NONE. If UNDO can be done reliably, then it is done, and PROC SQL proceeds as if UNDO_POLICY=REQUIRED is in effect. Otherwise, it proceeds as if UNDO_POLICY=NONE was specified.

**CAUTION:**
In the following two situations, you cannot reliably attempt the UNDO operation:

A SAS data set that is accessed through a SAS/SHARE server and opened with CNTLLEV=RECORD can allow other users to update newly inserted records. An error during the insert deletes the record that the other user updated.

Changes made through a SAS/ACCESS view might not be able to reverse changes made by the INSERT or UPDATE statement without reversing other changes at the same time.

**Note:** The ANSI standard for SQL includes a ROLLBACK statement that is used for UNDO processing. The ROLLBACK statement is not currently supported in PROC SQL.

**Note:** When you use the UNDO_POLICY= option, the value that you set remains in effect for the entire PROC SQL statement or until a RESET statement is used to change the option. To learn more about the RESET statement, see “Managing Processing Using PROC SQL” on page 278.

## Example

In the last example, the INSERT step was used to insert two rows of data into the table Work.Discount3, which has two integrity constraints. Because the UNDO_POLICY= option was not specified in the code, PROC SQL used the default policy, which is UNDO_POLICY=REQUIRED. When PROC SQL encountered a value in the INSERT statement that violated an integrity constraint, none of the new values specified in the INSERT statement were added to the table.

Consider what happens when we submit the same INSERT statement and specify the option UNDO_POLICY=NONE.

The following PROC SQL step creates the table Work.Discount4, which has four columns and two integrity constraints, and inserts the same two rows of data that were inserted in the earlier example. In this case, however, the option UNDO_POLICY=NONE is specified.

```
proc sql undo_policy=none;
create table work.discount4
   (Destination char(3),
    BeginDate num Format=date9.,
    EndDate num format=date9.,
    Discount num,
    constraint ok_discount check (discount le .5),
    constraint notnull_dest not null (destination));
insert into work.discount4
   values ('CDG','03MAR2000'd,'10MAR2000'd,.15)
   values ('LHR','10MAR2000'd,'12MAR2000'd,.55);
```

As you know, one of the data values for the column Discount violates the specified constraint. When this step is submitted, the SAS log displays the following messages.

### Table 5.15 SAS Log

```
WARNING: The SQL option UNDO_POLICY=REQUIRED is not in effect.
if an error is detected when processing this INSERT statement,
that error will not cause the entire statement to fail.
ERROR: Add/Update failed for data set WORK.DISCOUNT4 because
data value(s) do not comply with integrity constraint ok_discount.
NOTE: This insert failed while attempting to add data from VALUES
clause 2 to the data set.

NOTE: 2 rows were inserted into WORK.DISCOUNT4 -- of these 1 row
was rejected as an ERROR, leaving 1 row that was inserted
successfully.
```

The four parts of this message explain what the problem is and how PROC SQL will handle UNDO processing:

- The warning tells you that you have specified a setting for the UNDO_POLICY= option that is different from the default (REQUIRED). The warning also explains that, as a result, if an error is detected, the error will not cause the entire INSERT statement to fail.
- The error message was also displayed in the earlier example, when the default setting of UNDO_POLICY= was in effect. This message states that the INSERT statement failed and explains why.
- The first note was also displayed in the earlier example, when the default setting of UNDO_POLICY= was in effect. This note identifies the first VALUES clause that contains non-compliant data.
- The second note tells you that one row (the first row of the two rows that you specified) was inserted successfully into the table.

## Displaying Integrity Constraints for a Table

### Overview

Sometimes you want to add data to a table but you are not sure what integrity constraints, if any, the table has. To display only the integrity constraints for a specified table, use a DESCRIBE TABLE CONSTRAINTS statement. (The DESCRIBE TABLE statement, which is discussed earlier in this chapter, lists both a CREATE TABLE statement and the table's integrity constraints in the SAS log.)

Note: Some versions of SAS display information about integrity constraints in output as well as in the SAS log.

General form, DESCRIBE TABLE CONSTRAINTS statement:

```
DESCRIBE TABLE CONSTRAINTS table-name-1 <, ... table-name-n>;
```

where

table-name specifies the table to be described as one of the following:

- a one-level name
- a two-level libref.table name
- a physical pathname that is enclosed in single quotation marks.

## Example

To display only the table constraints for the table Work.Discount4 that was created earlier, you submit the following PROC SQL step:

```
proc sql;
describe table constraints work.discount4;
```

### Table 5.16 SAS Log

```
NOTE: SQL table WORK.DISCOUNT4 ( bufsize=4096 ) has the
following integrity constraint(s):
-----Alphabetic List of Integrity Constraints-----
Integrity
* Constraint   Type   Variables   Where
------------------------------------------------
1   notnull_dest Not Null Destination
2   ok_discount  Check   Discount<=0.5
```

| # | Integrity Constraint | Type | Variables | Where Clause |
|---|---|---|---|---|
| 1 | notnull_dest | Not Null | Destination | |
| 2 | ok_discount | Check | | Discount<=0.5 |

As shown, Work.Discount4 has two integrity constraints: NotNull_Dest and OK_Discount.
