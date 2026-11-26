**Purpose:** To perform modular arithmetic. Also useful to select or process every nth observation.

**Syntax:** MOD (numeric-value, modulo)

numeric-value is a numeric variable or expression.

modulo is a constant or a numeric variable. The function returns the remainder after numeric-value is divided by modulo.

# Examples

| Function | Returns |
| :--- | :--- |
| MOD(15, 4) | 3 |
| MOD(4, 15) | 4 |
| MOD(7, 2) | 1 |

# Program 8.2: Using the MOD function to choose every nth observation from a SAS data set

```
***Primary function: MOD
***Other functions: INT, RANUNI;

***Create test input data set;
data big;
   do Subj = 1 to 20;
      x = int(10*ranuni(0)); /* Random integers from 0 to 9 */
      output;
   end;
run;

%let n = 4; /* Every 4th observation will be selected */

data every_n;
   set big;
   if mod(_n_, &n) = 1;
   /* Selects every nth observation, starting with the 1st */
run;

title "Listing of data set EVERY_N";
proc print data=every_n nos;
run;
```