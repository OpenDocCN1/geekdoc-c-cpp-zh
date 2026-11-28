which allow the compiler to make certain adjustments so that your code can run faster without changing what it does. For example, if you declare a variable and never use it, optimized code will strip it out. Unoptimized code will leave it in. The Debug configuration has this turned off. When debugging your code, these optimizations can make it harder to hunt down problems. As you are building your program, it is usually better to run with the Debug configuration. When you’re ready to share your program with others, you compile it with the Release configuration instead.

You can choose which configuration you’re using by picking it from the toolbar’s dropdown list, near where the green arrow button is to start your program.

![](bbox=[0.34, 0.27, 0.65, 0.3])