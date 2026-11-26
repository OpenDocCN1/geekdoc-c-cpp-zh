# Function: INPUTC

The next two functions in this group (INPUTC and INPUTN) are similar to the INPUT function with one important difference: They can assign the informat at run time. The INPUTC function is used for character informats and the INPUTN function is used with numeric formats. These functions are useful when you want to select an informat from information obtained from the data itself.

# Purpose:

Similar to the INPUT function except that the character informat can be assigned at run time.

# Syntax:

```
INPUTC(value, char-informat)
```

value is a character variable or character expression.

char-informat is a SAS or user-defined informat.

# Examples

For these examples, INFOR1 = "$GENDER.", INFOR2 = "$YESNO.", VALUE1 = "1", and VALUE2 = "2" ($GENDER AND $YESNO are user defined informats).

| Function | Returns |
|---|---|
| INPUTC(VALUE1, INFOR1) | "Male" |
| INPUTC(VALUE2, INFOR2) | "Yes" |

# Program 10.5: Using the INPUTC function to specify an informat at run time

```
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