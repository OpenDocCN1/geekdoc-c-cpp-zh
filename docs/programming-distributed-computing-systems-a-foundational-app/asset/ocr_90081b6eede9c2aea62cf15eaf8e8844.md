This strategy of *wrapping* a \(\lambda\) calculus expression to make it a value and delay its evaluation is very useful. It enables the expression to simulate *call by name* parameter passing in languages using *call by value*. The process of wrapping is also called *freezing* an expression, and the resulting frozen expression is called a *thunk*. Evaluating a thunk to get back the original expression is also called *thawing*.

# 2.8 Recursion Combinator

The *recursion* combinator allows defining recursive computations in the \(\lambda\) calculus. For example, suppose we want to implement a recursive version of the factorial function:

```
f(n) = n! = \begin{cases} 1 & \text{if } n = 0 \\ n(n - 1)! & \text{if } n > 0. \end{cases}
```

We could start by attempting to write the recursive function f in the \(\lambda\) calculus (assuming it has been extended with conditionals, and numbers) as follows:⁴

```
f = \lambda n.if (= n 0) 1 (* n f (- n 1))).
```

The problem is that this function definition uses a free variable f, which is the very factorial function that we are trying to define. To avoid this circular definition, we can extend the definition with another functional abstraction (lambda expression) to take the factorial function itself as follows:

```
f' = \lambda f.\lambda n.if (= n 0) 1 (* n f (- n 1))).
```

Before we can input an integer to the function, we must input a function to satisfy f so that the returned function computes the desired factorial value. Let us call this function X. Notice the function X must behave just like f, i.e., X = f. The function f' will return the proper recursive function f with the type Z -> Z, but only when supplied with the correct function X. We can write the type of f' as

```
f' : (Z -> Z) -> (Z -> Z).
```

What we need is a function X that, when we apply f' to it, it returns the correct recursive factorial function f, that is,

```
(f' X) = \lambda n.(if (= n 0) 1 (* n (X (- n 1)))) = X,
```

and so we need to solve the fixed point X of the function f', i.e., the solution to the equation (f' X) = X.