```
12\tcin >> index;\n13\t// Display factorial\n14\tcout << "Fibonacci number at index " << index << " is "\n15\t\t<< fib(index) << endl;\n16\t}\n17\treturn 0;\n18\t}\n19\t}\n20\t// The function for finding the Fibonacci number\n21\tint fib(int index)\n22\t{\n23\tif (index == 0) // Base case\n24\treturn 0;\t\t// base case\n25\telse if (index == 1) // Base case\n26\treturn 1;\t\t// base case\n27\telse // Reduction and recursive calls\n28\treturn fib(index - 1) + fib(index - 2); // recursion\n29\t}\n30\t}
```

```
Enter an index for the Fibonacci number: 7 [Enter]\nFibonacci number at index 7 is 13
```

The program does not show the considerable amount of work done behind the scenes by the computer. Figure 17.4, however, shows successive recursive calls for evaluating fib(4). The original function. fib(4), makes two recursive calls, fib(3) and fib(2), and then returns fib(3) + fib(2). But in what order are these functions called? In C++, operands for the binary + operator may be evaluated in any order. Assume it is evaluated from the left to right. The labels in Figure 17.4 show the order in which functions are called.

![](bbox=[0.105, 0.58, 0.9, 0.82])

FIGURE 17.4 Invoking fib(4) spawns recursive calls to fib.

As shown in Figure 17.4, there are many duplicated recursive calls. For instance, fib(2) is called twice, fib(1) three times, and fib(0) twice. In general, computing fib(index) requires twice as many recursive calls as are needed for computing fib(index - 1). As you try larger index values, the number of calls substantially increases, as shown in Table 17.1.