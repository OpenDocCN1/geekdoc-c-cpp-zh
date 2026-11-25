# LISTING 12.6 Continued

```
7: int x = 5, y = 10;
8:
9: std::cout << "Main. Before swap, x: " << x
10: << " y: " << y << '\n';
11: swap(x, y);
12: std::cout << "Main. After swap, x: " << x
13: << " y: " << y << '\n';
14: return 0;
15: }
16:
17: void swap(int& rx, int& ry)
18: {
19: int temp;
20:
21: std::cout << "Swap. Before swap, rx: " << rx
22: << " ry: " << ry << '\n';
23:
24: temp = rx;
25: rx = ry;
26: ry = temp;
27:
28: std::cout << "Swap. After swap, rx: " << rx
29: << " ry: " << ry << '\n';
30: }
```

In the program's output: the success of the swap is demonstrated:

```
Main. Before swap, x:5 y:10
Swap. Before swap, rx:5 ry:10
Swap. After swap, rx:10 ry:5
Main. After swap, x:10 y:5
```

Just as in the example with pointers, two variables are declared (line 7), and their values are displayed on lines 9 and 10. On line 11 the function swap() is called, but note that x and y are passed, not their addresses. The calling function simply passes the variables.

When swap() is called, program execution jumps to line 17, where the variables are identified as references by the reference operator & between the argument's type and name. The values of x and y are displayed on lines 20-21, but note that no special operators are required. These are aliases for the original values and can be used as such.

On lines 24-26 the values are swapped, and then they're displayed on lines 28-29. Program execution jumps back to the calling function, and on lines 12 and 13 the values are displayed in main(). Because the parameters to swap() are declared to be references, the values from main() are passed by reference, and thus are changed in main(), as well.

References provide the convenience and ease of use of normal variables with the power and pass-by-reference capability of pointers.