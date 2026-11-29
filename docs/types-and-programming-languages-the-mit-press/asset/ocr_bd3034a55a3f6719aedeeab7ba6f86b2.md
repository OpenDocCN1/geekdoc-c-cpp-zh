11.4.1 SOLUTION: The first part is easy; if we desugar ascription using the rule t as T = (Λx:T. x) t x then it is straightforward to check that both the typing and the evaluation rules for ascription can be derived directly from the rules for abstraction and application. If we change the evaluation rule for ascription to an eager version, then we need a more refined desugaring that delays evaluation of t until after the ascription has been thrown away. For example, we can use this one:

```
t as T def = (Λx:Unit→T. x unit) (Λy:Unit. t) where y is fresh.
```

Of course, the choice of Unit here is inessential: any type would do. The subtlety here is that this desugaring, though intuitively correct, does not give us exactly the properties of Theorem 11.3.1. The reason is that a desugared ascription takes two steps of evaluation to disappear, while the high-level rule E-Ascribe works in a single step. However, this should not surprise us: we can think of this desugaring as a simple form of compilation, and observe that the compiled forms of nearly every high-level construct require multiple steps of evaluation in the target language for each atomic reduction in the source language. What we should do, then, is weaken the requirements of 11.3.1 to demand only that each high-level evaluation step should be matched by some sequence of low-level steps:

```
if t — e' t', then e' —i e' t'.
```

A final subtlety is that the other direction—i.e., the fact that reductions of a desugared term can always be “mapped back” to reductions of the original term—requires a little care to state precisely, since the elimination of a desugared ascription takes two steps, and after the first step the low-level term does not correspond to the desugaring of either the original term with a high-level ascription or the term in which it has been eliminated. What is true, though, is that the first reduction of a desugared term can always be “completed” by taking it one more step to reach the desugaring of another high-level term. Formally, if e(t) —i s, then s —i e(t'), with t — E t'.

# 11.5.1 SOLUTION: Here is what you need to add:

```
let rec eval1 ctx t = match t with
  ...
  | TmLet(fi,x,v1,t2) when isval ctx v1 ->
      tmSubstTop v1 t2
  | TmLet(fi,x,t1,t2) ->
      let t1' = eval1 ctx t1 in
      TmLet(fi, x, t1', t2)
  ...
```