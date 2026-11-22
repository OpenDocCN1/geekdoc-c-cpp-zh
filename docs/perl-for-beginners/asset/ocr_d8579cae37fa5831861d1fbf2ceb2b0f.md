# 18 Formatted printing

Up to now, our print statements have been simple instructions to print a single string, the only complication that we have seen so far being the possibility of including variable names within the string which are replaced by their values when the print statement is reached:

```
$total = 14726;
print "The total is: $total\n";
The total is: 14726
```

Often, though, we need more control than this over print formatting, so that complex data sets can be laid out in a way which looks clear to human readers.

This is achieved using the keyword printf (“print formatted”) rather than print. A printf statement takes a list of arguments; the first element of the list is a string to be printed (we’ll call this the print string), subsequent elements identify items to be incorporated into the print string, and the print string contains instructions specifying how to format those other items for inclusion in itself. A formatting instruction is a sequence beginning with the % sign, ending with a letter identifying the type of item to be displayed, and (often) having intermediate symbols which “fine-tune” the display format.

For example, the type-letter for integers (whole numbers) is d; and a number between the % sign and the type-letter specifies a minimum field width. So, rather than writing print "The total is: $total\n" above, we could instead have written:

```
printf("The total is:%6d\n", $total);
```

Why might one prefer to do that? Well, for instance, suppose that this line occurs within a loop (so that successive totals will be written out), and suppose that the value of $total varies considerably from pass to pass through the loop; then the lines printed out by our printf statement will look like this:

```
The total is: 14726
The total is: 3
The total is: 279
```