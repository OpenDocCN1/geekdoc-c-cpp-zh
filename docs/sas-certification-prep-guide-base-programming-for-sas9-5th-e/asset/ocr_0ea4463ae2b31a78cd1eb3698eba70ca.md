The following statements are true about automatic conversion.

+   • It uses the w. informat, where w is the width of the character value that is being converted.

+   • It produces a numeric missing value from any character value that does not conform to standard numeric notation (digits with an optional decimal point, leading sign, or scientific notation).

# Table 14.2 Automatic Conversion of Character Variables

| Character Value | Automatic Conversion | Numeric Value |
|---|---|---|
| 12 . 47 | → | 12.47 |
| -8 . 96 | → | -8.96 |
| 1 . 243E1 | → | 12.43 |
| 1,742 . 64 | → | . |

# Restriction for WHERE Expressions

The WHERE statement does not perform automatic conversions in comparisons. The simple program below demonstrates what happens when a WHERE expression encounters the wrong data type. The variable Number contains a numeric value, and the variable Character contains a character value, but the two WHERE statements specify the wrong data type.

```
data work.convtest;
   Number=4;
   Character='4';
   run;
   proc print data=work.convtest;
   where character=4;
   run;
   proc print data=work.convtest;
   where number='4';
   run;
```

This mismatch of character and numeric variables and values prevents the program from processing the WHERE statements. Automatic conversion is not performed. Instead, the program stops, and error messages are written to the SAS log.