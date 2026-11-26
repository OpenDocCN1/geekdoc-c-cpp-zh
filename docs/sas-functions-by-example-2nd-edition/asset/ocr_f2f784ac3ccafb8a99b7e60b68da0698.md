# Program 1.22: Extracting the last two characters from a string, regardless of the length

```
**Primary functions: LENGTH, SUBSTR;
data extract;
   input @1 String $20.;
   Last_two = substr(String,length(String)-1,2);
datalines;
ABCDE
AX12345SNY
126789
;
title "Listing of Data Set EXTRACT";
proc print data=extract noobs;
run;
```

# Explanation

This program demonstrates how you can use the LENGTH and SUBSTR functions together to extract portions of a string when the strings are of different or unknown lengths. To see how this program works, take a look at the first line of data. The LENGTH function will return a 5, and (5–1) = 4, the position of the next to the last (penultimate) character in STRING. See the following listing:

| String | Last_two |
|---|---|
| ABCDE | DE |
| AX12345SNY | NY |
| 126789 | 89 |