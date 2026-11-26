
Listing of Data Set CHANGE

| ID | Visit_date | SBP | DBP | Diff_SBP | Diff_DBP |
|---|---|---|---|---|---|
| 1 | 02MAR2003 | 178 | 100 | -2 | -10 |
| 1 | 01APR2003 | 170 | 90 | -8 | -10 |
| 2 | 01APR2003 | 172 | 100 | 2 | 0 |
| 3 | 01JUN2003 | 128 | 82 | -2 | 2 |
| 3 | 01AUG2003 | 128 | 78 | 0 | -4 |

## Program 10.3: Computing the difference in blood pressure between the first and last visit for each patient

```sas
***Primary function: DIF;
***This example uses the data set VISITS from the example above;
data first_last;
   set visits;
   by ID;
   ***Note: The DIF function is being executed conditionally.
   Be VERY careful if you do this;
   ***Delete any subject with only one visit;
   if first.ID and last.ID then delete;
   if first.ID or last.ID then do;
      Diff_SBP = dif(SBP);
      Diff_DBP = dif(DBP);
   end;
   if last.ID then output;
run;
title "Listing of Data Set FIRST_LAST";
proc print data=first_last noobs;
run;
```

### Explanation

This example clearly demonstrates what happens when you conditionally execute the DIF (or LAG) function. Notice that the DIF function is executed only for the first or last visit for each subject. As before, the value obtained during the first visit is either the current value minus a missing value (first subject) or the current value minus the last value for the previous subject. This is necessary to "prime the pump" and ensure that the next time the DIF function is executed, it will be computing the difference between the first and last visit.

Notice also that an observation is output only when the DATA step is processing the last visit for each subject. This is a very unusual application of the DIF function and you should always use extreme care if the DIF or LAG functions are executed conditionally. As before, you need to omit the values from any subject who has only one visit. The following listing shows one observation for each subject, with the current value of SBP and DBP and the difference between the first and last visit.

Listing of Data Set FIRST_LAST

| ID | Visit_date | SBP | DBP | Diff_SBP | Diff_DBP |
|---|---|---|---|---|---|
| 1 | 01APR2003 | 170 | 90 | -10 | -20 |
| 2 | 01APR2003 | 172 | 100 | 2 | 0 |
| 3 | 01AUG2003 | 128 | 78 | -.2 | -.2 |

## Functions That Perform Character-to-Numeric or Numeric-to-Character Conversion

### Function: INPUT

The first two functions in this group (INPUT and PUT) are being grouped together since they have something in common: they are commonly used to perform character-to-numeric (INPUT) or numeric-to-character (PUT) conversion. These two functions may be confusing at first, but they are extremely useful once you get the hang of them.

**Purpose:** To perform character-to-numeric conversion. Also useful in converting character values such as dates into true SAS numeric date values.

**Syntax:** `INPUT( value, informat)`

value is a character variable or character expression.

informat is a SAS or user-defined informat.

### Examples

For these examples, N_CHAR = '123' and CHAR_DATE = '10/21/1980'.

| Function | Returns |
|---|---|
| INPUT (N_CHAR, 3.) | 123 (numeric) |
| INPUT (N_CHAR, 9.) | 123 (numeric) |
| INPUT (CHAR_DATE, MMDDYY10.) | 7599 (equals 10/21/1980) |

## Program 10.4: Using the INPUT function to perform character-to-numeric conversion

```sas
**Primary function: INPUT;
***Create test data set;

data char;
   input Num $ Date1 : $10. Date2 : $9. Money : $12.;
datalines;
123 10/21/1980 21OCT1980 $123,000.45
XYZ 11/11/2003 01JAN1960 $123
;
data convert;
   set char(rename=(Num=C_num));
   Num = input(C_num, 9.);
   SASdate1 = input(Date1,mmddyy10.);
   SASdate2 = input(Date2,date9.);
   Dollar = input(Money,comma12.);
   format SASdate1 SASdate2 mmddyy10.;
run;

title "Listing of Data Set CONVERT";
proc print data=convert noobs;
run;
```

### Explanation

All the variables in the CHAR data set are character variables. Although you can force SAS to do a character-to-numeric conversion by multiplying the character variable by 1 or adding 0, that causes SAS to write messages to the log, and is considered by most SAS programmers to be sloppy programming. In this example, the user wanted to use the same variable name (NUM) for the numeric variable that was in the CHAR data set as a character variable. The usual trick is to use the RENAME= data set option to rename the character variable, which allows you to keep the same name for the numeric equivalent. A SAS variable cannot be both a character and a numeric value at the same time.

