Notice also that an observation is output only when the DATA step is processing the last visit for each subject. This is a very unusual application of the DIF function and you should always use extreme care if the DIF or LAG functions are executed conditionally. As before, you need to omit the values from any subject who has only one visit. The following listing shows one observation for each subject, with the current value of SBP and DBP and the difference between the first and last visit.

Listing of Data Set FIRST_LAST

| ID | Visit_date | SBP | DBP | Diff_SBP | Diff_DBP |
|---|---|---|---|---|---|
| 1 | 01APR2003 | 170 | 90 | -10 | -20 |
| 2 | 01APR2003 | 172 | 100 | 2 | 0 |
| 3 | 01AUG2003 | 128 | 78 | -.2 | -.2 |

# Functions That Perform Character-to-Numeric or Numeric-to-Character Conversion

# Function: INPUT

The first two functions in this group (INPUT and PUT) are being grouped together since they have something in common: they are commonly used to perform character-to-numeric (INPUT) or numeric-to-character (PUT) conversion. These two functions may be confusing at first, but they are extremely useful once you get the hang of them.

**Purpose:** To perform character-to-numeric conversion. Also useful in converting character values such as dates into true SAS numeric date values.

**Syntax:** `INPUT( value, informat)`

value is a character variable or character expression.

informat is a SAS or user-defined informat.

# Examples

For these examples, N_CHAR = '123' and CHAR_DATE = '10/21/1980'.