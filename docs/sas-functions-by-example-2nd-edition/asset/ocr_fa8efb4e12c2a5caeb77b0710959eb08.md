# Explanation

If an X, Y, or Z (uppercase or lowercase) is found in the variable TAG_NUMBER, the function returns a number greater than 0 (true) and DESTINATION will be set to INTERNATIONAL. As you can see in the following listing, this use of the FINDDC function works as advertised.

| Tag_number | Destination |
|---|---|
| TI23 | Domestic |
| ty333 | International |
| 1357Z | International |
| UZYX | International |
| 888 | Domestic |
| ABC | Domestic |

# Program 1.17: Demonstrating the o modifier with FINDDC

```
**Primary function: FINDDC;
data o_modifier;
   input String $15.;
   @16 Look_for $1.;
   Position = finddc(String,Look_for,'io');
datalines;
Capital A here A
Lower a here X
Apple B
;
title "Listing of Data Set O_MODIFIER";
proc print data=o_modifier noobs heading=h;
run;
```

# Explanation

The o modifier is usually used to slightly improve efficiency of a program where the find character(s) is expressed as a constant or literal (i.e., do not change) as opposed to a variable.