and quite a few problems are such that there may be many local minima and possibly even more than one global minimum. That is, the global minimum may occur at more than one set of parameters x and may occur on a line or surface.

# 1.2 Why the general problem is generally uninteresting

While there do exist methods for tackling the general optimization problem, almost all the “real” work of optimization in problems related to statistics and modeling tends to be done by more specialized methods that work on problems that are restricted in some ways by the nature of the objective or the constraints (or lack thereof). Indeed, for a number of particular problems, there are very specialized packages expressly designed to solve them. Unfortunately, the user often has to work quite hard to decide if his or her problem actually matches the design considerations of the specialized package. Seemingly small changes – for example, a condition that parameters must be positive – can render the specialized package useless. On the other hand, a very general tool may be quite tedious for the user to apply easily, because objective functions and constraints may require a very large amount of program code in some cases.

In the real world, the objective function f() and the constraints c are not only functions of x but also depend on data; in fact, they may depend on vast arrays of data, particularly in statistical problems involving large systems.

To illustrate, consider the following examples, which, while “small,” illustrate some of the issues we will encounter.

# Cobb–Douglas example

The Cobb–Douglas production function (Nash and Walker-Smith, 1987, p. 375) predicts the quantity of production prodn of a commodity as a function of the inputs of kapital (it appears traditional to use a K for this variable) and labour used, namely,

```
prodn = b1 * kapital^b2 * labour^b3 (1.1)
```

A traditional approach to this problem is to take logarithms to get

```
log(prodn) = log(b1) + b2 * log(kapital) + b3 * log(labour) (1.2)
```

However, the two forms imply very different ways in which errors are assumed to exist between the model and real-world data. Let us assume (almost certainly dangerously) that data for kapital and labour are known precisely, but there may be errors in the data for prodn. Let us use the name Dprodn. In particular, if we use additive errors of the form

```
errors = data - model (1.3)
```

then we have

```
log(Dprodn) = log(b1) + b2 * log(kapital) + b3 * log(labour) + errorsL (1.4)
```