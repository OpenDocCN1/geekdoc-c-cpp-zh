
((App λx.x^2) 3)
=> ((λf.λx.(f x) λx.x^2) 3)
=> (λx.(λx.x^2 x) 3)
=> (λx.x^2 3)
=> 9.

The application combinator can be converted to the identity combinator by eta-reduction (see section 2.6). We will see more combinators in the following sections.

## 2.5. Currying

The currying higher-order function takes a function and returns a curried version of the function. For example, it can take as input the Plus function, which has the type

```
(Z × Z) → Z,
```

that is, Plus takes two integers (Z × Z) and returns an integer (Z).

The definition of Plus in Oz is

```
Plus = fun {$ X Y}
       X+Y
       end
```

The currying combinator would then return the curried version of Plus, which we call PlusC, with type

```
Z → (Z → Z).
```

That is, PlusC takes one integer as input and returns a function from integers to integers (Z → Z). The definition of PlusC in Oz is

```
PlusC = fun {$ X}
        fun {$ Y}
          X+Y
        end
      end
```

Notice how Plus returns a number whereas PlusC returns a function.

The Oz version of the currying combinator, which we call Curry, is to work as follows:

```
(Curry Plus) => PlusC.
```

Using the input and output types above, the type of the Curry function must be at least as general as

(Z × Z → Z) → (Z → (Z → Z)).

So the Curry function should take as input an uncurried function and return the curried version of the function. In Oz, we can write Curry as follows:

```
Curry = fun {$ F}
  fun {$ X}
    fun {$ Y}
      (F X Y)
    end
  end
end
```

## 2.6 \(\eta\)-Conversion

Consider the expression

\((\lambda x.(\lambda x.x^2 x) y).\)

Using \(\beta\)-reduction, we can take \(E = (\lambda x.x^2 x)\) and \(M = y\). In the reduction we replace only the one x that is free in E to get

\(\xrightarrow{\beta} (\lambda x.x^2 y).\)

We use the symbol \(\xrightarrow{\beta}\) to show that we are performing \(\beta\)-reduction on the expression. (As another example, we may write \(\lambda x.x^2 \xrightarrow{\alpha} \lambda y.y^2\), since \(\alpha\)-renaming is taking place.)

Another type of operation possible on \(\lambda\) calculus expressions is called \(\eta\)-conversion (eta-reduction when applied from left to right). We perform \(\eta\)-reduction using the rule

\(\lambda x.(E x) \xrightarrow{\eta} E.\)

\(\eta\)-reduction can only be applied if x does not appear free in E.

Consider the expression $\lambda x.(\lambda x.x^2 \ x)$. We can perform $\eta$-reduction to obtain

$\lambda x.(\lambda x.x^2 \ x) \xrightarrow{\eta} \lambda x.x^2$.

We can also apply $\eta$-reduction to subexpressions; i.e., starting with the same expression as before, $(\lambda x.(\lambda x.x^2 \ x) \ y)$, we can perform $\eta$-reduction to obtain

$(\lambda x.(\lambda x.x^2 \ x) \ y) \xrightarrow{\eta} (\lambda x.x^2 \ y)$,

which gives the same result as $\beta$-reduction.

$\eta$-reduction can be considered a program optimization. For example, consider the following Oz definitions:

```
Increment = fun {$ X} X+1 end
```

```
Inc = fun {$ X} (Increment X) end
```

Using $\eta$-reduction, we could statically reduce `(Inc Y)` to `(Increment Y)` avoiding one extra function call (or $\beta$ reduction step) at run-time. This compiler optimization is also called _inlining_.

In $\lambda$ calculus terms, where $i$ corresponds to `Increment`, we are performing the following reduction:

$(\lambda x.(i \ x) \ y) \xrightarrow{\eta} (i \ y)$.

Notice that in this example, we could also have applied $\beta$-reduction, to get to the same expression:

$(\lambda x.(i \ x) \ y) \xrightarrow{\beta} (i \ y)$.

Now consider:

```
IncTwice = fun {$ X} (Inc (Inc X)) end
```

Compiler inlining can convert a call `(IncTwice Y)` to `(Inc (Inc Y))` and then to `(Increment (Increment Y))`, avoiding three extra function calls at run-time.

In $\lambda$ calculus terms, we would write:

$(\lambda x.(\lambda x.(i x) (\lambda x.(i x) x)) \ y) \xrightarrow{\eta} \xrightarrow{\eta} \xrightarrow{\beta} (i (i y))$.

In this case, we must perform at least one $\beta$-reduction step, since the expression $(\lambda x.(i \ (i \ x)) \ y)$ has no $\eta$-redex. This example illustrates that the function inlining compiler optimization is more generally a static application of $\beta$-reduction.

However, there are also expressions without a β-redex that can be η-reduced. An example follows:

```
λx.(i x) η→ i.
```

A compiler optimization strictly corresponding to η-reduction is able to convert a more complex function into a simpler one, without the function necessarily being applied. In Oz terms, the compiler could generate code for:

```
Inc = Increment,
```

whether the function Inc is directly applied to an argument in the body of the program.

η-conversion can also affect termination of expressions in applicative order expression evaluation. For example, the Y recursion combinator has a terminating applicative order form that can be derived from the normal order combinator form (see section 2.8) by using η-expansion, i.e., η-conversion from right to left.

## 2.7 Sequencing Combinator

The normal order sequencing combinator is:

```
Seq = λx.λy.(λz. z y) x,
```

where z is chosen so that it does not appear free in y.

This combinator guarantees that x is evaluated before y, which is important in programs with side-effects. Assuming we had a “display” function sending output to the console, an example is

```
((Seq (display “hello”)) (display “world”)).
```

The combinator would not work in applicative order (call by value) evaluation because evaluating the display functions before getting them passed to the Seq function would defeat the purpose of the combinator: to sequence execution. In particular, if the arguments are evaluated right to left, execution would not be as expected.

The applicative-order sequencing combinator can be written as follows:

```
ASeq = λx.λy.(y x),
```

where y is a lambda abstraction that wraps the original last expression to evaluate.

The same example above would be written as follows:

```
((ASeq (display “hello”)) λx.(display “world”)),
```

with x fresh, that is, not appearing free in the second expression.

This strategy of *wrapping* a \(\lambda\) calculus expression to make it a value and delay its evaluation is very useful. It enables the expression to simulate *call by name* parameter passing in languages using *call by value*. The process of wrapping is also called *freezing* an expression, and the resulting frozen expression is called a *thunk*. Evaluating a thunk to get back the original expression is also called *thawing*.

## 2.8 Recursion Combinator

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
