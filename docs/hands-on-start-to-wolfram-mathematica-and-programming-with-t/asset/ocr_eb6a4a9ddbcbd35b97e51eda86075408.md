The commands **FullForm** and **TreeForm** can be used to see how Mathematica symbolically represents expressions. **FullForm** prints the result as a linearly formatted command, while **TreeForm** gives a graphical view of the underlying symbolic representation.

```
FullForm[a b + c d]
Plus[Times[a, b], Times[c, d]]
```

```
TreeForm[a b + c d]
```

![](bbox=[0.185, 0.305, 0.6, 0.555])

Mousing over **Times** or **Plus** in the **TreeForm** output shows the specific calculation at that step. Although the **Times** and **Plus** commands are not very commonly used as input, that is how mathematical operations are internally represented, following a language design principle that every expression in the Wolfram Language can be represented symbolically.

In this particular case, retracing Mathematica's symbolic representation of the expression is fairly straightforward, but **TreeForm** can be useful for examining involved expressions. Generally, if you wrap one function around another, Mathematica will perform the innermost calculation first, then work outward. In the preceding case, **Plus** is calculated first for **b** and **c**, with **Times** being calculated second.

**FullForm** and **TreeForm** both show alternate forms of output for calculations. **TraditionalForm** is another alternate form of output and is used more often than **FullForm** or **TreeForm**. **TraditionalForm** is a function that can be wrapped around an expression to create output that is more in line with the typesetting and formatting found in a typical math or science textbook. Later chapters will discuss the benefits of using **TraditionalForm**.