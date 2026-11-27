each `use` should line up with the `if` it belongs to.
These visual cues are important because nested
`if` statements can be very long and complex.

# Figure 4-6

![](bbox=[0.15, 0.16, 0.85, 0.5])

# Checkpoint

4.17 Program 4-9 asks the user for a numeric
test score and displays the letter grade for
that score. Modify it so an error message is
displayed if the user enters a test score less
than 0.

4.18 What will the following program segment
display?

```
int x = 7, y = 10;
char section = 'A';
switch (section) {
    case 'A':
        if (x > y)
            section = 'B';
        else
            section = 'C';
    case 'B':
        if (x == y - 3)
            section = 'D';
        else
            section = 'E';
```