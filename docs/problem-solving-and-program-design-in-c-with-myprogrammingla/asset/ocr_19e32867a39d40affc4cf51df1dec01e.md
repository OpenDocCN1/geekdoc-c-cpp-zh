# DATA REQUIREMENTS

# New Types

```
```
quarter_t {fall, winter, spring, summer}
unit_t {emerg, medic, oncol, ortho, psych}
```
```

# Problem Constants

```
```
NUM_UNITS 5
NUM_QUARTERS 4
```
```

# Problem Inputs

```
```
Revenue transactions file
double revenue[NUM_UNITS][NUM_QUARTERS] /* revenue data array */
```
```

# Problem Outputs

```
```
double unit_totals[NUM_UNITS]; /* Totals for
   each row of table */
double quarter_totals[NUM_QUARTERS]; /* Totals for
   each column */
```
```

# DESIGN

# INITIAL ALGORITHM

+   1. Scan revenue data, posting by unit and quarter, and returning a value to show success or failure of the data scan.
+   2. If the data scan proceeded without error:
+      3. Compute unit totals (row sums).
+      4. Compute quarterly totals (column sums).
+      5. Display the revenue table along with the row and column sums.

# IMPLEMENTATION

# Coding Function main

We will call functions for steps 1, 3, 4, and 5. After introducing a program variable status to record the success or failure of the data scan, we can code function main directly from our initial algorithm pseudocode. Figure 7.24 shows the main function along with the necessary preprocessor directives and type definitions.