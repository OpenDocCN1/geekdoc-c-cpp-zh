Because the if /else statement tests several different conditions, consisting of different variables and because it tests values with relational operators other than equal-to.

The case statements must be followed by an integer constant, not a relational expression.

That is serious.

```
switch (userNum).
{
    case 1 : cout << "One";
    break;
    case 2 : cout << "Two";
    break;
    case 3 : cout << "Three";
    break;
    default: cout << "Enter 1, 2, or 3 please.\n";
}
```

Here is the converted if/else if statement found in the program segment.
switch (selection)
{
    case 1 : cout << "Pi times radius squared\n";
    break;
    case 2 : cout << "length times width\n";
    break;
    case 3 : cout << "Pi times radius squared times height\n";
    break;
    case 4 : cout << "Well okay then, good bye!\n";
    break;
    default : cout << "Not good with numbers, eh?\n";
}

enum must be lowercase. There should be no = sign. The symbolic names in the enumeration list should not be in quotes. It should end with a semicolon.

```
if (color <= yellow)
cout "primary color \n";
else
cout "mixed color \n";
```

# Chapter 5

+   A) 4
+   B) 0
+   C) 0. Notice the semicolon after the while test expression. This causes an infinite loop that prints nothing.
+   D) Notice the missing braces. This means the line that increments count is not in the loop, so count always remains less than 5, causing an infinite loop. The cout statement executes over and over again until the user stops the program.

```
int num = 1;
while (num <= 15)
{
    cout << num << endl;
    num += 2;
}
```