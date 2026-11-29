# Case E-IF: if t1 then t2 else t3 -> if t1' then t2 else t3 ->* v
t1 -> t1'

By the induction hypothesis, either t1 ->* true and t2 ->* v or t1 ->* false and t3 ->* v. Adding the initial step t1 -> t1' to the derivation of t1 ->* true or t1 ->* false yields the desired result. It is easy to check that the resulting evaluation sequences are shorter than the original.

# Case E-IF.TRUE: if true then t2 else t2 -> t2 ->* v
Immediate.

# Case E-IF.FALSE: if false then t2 else t2 -> t3 ->* v
Immediate.

# A.9 PROPOSITION: If t ->* v then t v.

Proof: By induction on the number of steps of small-step evaluation in the given derivation of t ->* v.
If t ->* v in 0 steps, then t = v and the result follows by B-VALUE. Otherwise, we proceed by case analysis on the form of t.

Case: t = if t1 then t2 else t3
By Lemma A.8, either (1) t1 ->* true and t2 ->* v or (2) t1 ->* false and t3 ->* v. The arguments in both cases are similar, so suppose we have case (1). Lemma A.8 also tells us that the evaluation sequences for t1 ->* true and t2 ->* v are shorter than the given one for t, so the induction hypothesis applies, giving us t1 v true and t2 v v. From these, we can use rule B-IFTRUE to derive t v.

The cases for the other term constructors are similar.

# 4.2.1 SOLUTION: Each time eval calls itself, it adds a try handler to the call stack. Since there is one recursive call for each step of evaluation, the stack will eventually overflow. In essence, wrapping the recursive call to eval in a try means that it is not a tail call, although it looks like one. A better (but less readable) version of eval is:

```
let rec eval t =
 let t'opt = try (eval t) with NoRuleApplies -> None in
 match t'opt with
 | Some(t') -> eval t'
 | None -> t
```

# 5.2.1 SOLUTION:

```
or = \ab. \bc. b tru c;
not = \ab. b fls tru;
```