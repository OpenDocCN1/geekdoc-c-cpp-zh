# Output 6.13 PROC PRINT Output with Multiple LABEL Statements (partial output)

| Obs | Age of Patient | Height in Inches |
|---|---|---|
| 1 | 27 | 72 |
| 2 | 34 | 66 |
| ... more observations... | | |
| 17 | 43 | 65 |
| 18 | 25 | 75 |
| 19 | 22 | 63 |
| 20 | 41 | 67 |
| 21 | 54 | 71 |

# Example: Using a Single LABEL Statement to Assign Multiple Labels

You can also assign multiple labels using a single LABEL statement.

```
proc print data=cert.admit label;        /* 41 */
   var actlevel height weight;
   label actlevel='Activity Level',      /* 42 */
         height='Height in Inches',
         weight='Weight in Pounds';
run;
```

+   1. Use the LABEL option with the PROC PRINT statement.
+   
+   2. A single LABEL statement assigns three labels to three different variables. Note that you do not need a semicolon at the end of your label until you are ready to close your LABEL statement. In this example, the semicolon is at the end of the label for Weight.

# Output 6.14 PROC PRINT Output with a Single LABEL Statement (partial output)

| Obs | Activity Level | Height in Inches | Weight in Pounds |
|---|---|---|---|
| 1 | HIGH | 72 | 168 |
| 2 | HIGH | 66 | 152 |
| ... more observations... | | | |
| 17 | MOD | 65 | 123 |
| 18 | HIGH | 75 | 188 |
| 19 | LOW | 63 | 139 |
| 20 | HIGH | 67 | 141 |
| 21 | MOD | 71 | 183 |

# Using Permanently Assigned Labels

When you use a LABEL statement within a PROC step, the label applies only to the output from that step.

However, in PROC steps, you can also use permanently assigned labels. Permanent labels can be assigned in the DATA step. These labels are saved with the data set, and they can be reused by procedures that reference the data set.