# **Function: VTYPEX**

**Purpose:** To determine if a variable is character or numeric.

**Syntax:** VTYPEX (expression)

expression is an expression that evaluates to a SAS variable name.

Note: By default, the result of this function is a character variable of length 1. Values of "C" or "N" are returned for character and numeric variables, respectively.

# Examples

| Function | Returns |
| :--- | :--- |
| VTYPEX ('X' || '1') where X1 is a numeric variable | "N" |
| VTYPEX ('CH' || 'AR') where CHAR is a character variable | "C" |

# Program 15.1: Creating a test data set for use with most of the V functions

```
proc format;
   value yesno 1='yes' 0='no';
   invalue read 0-5 = 777
         6-9 = 888
         other = 999;
run;
data var;
   informat Char $char1. y read2. z 3.2 Money dollar5.;
   input #1 x @1
         @2 Char $char1.
         @3 y read2.
         @5 z 3.2
         @8 Money dollar5.
         @13 (al-a1) (1.)
         @16 Date mmddyy10.;
   format x yesno. Money dollar8.2 z 7.4;
   label x = 'The x variable'
         y = 'Pain scale'
         Money = 'Housing cost';
   array oscar[3] al-a3;
   datalines;
   IB 31231,765987
   ON 86543,123234
   ;
```