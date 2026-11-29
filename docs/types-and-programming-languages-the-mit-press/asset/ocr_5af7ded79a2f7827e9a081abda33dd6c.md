evaluates to 0 because λx.error is a syntactic value and the error in its body is never evaluated, while its erasure

```
let f = error in 0;
```

raises an exception when evaluated.4 What this shows is that type abstractions do play a significant semantic role, since they stop evaluation under a call-by-value evaluation strategy and hence can postpone or prevent the evaluation of side-effecting primitives.

We can repair this discrepancy by introducing a new form of erasure appropriate for call-by-value evaluation, in which we erase a type abstraction to a term-abstraction

erase_v(x) = x
erase_v(λx:T1.t2) = λx. erase_v(t2)
erase_v(t1 t2) = erase_v(t1) erase_v(t2)
erase_v(λX.t2) = _ _. erase_v(t2)
erase_v(t1 [T2]) = erase_v(t1) dummyv

where dummyv is some arbitrary untyped value, such as unit.5 The appropriateness of this new erasure function is expressed by the observation that it "commutes" with untyped evaluation, in the sense that erasure and evaluation can be performed in either order:

# 23.7.2 THEOREM: If erase_v(t) = u, then either (1) both t and u are normal forms according to their respective evaluation relations, or (2) t → t' and u → u', with erase_v(t') = u'.

# 23.8 Fragments of System F

The elegance and power of System F have earned it a central role in theoretical studies of polymorphism. For language design, however, the loss of type

4. This is related to the problem we saw with the unsound combination of references and ML-style let-polymorphism in §22.7. The generalization of the let-body in that example corresponds to the explicit type abstraction here.

23.7.1 EXERCISE (**): Translate the unsound example on page 335 into System F extended with references (Figure 13-1).

5. In contrast, the value restriction that we imposed in order to recover soundness of ML-style type reconstruction in the presence of side effects in §22.7 does erase type-abstractions—generalizing a type variable is essentially the opposite of erasing a type abstraction—but ensures soundness by permitting such generalizations only when the inferred type abstraction would occur immediately adjacent to a term abstraction or other syntactic value-constructor, since these also stop evaluation.