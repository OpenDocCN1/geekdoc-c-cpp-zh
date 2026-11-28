# CONTINUITY

Let's consider the two functions

```
f(x) = x
and g(x) = { x if x ≠ 2
           { 3 if x = 2
```

![](bbox=[0.078, 0.092, 0.283, 0.263])

The graphs of these functions appear in Figures 22.31 and 22.32, respectively. Looking at either the graphs or the algebraic definitions, you can see that the two functions are exactly the same, except at one point. At that point, when x = 2, there is a "break" in the graph of g, but no "break" in the graph of f. The function g is an example of a function that is not continuous, while f demonstrates a continuous function.

![](bbox=[0.078, 0.298, 0.283, 0.463])

The break in g is used to determine that the function is not continuous. One way of thinking of a continuous function is that it is a function you can draw without lifting your pencil from the paper. Look again at the graphs of f and g. You could draw f without lifting your pencil. You could not draw g without lifting your pencil.

# CONTINUITY AT A POINT

As we saw above, we can describe a function as either continuous or noncontinuous by looking at how it is drawn. We can use the idea of limits to provide an algebraic definition of continuity. Look again at the definitions of f and g. What is lim f(x)? What are f(2) and g(2)?

As you can see, lim_{x->2} f(x) = f(2) = 2. We know that f is a continuous function at x = 2. But lim_{x->2} g(x) = 2 ≠ g(2) = 3; thus g is not a continuous function, or is discontinuous at x = 2. This provides us with a more formal definition:

> # CONTINUITY AT A POINT
> 
> A function f is continuous at x = c if and only if the following three conditions are satisfied:
> 
> (a) f(x) is defined at x = c,
> (b) lim_{x->c} f(x) exists, and
> (c) lim_{x->c} f(x) = f(c).

A function that is not continuous at x = c is discontinuous at that point.