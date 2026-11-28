```
27 {
28 MessageBox.Show("The arrays are not equal.");
29 }
```

This code determines whether `firstArray` and `secondArray` (declared in lines 1 and 2) contain the same values. A Boolean flag variable, `arraysEqual`, is declared and initialized to `true` in line 3. The `arraysEqual` variable used to signal whether the arrays are equal. Another variable, `index`, is declared and initialized to 0 in line 4. The index variable is used in a loop to step through the arrays.

First, the `if` statement in line 7 determines whether the two arrays are the same length. If they are not the same length, then the arrays cannot be equal, so the flag variable `arraysEqual` is set to `false` in line 9. Then a `while` loop begins in line 13. The loop executes as long as `arraysEqual` is true and the index variable is less than `firstArray.Length`. During each iteration, it compares a different set of corresponding elements in the arrays. When it finds two corresponding elements that have different values, the flag variable `arraysEqual` is set to `false`.

After the loop finishes, an `if` statement examines the `arraysEqual` variable in line 22. If the variable is `true`, then the arrays are equal and a message indicating so is displayed in line 24. Otherwise, they are not equal, so a different message is displayed in line 28.

# Totaling the Values in an Array

To calculate the total of the values in a numeric array, you use a loop with an accumulator variable. First, the accumulator is initialized with 0. Then, the loop steps through the array, adding the value of each array element to the accumulator.

```
1 // Create an int array.
2 int[] units = { 2, 4, 6, 8, 10 };
3 // Declare and initialize an accumulator variable.
4 double total = 0;
5 // Step through the array, adding each element to
6 // the accumulator.
7 for (int index = 0; index < units.Length; index++)
8 {
9 total += units[index];
10 }
11 // Display the total.
12 MessageBox.Show("The total is " + total);
```

# Averaging the Values in an Array

The first step in calculating the average of all the values in a numeric array is to get the total of the values. The second step is to divide the total by the number of elements in the array. The following code shows an example:

```
1 // Create an array.
2 double[] scores = { 92.5, 81.6, 65.7, 72.8 }
3 // Declare and initialize an accumulator variable.
4 double total = 0.0;
5 // Declare a variable to hold the average.
```