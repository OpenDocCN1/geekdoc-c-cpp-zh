![](bbox=[0.08, 0.1, 0.75, 0.58])

# FIGURE 5-4

As you see, the `power()` function is called a total of four times to generate x³, three of the calls being recursive where the function is calling itself.

# Using Recursion

Unless you have a problem that particularly lends itself to using recursive functions, or if you have no obvious alternative, it’s generally better to use a different approach, such as a loop. This is much more efficient than using recursive function calls. Think about what happens with our last example to evaluate a simple product, x*x* ... .xn times. On each call, the compiler generates copies of the two arguments to the function, and also has to keep track of the location of return to when each return is executed. It’s also necessary to arrange to save the contents of various registers in your computer so that they can be used within the function `power()`, and, of course, these need to be restored to their original state at each return from the function. With a quite modest depth of recursive call, the overhead can be considerably greater than if you use a loop.