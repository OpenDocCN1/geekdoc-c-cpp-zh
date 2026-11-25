```
11: std::cout << " Have the Seattle Mariners won the World Series yet?\n";
12:
13: std::cout << " \nIn the year " << year++ << " passes.\n";
14: std::cout << " The year " << year++ << " passes.\n";
15: std::cout << " The year " << year++ << " passes.\n";
16:
17: std::cout << " Surely the Mariners have won the Series by now.\n";
18: return 0;
19: }
```

This program displays the following output:

The year 2011 passes.
The year 2012 passes.
The year 2013 passes.

It is now 2013. Have the Seattle Mariners won the World Series yet?

The year 2013 passes.
The year 2014 passes.
The year 2015 passes.

Surely the Mariners have won the Series by now.

The Years program counts forward the years, anticipating the first World Series victory by the Seattle Mariners, one of only two Major League Baseball franchises to never reach the World Series. The program begins by setting the year variable to 2010 in Line 5.

Line 6 produces the first output of the program: "The year 2011 passes." Take note that the year is 2011, not 2010 as it was originally set. This happens because the prefix operator in that line changes the value of year before it is displayed.

Several years pass, and in line 10, the year equals 2013.

Line 13 produces this output: "The year 2013 passes." The year remains 2013 because the postfix operator changes the value of year after it is displayed.

> By the Way
> There are three ways of adding 1 to a variable in C++: a = a + 1, a += 1, and a++. This leads to some confusion about which one is best to use. There’s no best way. As long as you know what your code is doing, all three ways are perfectly acceptable.

# Operator Precedence

The values produced by complex expressions depend on the order of precedence, which is the order in which expressions are evaluated. Here’s a complex expression with three operators:

```
int x = 5 + 3 * 8;
```