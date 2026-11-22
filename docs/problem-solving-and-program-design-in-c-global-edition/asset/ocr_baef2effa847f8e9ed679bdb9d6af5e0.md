# TESTING

To test the revenue summary program, create four sample data files. In one, place only correct data. In the second, include a unit number >> NUM_UNITS. In the third, include a quarter number >> NUM_QUARTERS. In the fourth file, place a data format error such as a letter where a number belongs. Check that your correct data file produces reasonable results: The sum of the unit totals should match the sum of the quarterly totals. Verify that the program produces the correct error message for each erroneous file.

# EXERCISES FOR SECTION 7.9

# Self-Check

+   1. For each fragment, which array locations are displayed and in what order?
+   a. for (next_quarter = summer;
+   next_quarter <= spring;
+   ++next_quarter)
+   printf("%14.2f", revenue[oncol][next_quarter]);
+   b. for (next_unit = emery;
+   next_unit <= psych;
+   ++next_unit)
+   printf("%14.2f", revenue[next_unit][spring]);
+   c. for (next_quarter = fall;
+   next_quarter <= spring;
+   ++next_quarter)
+   for (next_unit = emery;
+   next_unit <= psych;
+   ++next_unit)
+   printf("%14.2f", revenue[next_unit][next_quarter]);
+   printf("\n");

# Programming

+   1. Write functions sum_rows and sum_columns called from function main in Fig. 7.24. Write function display_unit called from function display_table in Fig. 7.26.

+   2. Write a function that determines who has won a game of tic-tac-toe. The function should first check all rows to see whether one player occupies all the cells