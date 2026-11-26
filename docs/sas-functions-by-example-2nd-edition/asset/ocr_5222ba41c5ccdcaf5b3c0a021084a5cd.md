**Purpose:** To determine the number of elements in an array.

**Syntax:** DIM(array-name<,dimension>)
or
DIMn(array-name) where n is a dimension of a multidimensional array
array-name is the name of the SAS array for which you want to determine the number of elements.

# Examples

For these examples, four arrays are defined as follows:

```
ARRAY ONE[*] X1-X3;
ARRAY TWO[3:6] A1 A2 A3 A4;
ARRAY THREE[2, 3] X1-X6;
ARRAY MULT (5, 3) M1-M15;
```

| Function | Returns |
|---|---|
| DIM (ONE) | 3 |
| DIM (TWO) | 4 |
| DIM (THREE) | 2 (number of elements in the 1st dimension) |
| DIM (MULT) | 5 (number of elements in the 1st dimension) |
| DIM (MULT, 2) | 3 (number of elements in the 2nd dimension) |
| DIM2 (MULT) | 3 (number of elements in the 2nd dimension) |

# Program 5.1: Setting all numeric values of 999 to missing and all character values of 'NA' to missing

```
***Primary function: DIM;
***Other function: UPCASE;

data mixed;
   input X1-X5 A $ B $ Y Z;
datalines;
1 2 3 4 5 A B 6 7
2 999 6 5 3 NA C 999 10
5 4 3 2 1 na B 999 999
;
data array_1;
   set mixed;
```