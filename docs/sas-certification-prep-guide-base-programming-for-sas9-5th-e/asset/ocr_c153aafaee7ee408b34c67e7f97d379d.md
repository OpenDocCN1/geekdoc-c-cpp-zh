```
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

# Output 9.6 StressTest Data Set with Dropped Variables (partial output)

| Obs | ID | Name | RestHR | MaxHR | RecHR | Tolerance | TotalTime | SumSec | TestLength |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | D | 758 | 6158 | Normal |
| 2 | 2501 | Bonaventure, T | 78 | 177 | 139 | I | 673 | 6831 | Short |
| 3 | 2539 | LaMance, K | 75 | 168 | 141 | D | 706 | 7537 | Short |
| 4 | 2544 | Jones, M | 79 | 187 | 136 | N | 746 | 8283 | Short |
| 5 | 2555 | King, E | 70 | 167 | 122 | I | 793 | 9076 | Normal |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 12 | 2579 | Underwood, K | 72 | 165 | 127 | S | 799 | 14639 | Normal |
| 13 | 2584 | Takahashi, Y | 76 | 163 | 135 | D | 967 | 15606 | Long |
| 14 | 2588 | Iwan, H | 70 | 182 | 126 | N | 941 | 16547 | Long |
| 15 | 2589 | Wilcox, E | 78 | 189 | 138 | I | 897 | 17444 | Long |
| 16 | 2595 | Warren, C | 77 | 170 | 136 | S | 730 | 18174 | Short |

Another way to exclude variables from a data set is to use the DROP statement or the KEEP statement. Like the DROP= and KEEP= data set options, these statements drop or keep variables. However, the DROP and KEEP statements differ from the DROP= and KEEP= data set options in the following ways:

+   - You cannot use the DROP and KEEP statements in SAS procedure steps.
+   - The DROP and KEEP statements apply to all output data sets that are named in the DATA statement. To exclude variables from some data sets but not from others, use the DROP= and KEEP= data set options in the DATA statement.

The KEEP statement is similar to the DROP statement, except that the KEEP statement specifies a list of variables to write to output data sets. Use the KEEP statement instead of the DROP statement if the number of variables to keep is smaller than the number to drop.

```
Syntax, DROP, and KEEP statements:

DROP variable(s);
KEEP variable(s);

variable(s) identifies the variables to drop or keep.
```

# Example: Using the DROP Statement

The following example uses the DROP statement to drop unwanted variables.

```
data work.stresstest;
   set cert.tests;
   if tolerance='D';
   drop timemin timesec;
```