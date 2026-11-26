# Function: ZIPSTATE

Purpose: To convert a ZIP code (character or numeric) to a standard two-character state abbreviation.

Syntax: ZIPSTATE (zip-code)

zip-code is a numeric variable, expression, or constant (for a ZIP code starting with 0, the leading 0 is not necessary) or a character variable, expression, or constant.

# Examples

For these examples, ZIPN = 12345, ZIPC = '08822'.

| Function | Returns |
|---|---|
| ZIPSTATE(ZIPN) | "NY" |
| ZIPSTATE(ZIPC) | "NJ" |
| ZIPSTATE(2*12222) | "VA" |

# Program 11.3: Converting ZIP codes to FIPS codes, state names, and state abbreviations

```
**Primary functions: ZIFFIPS, ZIPNAME, ZIPNAMEL, and ZIPSTATE;
data zip_to_other;
   input Zip @6;
   Fips = zipfips(Zip);
   State_caps = zipname(Zip);
   State_mixed = zipnamel(Zip);
   State_abbre = zipstate(Zip);
   format Zip z5.;
datalines;
12345 08822 98765
;
title "Listing of Data Set ZIP_TO_OTHER";
proc print data=zip_to_other noobs;
run;
```