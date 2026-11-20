+   - Consider the program with the code below, where x and y are integer variables, all initially zero.

```
Original Thread 1 Code
x = 1;
y = 1;
// ...
```

+   - Suppose that, during optimization, the compiler transforms the preceding code to that shown below, effectively reordering two stores.

```
Optimized Thread 1 Code
y = 1;
x = 1;
// ...
```

+   - The execution of the optimized code is indistinguishable from a sequentially-consistent execution of the original code.

+   - The optimized program runs as if it were the original program.

+   - In a single-threaded program, loads and stores can be reordered without invalidating the SC model (if data dependencies are correctly considered).