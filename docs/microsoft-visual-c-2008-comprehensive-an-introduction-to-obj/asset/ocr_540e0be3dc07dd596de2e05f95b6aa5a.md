» You can perform more than one test by evaluating compound conditions, as in the following:

```
for(g = 0; g < 3 && h > 1; ++g)
```

» You can decrement or perform some other task at the end of the loop's execution, as in:

```
for(g = 5; g >= 1; --g)
```

» You can perform multiple tasks at the end of the loop's execution, as in:

```
for(g = 0; g < 5; ++g, ++h)
```

» You can leave one or more portions of the for expression empty, although the two semicolons are still required as placeholders to separate the three sections.

TWO TRUTHS & A LIE You will learn about a similar loop, the foreach loop, when you study arrays in Chapter 5.

Generally, you should use the for loop for its intended purpose, which is a shorthand way of programming a definite loop.

Just as with a decision or a while loop, statements in a for loop can be blocked. For example, the following loop displays "Hello" and "Goodbye" four times each:

```
const int TIMES = 4;
for(int var = 0; var < TIMES; ++var)
{
    Console.WriteLine("Hello") ;
    Console.WriteLine("Goodbye") ;
}
```

Without the curly braces in this code, "Hello" would be displayed four times, but "Goodbye" would be displayed only once.

+   # TWO TRUTHS AND A LIE: USING THE for LOOP
+   
+   1. The following statement displays the numbers 3 through 6:
+      `for (int x = 3; x <= 6; ++x)`
+      `Console.WriteLine(x);`
+   
+   2. The following statement displays the numbers 4 through 9:
+      `for (int x = 3; x < 9; ++x)`
+      `Console.WriteLine(x + 1);`
+   
+   3. The following statement displays the numbers 5 through 12:
+      `for (int x = 5; x < 12; ++x)`
+      `Console.WriteLine(x);`
+   
+   *The false statement is #2. That loop only displays the numbers 5 through 11, because 11 is when x is 12 the loop body is not executed*