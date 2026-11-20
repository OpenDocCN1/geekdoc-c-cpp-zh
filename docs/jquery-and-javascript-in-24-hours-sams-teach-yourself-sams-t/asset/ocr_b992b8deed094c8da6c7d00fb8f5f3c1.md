The while keyword is followed by an expression within parentheses. This statement does not end in a semicolon. The statements inside the loop are a block statement surrounded by { and } braces.

The loop has the conditional expression x < 100. Each time that x is less than 100, the body of the loop is executed, and the value of x is displayed.

When x is equal to 100, the loop ends.

Without the x++ increment statement, the value of x would remain 0, and the loop would never end. This is called an infinite loop.

The Thirteens program in Listing 6.1 uses a while loop to display all multiples of 13 lower than 500.

# LISTING 6.1 The Full Text of Thirteens.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    int counter = 0;
6:
7:    while (counter < 500)
8:    {
9:       counter++;
10:      if (counter % 13 == 0)
11:      {
12:         std::cout << counter << " ";
13:      }
14:    }
15:
16:    std::cout << "\n";
17:    return 0;
18: }
```

This program produces the following output:

13 26 39 52 65 78 91 104 117 130 143 156 169 182 195
208 221 234 247 260 273 286 299 312 325 338 351 364
377 390 403 416 429 442 455 468 481 494

The Thirteens program demonstrates the fundamentals of the while loop. A condition is tested and the body of the while loop is executed while it is true. The condition tested on line 7 is whether the counter variable is less than 500. For as long as the condition is true, the body of the loop is executed.