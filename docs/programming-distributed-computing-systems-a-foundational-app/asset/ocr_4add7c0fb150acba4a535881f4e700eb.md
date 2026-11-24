How do we get from the normal order evaluation recursion combinator to the applicative order evaluation recursion combinator? We use \(\eta\)-expansion (see section 2.6). This is an example where \(\eta\)-conversion can have an impact on the termination of an expression in applicative order evaluation.

To sum up, we can write the factorial function in the \(\lambda\) calculus, as follows:

```
(Y \(\lambda f.\lambda n.\)(if (= n 0)
1
(* n (f (- n 1))))).
```

# ## 2.9 Higher-Order Programming

Most imperative programming languages, for example, Java and C++, do not allow us to treat functions or procedures as first-class entities, for example, we cannot create and return a new function that did not exist before. A function that can deal only with primitive types (i.e., not other functions) is called a *first-order function*. For example, `Increment`, whose type is Z \(\rightarrow\) Z, can only take integer values and return integer values. Programming only with first-order functions is called *first-order programming*.

If a function can take another function as an argument, or if it returns a function, it is called a *higher-order function*.

For example, the `Curry` combinator, whose type is:

```
`Curry : (Z X Z -> Z) -> (Z -> (Z -> Z)),`
```

is a higher-order (third order) function. It takes a function of type Z X Z \(\rightarrow\) Z and returns a function of type Z \(\rightarrow\) (Z \(\rightarrow\) Z). That is, `Curry` takes a first-order function and returns a second-order function. The ability to view *functions* as data is called *higher-order programming*.$^3$

# ## 2.9.1 Currying as a Higher-Order Function

Higher-order Programming is a very powerful technique, as shown in the following Oz example. Consider an exponential function, `Exp`, as follows:

```
Exp = fun {$ B N}
    if N=0 then
        1
    else
        B * {Exp B N-1}
    end
end.
```

And recall the Curry combinator in Oz: