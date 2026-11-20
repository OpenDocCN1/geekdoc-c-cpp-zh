# LISTING 12.6 The Full Text of ReferenceSwap.cpp

```
1: #include <iostream>
2:
3: void swap(int &x, int &y);
4:
5: int main()
6: {
7: \tint x = 5, y = 10;
8:
9: \tstd::cout << "Main. Before swap, x: " << x
10: \t\t<< " y: " << y << std::endl;
11: \tswap(x, y);
12: \tstd::cout << "Main. After swap, x: " << x
13: \t\t<< " y: " << y << std::endl;
14:
15: \treturn 0;
16: }
17: void swap(int &rx, int &ry)
18: {
19: \tint temp;
20: \tstd::cout << "Swap. Before swap, rx: " << rx
21: \t\t<< " ry: " << ry << std::endl;
22: \ttemp = rx;
23: \trx = ry;
24: \try = temp;
25: \tstd::cout << "Swap. After swap, rx: " << rx
26: \t\t<< " ry: " << ry << std::endl;
27: }
28: 
29: 
30: }
```

In the program's output, the success of the swap is demonstrated:

```
Main. Before swap, x: 5 y: 10
Swap. Before swap, rx: 5 ry: 10
Swap. After swap, rx: 10 ry: 5
Main. After swap, x: 10 y: 5
```

Just as in the example with pointers, two variables are declared (line 7), and their values are displayed on lines 9-10. On line 11 the function swap() is called, but note that x and y are passed, not their addresses. The calling function simply passes the variables.

When swap() is called, program execution jumps to line 17, where the variables are identified as references to the reference & between the argument type and name. The values of x and y are displayed on lines 21-22, but note that no special operators are required. These are aliases for the original values and can be used as such.