+   • If T = T1 -> T2, then we must show R_T2 oT s for an arbitrary s in R_T1. So suppose s in R_T1. Then, by the evaluation rules for if expressions, we see that either oT s ->* v2 s or else oT s ->-* v2 s depending on whether v1 is true or false. But we know that R_T1 (v2 s) and R_T1 (v2 s) by the definition of R_T1 -> T2 and the fact that both R_T1 -> T2 v2 and R_T1 -> T2 v3. By Lemma 12.1.4, R_T1 -> T2 (oT s), as required.

Case T-TRUE: t = true T = Bool Immediate.

Case T-FALSE: t = false T = Bool Immediate.

Case T-PAIR: t = {t1, t2} |- t1 : T1 |- t2 : T2 T = T1 x T2

By the induction hypothesis, R_T1 (oT t_i) for i = 1, 2. Let v_i be the normal form of each oT t_i. Note, by Lemma 12.1.4, that R_T1 (v_i).

The evaluation rules for the first and second projections tell us that {oT1, oT2} .i ->* v_i from which we obtain, by Lemma 12.1.4, that R_T1 ({oT1, oT2} .i). The definition of R_T1 x T2 yields R_T1 x T2 ({oT1, oT2}), that is, R_T1 x T2 (oT {t1, t2}).

Case T-PROJ: t = to .1 |- t0 : T1 x T2 T = T1 Immediate from the definition of R_T1 x T2.

# 13.1.1 SOLUTION:

![](bbox=[0.43, 0.6, 0.73, 0.68])

# 13.1.2 SOLUTION:

SOLUTION: NO-calls to Lookup with any index other than the one given to update will now diverge. The point is that we need to make sure we look up the value stored in a before we overwrite it with the new function. Otherwise, when we get around to doing the lookup, we will find the new function, not the original one.

# 13.1.3 SOLUTION:

SOLUTION: Suppose the language provides a primitive free that takes a reference cell as argument and releases its storage so that (say) the very next allocation of a reference cell will obtain the same piece of memory. Then the program