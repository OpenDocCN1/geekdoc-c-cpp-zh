# ## Program Design

# ### Program Steps

The program must carry out the following general steps (this list of steps is sometimes called General Pseudocode):

+   1. Set the price for a cubic yard of mulch (currently 22.00).
+   2. Ask the user to input the number of square feet to be covered and the depth of the mulch to be spread over this area.
+   3. Calculate the number of cubic feet of mulch needed.
+   4. Calculate the number of cubic yards of mulch needed.
+   5. Calculate the total price for the mulch.
+   3. Display the results.

# ### Variables whose values will be input

```
double squareFeet    // square feet of land to be covered
int      depth        // how many inches deep the mulch is to be spread
```

# ### Variables whose values will be output

```
double cubicYards    // number of cubic yards of mulch needed
double totalPrice    // total price for all the cubic yards ordered
```

# ### Program Constants

```
double PRICE_PER_CUBIC_YD   // the price for 1 delivered cubic yard of mulch
```

# ### Additional Variables

```
double cubicFeet   // number of cubic feet of mulch needed
```

# ### Detailed Pseudocode (including actual variable names and needed calculations)

```
PRICE_PER_CUBIC_YD = 22.00
Input squareFeet    // with prompt
Input depth         // with prompt
cubicFeet = squareFeet * (depth / 12.0)
cubicYards = cubicFeet / 27
totalPrice = cubicYards * PRICE_PER_CUBIC_YD
Display cubicYards, PRICE_PER_CUBIC_YD, and totalPrice
```

# ### The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 3-34.