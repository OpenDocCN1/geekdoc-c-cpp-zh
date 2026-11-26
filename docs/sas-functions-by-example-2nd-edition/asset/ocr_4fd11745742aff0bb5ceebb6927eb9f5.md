# Program 11.1: Converting FIPS codes to state names and abbreviations

```
**Primary functions: FIPNAME, FIPNAMEL, and FIPSTATE;

data fips;
   input Fips @0;
   Upper_state = fipname(Fips);
   Mixed_state = fipnamel(Fips);
   Abbrev = fipstate(Fips);
datalines;
1 2 3 4 5 34 . 50 95 99
;
title "Listing of Data Set FIPS";
proc print data=fips noobs;
run;
```

# Explanation

This straightforward program converts each of the FIPS codes to an uppercase and a mixed-case state name as well as a two-character state abbreviation. When the argument for these functions is not a valid FIPS code (which range from 1 to 95, as of this writing), the state name is "INVALID CODE" (in either uppercase or mixed-case) or two dashes for the state abbreviation (for example, the FIPS code 3). FIPS codes resulting in locations outside the U.S. result in territory names as values and values of – for the state abbreviations (for example, FIPS code 95). A missing value produces blanks for all three values. Values greater than the number of valid FIPS codes cause an error message to be printed to the log, and missing values result from all three functions. You can verify this by inspecting the following listing:

Listing of Data Set FIPS

| Fips | Upper_state | Mixed_state | Abbrev |
| :--- | :--- | :--- | :--- |
| 1 | ALABAMA | Alabama | AL |
| 2 | ALASKA | Alaska | AK |
| 3 | INVALID CODE | Invalid Code | -- |
| 4 | ARIZONA | Arizona | AZ |
| 5 | ARKANSAS | Arkansas | AR |
| 34 | NEW JERSEY | New Jersey | NJ |
| . | | | |
| 50 | VERMONT | Vermont | VT |
| 95 | PALMYRA ATOLL | Palmyra Atoll | -- |
| 99 | | | |