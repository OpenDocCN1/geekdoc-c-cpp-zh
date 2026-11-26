| String | Delim | N | Position | Length |
|---|---|---|---|---|
| ONE TWO THREE | Default | 2 | 5 | 3 |
| ONE TWO THREE | Default | -1 | 9 | 5 |
| ONE TWO THREE | # | 2 | 0 | 0 |
| One#Two Three*Four | Default | 2 | 5 | 4 |
| One#Two Three*Four | Default | -1 | 16 | 4 |
| One#Two Three*Four | # | 2 | 6 | 35 |

# Program 1.46: Using CALL SCAN to count the words in a string

```
**Primary function: CALL SCAN;
data count;
   input String $40.;
   do i = 1 to 99 until (Length eq 0);
      call scan(String,i,Position,Length);
   end;
   Num_words = i-1;
   drop Position Length i;
datalines;
ONE TWO THREE
ONE TWO
ONE
;
title "Listing of Data Set COUNT";
proc print data=count noobs;
run;
```

# Explanation

Note that the COUNTW function will accomplish this task directly—we are using CALL SCAN here as an illustration of how this CALL routine works.

When the value of the second argument in the CALL SCAN routine is greater than the number of words in a string, both the position and length values are set to 0. Here, the CALL routine is placed in a DO loop, which iterates until the routine returns a value of 0 for the length. The number of words is, therefore, one fewer than this number. Here is the listing: