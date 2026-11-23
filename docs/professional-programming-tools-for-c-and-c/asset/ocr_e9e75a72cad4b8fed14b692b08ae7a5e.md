# # How to use the Profile to Optimise

We can try to optimise performance bottlenecks you may spot at the top of your flat profile and call graph

+   1. **Short, frequently called utility functions** - consider inlining.
+   2. **Long functions** - look at the code - can it be simplified?
+   3. **Chains of many tiny functions** - hard to analyse and add up individually - look at the call graph to help guide optimisation.

Inlined code is duplicated in your compiled program, rather than being reused in a function call. This avoids function call overhead, and can be suitable for very small functions that are used everywhere. C++ and C99 have the inline keyword for functions. You can use a macro for one-liners.

Some functions do a lot of heavy lifting and need to be time-expensive. Our goal here is to find code that can be simplified, and check for unexpected costs. In expensive functions you can think about algorithmic complexity - look for nested loops.

![](bbox=[0.12, 0.56, 0.92, 0.85])

Figure 5.3. In a monster update function every monster looks at every other monster. Can we simplify this by only looking at a subset of other monsters?