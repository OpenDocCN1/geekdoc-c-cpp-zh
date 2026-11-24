![](bbox=[0.256, 0.086, 0.888, 0.492])

# Querying Baby Names

+   **Step 2** Determine which files you need to read and write.
+   
+   We only need to read a single file, babynames.txt. We were not asked to save the output to a file, so we will just send it to the terminal.

+   **Step 3** Choose a mechanism for obtaining the file names.
+   
+   We do not need to prompt the user for the file name.

+   **Step 4** Choose between iterating over the file or reading individual lines.
+   
+   Since we will not be reading the entire file, but stopping when we reach 50 percent for either the boy names or the girl names, we need to read the individual lines. A for loop is used when you are iterating over the entire file.

+   **Step 5** With line-oriented input, extract the required data.
+   
+   We can split the input line into the five parts using the `split()` method because none of the names contain spaces such as "Mary Jane". When extracting the rank and percentages, the rank has values to be converted to an integer and the percentages have to be converted to floating-point values. We also need to strip the percent sign from the percentage string before converting it to a floating-point value.

+   **Step 6** Use functions to factor out common tasks.
+   
+   In the pseudocode, we wrote **Repeat for girl part**. Clearly, there is a common task that calls for a helper function. It involves two tasks:
+   
+   **Print the name if the total is less than 50 percent.**
+   **Add the percentage to the total.**