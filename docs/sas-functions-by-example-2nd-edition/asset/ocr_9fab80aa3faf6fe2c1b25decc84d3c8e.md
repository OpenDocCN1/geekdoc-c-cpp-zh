# Examples

| Function | Returns |
|---|---|
| TRUNC(3.,3) | 3.0000000000000 |
| TRUNC(3.,4) | 3.00000000000000 |
| TRUNC(3.,8) | 3.000000000000000 |
| TRUNC(3.1,3) | 3.0996093750000 |
| TRUNC(3.1,4) | 3.0999984741211 |
| TRUNC(3.1,8) | 3.100000000000000 |

# Program 6.7: Logical comparisons with numbers stored with fewer than 8 bytes of precision

```
***Primary function: TRUNC;

data test;
   length x4 4 x8 8;
   input x4 x8;
   datalines;
1.234 1.234
;
data truncatest;
   set test;
   if x8 = 1.234 then Compare_x8 = 'True ';
   else Compare_x8 = 'False';
   if x4 = 1.234 then Compare_x4 = 'True ';
   else Compare_x4 = 'False';
   if x4 = trunc(1.234,4) then Compare_trunc_x4 = 'True ';
   else Compare_trunc_x4 = 'False';
run;

title "Listing of Data Set TRUNCTEST";
proc print data=truncatest noobs;
run;
```

# Explanation

To understand what is going on here, you need to remember that all numerical values, regardless of their storage length, are expanded to 8 bytes when they are brought into the PDV. When this happens, you lose precision. For example, if you store a numeric value in 4 bytes and it is brought into the PDV, SAS adds 4 bytes of zeros. If you then try to compare this value to a numerical constant, the values may not agree. In this program, the variables X4 and X8 are read from data set TEST. The value of X8 agrees with the numerical constant