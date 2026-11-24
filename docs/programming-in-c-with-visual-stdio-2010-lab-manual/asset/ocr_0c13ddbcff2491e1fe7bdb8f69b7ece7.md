+   a. Update the results.Text property with the value of the Result parameter of the RunWorkerComplete event handler.

+   b. Enable the displayResults button.

+   c. Update the statusMessage status bar item to “Ready”.

+   2. Build the solution and correct any errors.

# ▶ Task 9: Test the solution

+   1. Run the application.

+   2. Click Display, and make a note of the Time (ms) value that is displayed next to the Display button.

+   3. Click Display two more times. The times for these operations will probably be lower than the time that the initial query took because the various internal data structures have already been initialized. Make a note of these times.

**Note:** The time that is displayed is the time that is required to fetch the data by using the LINQ query, but not the time that is taken to format and display this data. This is why the “Fetching results” message appears for several seconds after the data has been retrieved.

+   4. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 40.641 values.

+   5. Use the DatePicker and slider controls to modify the search criteria to the values in the following table, and then click Display again.

| Criteria | Value |
|---|---|
| Test Date | From 02/01/2009 To 02/28/2009 |
| Temperature | From 250 to 450 |

+   6. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 1,676 values. Note the time that it took to complete the search—the time should be less than the times that you recorded in Step 3. Keep a note of these values for comparison in Exercise 2.