We can make a function with 13 branches, one for each valid letter grade.

```
## Converts a number to the nearest letter grade.
# @param x a number between 0 and 4.3.
# @return the nearest letter grade
def numberToGrade(x) :
    if x >= 4.15 : return "A+"
    if x > 3.85 : return "A"
    if x > 3.5 : return "A-"
    if x > 3.15 : return "B+"
    if x > 2.85 : return "B"
    if x > 2.5 : return "B-"
    if x > 2.15 : return "C+"
    if x > 1.85 : return "C"
    if x > 1.5 : return "C-"
    if x > 1.15 : return "D+"
    if x > 0.85 : return "D"
    if x > 0.5 : return "D-"
    return "F"
```

# Step 4 Find the minimum of four numbers.

Finally, how do we find the smallest of four numbers? Python provides the `min` function that accepts multiple values as its arguments and returns the minimum from among those values. For example:

```
result = min(5, 8, 2, 23)
will assign 2 to variable result.
```

# Step 5 Process a line.

As previously described, to process a line, we follow these steps:

+   Read in the four input strings.
+   Convert grades to numbers.
+   Compute the average after dropping the lowest grade.
+   Print the grade corresponding to that average.

However, if we read the first input string and find a Q, we need to signal to the caller that we have reached the end of the input set and that no further calls should be made.

Our function will return a boolean value, True if it was successful, False if it encountered the sentinel.

```
# Processes one line of input.
# @return True if the sentinel was encountered or False otherwise
def processLine() :
    # Read the first grade.
    grade1 = input("Enter the first grade or Q to quit: ")
    if grade1.upper() == "Q" :
        return True
    # Read the next three grades.
    grade2 = input("Enter the second grade: ")
    grade3 = input("Enter the third grade: ")
    grade4 = input("Enter the fourth grade: ")
    # Compute and print their average.
    x1 = gradeToNumber(grade1)
    x2 = gradeToNumber(grade2)
```