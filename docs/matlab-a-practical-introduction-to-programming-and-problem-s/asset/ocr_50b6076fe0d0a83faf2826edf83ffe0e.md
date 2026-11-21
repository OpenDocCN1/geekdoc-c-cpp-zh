*****
*****
*****
*****

Since lines of output are controlled by printing the newline character, the basic algorithm is:

+   - For every row of output,
+     - Print the required number of stars
+     - Move the cursor down to the next line (print `\n`)

```
printstars.m
% Prints a box of stars
% How many will be specified by 2 variables
% for the number of rows and columns

rows = 3;
columns = 5;
% loop over the rows
for i = 1:rows
    % for every row loop to print * s and then one \n
    for j = 1:columns
        fprintf('*')
    end
    fprintf ('\n')
end
```

Running the script displays the output:

```
>> printstars
*****
*****
*****
```

The variable rows specifies the number of rows to print, and the variable columns specifies how many stars to print in each row. There are two loop variables. i is the loop variable for the rows, and j is the loop variable for the columns. Since the number of rows is known and the number of columns is known (given by the variables rows and columns), for loops are used. There is one loop to loop over the rows, and another to print the required number of stars.

The values of the loop variables are not used within the loops, but are used simply to iterate the correct number of times. The first for loop specifies that the action will be repeated “rows” times. The action of this loop is to print stars and then the newline character. Specifically, the action is to loop to print columns stars (e.g., five stars) across one line. Then, the newline character is printed after all five stars to move the cursor down to the next line.

In this case, the outer loop is over the rows, and the inner loop is over the columns. The outer loop must be over the rows because the script is printing a