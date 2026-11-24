The Oz version of the currying combinator, which we call Curry, is to work as follows:

```
```
(Curry Plus) => PlusC.
```
```

Using the input and output types above, the type of the Curry function must be at least as general as

(Z x Z -> Z) -> (Z -> (Z -> Z)).

So the Curry function should take as input an uncurried function and return the curried version of the function. In Oz, we can write Curry as follows:

```
```
Curry = fun {$ F}
  fun {$ X}
    fun {$ Y}
      (F X Y)
    end
  end
end
```
```

# ## 2.6 \(\eta\)-Conversion

Consider the expression

\((\lambda x.(\lambda x.x^2 x) y).\)

Using \(\beta\)-reduction, we can take \(E = (\lambda x.x^2 x)\) and \(M = y\). In the reduction we replace only the one x that is free in E to get

\(\xrightarrow{\beta} (\lambda x.x^2 y).\)

We use the symbol \(\xrightarrow{\beta}\) to show that we are performing \(\beta\)-reduction on the expression. (As another example, we may write \(\lambda x.x^2 \xrightarrow{\alpha} \lambda y.y^2\), since \(\alpha\)-renaming is taking place.)

Another type of operation possible on \(\lambda\) calculus expressions is called \(\eta\)-conversion (eta-reduction when applied from left to right). We perform \(\eta\)-reduction using the rule

\(\lambda x.(E x) \xrightarrow{\eta} E.\)

\(\eta\)-reduction can only be applied if x does not appear free in E.