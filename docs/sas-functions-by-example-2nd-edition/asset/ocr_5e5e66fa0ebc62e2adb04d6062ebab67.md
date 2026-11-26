```
title "Listing of data set LITERAL";
proc print data=literal noobs;
run;
```

# Explanation

Notice that valid V7 variable names are left unchanged. Each of the other variable names are converted to name literals, with the decision of placing the result in single or double quotes based on the rules stated previously. Here is the listing:

| Varname | Value | SASName |
|---|---|---|
| Valid123 | 100 | 'Valid123 |
| In valid | 200 | 'In valid'N |
| Black&White | 300 | 'Black&White'N |
| 'Single Quotes' | 400 | "'Single Quotes'"N |
| Double Quotes | 500 | "Double Quotes"N |
| Contains% | 600 | 'Contains%N |

# Function: NVALID

**Purpose:** Determines whether a character value conforms to either the V7 or ANY naming convention. It returns values of true or false.

**Syntax:** NVALID (*character-value* <,*validvarname*>)

*character-value* is any SAS character value.

*validvarname* is an optional argument that can be either 'ANY', 'V7', or 'NLITERAL'. If it is set to 'ANY' and the *character-value* contains 32 or fewer characters, including blanks, it will return a value of 'true'. If it is set to 'V7', it accepts as valid only names meeting the V7 conventions (see the following paragraphs). If it is set to 'NLITERAL', only V7 names or name literals are accepted as valid.

If you do not include the *validvarname* option, the execution of the function will depend on the value of the system option VALIDVARNAME (V7, ANY, or UPPER).