The two dates were read as character values (this happens frequently when you are importing dates from various databases or spreadsheets). The INPUT function allows you to “read” these values using the correct SAS date informats. Finally, the value with dollar signs and commas is converted to a numeric value by using the comma informat. Although not readily apparent, the dates in the following listing are true SAS dates that have been formatted using the MMDDYY10. format.

| C_num | Date1 | Date2 | Money |
|---|---|---|---|
| 123 | 10/21/1980 | 21OCT1980 | $123,000.45 |
| XYZ | 11/11/2003 | 01JAN1960 | $123 |

| Num | SASdate1 | SASdate2 | Dollar |
|---|---|---|---|
| 123 | 10/21/1980 | 10/21/1980 | 123000.45 |
| . | 11/11/2003 | 01/01/1960 | 123.00 |

If you examine the SAS log (shown next), you will see a note there that the character value of XYZ could not be read with a numeric informat.

```
NOTE: Invalid argument to function INPUT at line 203 column 10.
C_NUM=XYZ DATE1=11/11/2003 DATE2=01JAN1960 MONEY=$123 NUM=.
SASDATE1=11/11/2003 SASDATE2=01/01/1960 DOLLAR=123 _ERROR_=1 _N_=2
NOTE: Mathematical operations could not be performed at the following
places. The results of the operations have been set to missing
values.
Each place is given by: (Number of times) (Line):(Column).
1 at 203:10
```

To avoid error messages in the SAS log, you can use a ?? modifier with the INPUT function, much in the same way as you can with the INPUT statement. So, if you rewrote the line in question like this, there would be no errors listed in the SAS log.

```
INPUT (C_NUM,?? 9.);
```

### Function: INPUTC

The next two functions in this group (INPUTC and INPUTN) are similar to the INPUT function with one important difference: They can assign the informat at run time. The INPUTC function is used for character informats and the INPUTN function is used with numeric formats. These functions are useful when you want to select an informat from information obtained from the data itself.

**Purpose:**

Similar to the INPUT function except that the character informat can be assigned at run time.

**Syntax:**

```
INPUTC(value, char-informat)
```

value is a character variable or character expression.

char-informat is a SAS or user-defined informat.

### Examples

For these examples, INFOR1 = "$GENDER.", INFOR2 = "$YESNO.", VALUE1 = "1", and VALUE2 = "2" ($GENDER AND $YESNO are user defined informats).

| Function | Returns |
|---|---|
| INPUTC(VALUE1, INFOR1) | "Male" |
| INPUTC(VALUE2, INFOR2) | "Yes" |

## Program 10.5: Using the INPUTC function to specify an informat at run time

```sas
***Primary function: INPUTC
***Other functions: PUT;

proc format;
   invalue $codea
      'A' = 'Chair'
      'B' = 'Desk'
      'C' = 'Table';
   invalue $codeb
      'A' = 'Office Chair'
      'B' = 'Big Desk'
      'C' = 'Coffee Table';
   value code1 = '$codea.'
      2 = '$codeb.';
run;
```

```sas
data items;
input Year Letter : $1. @@;
length $ 12;
Item = inputc(Letter, put(Year, code.));
datalines;
1 A 1 B 2 A 1 C 2 C 2 B
;
title "Listing of Data Set ITEMS";
proc print data=items noobs;
run;
```

### Explanation

In this example, there are two sets of codes for office furniture, described by the two informats, SCODEA and SCODEB. The variable YEAR, read in as a data value, tells the program which informat to use. If YEAR is equal to 1, the result of PUT (YEAR, CODE.) is the character value "SCODEA." If YEAR is 2, the PUT function returns "SCODEB." This value is then used in the INPUTC function. Reading an "A" using the SCODEA informat results in the value "Chair." Reading an "A" using the SCODEB informat results in the value "Office Chair," etc. Here is a listing of data set ITEMS:

| Year | Letter | Item |
| :--- | :--- | :--- |
| 1 | A | Chair |
| 1 | B | Desk |
| 2 | A | Office Chair |
| 1 | C | Table |
| 2 | C | Coffee Table |
| 2 | B | Big Desk |
