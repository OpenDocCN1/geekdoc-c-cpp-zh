# Induction on the length of transition sequences

We use this technique for a small-step semantics, if we want to prove a claim of the form ‘For all transition sequences $P$ holds’. This, too, is an induction in the normal sense, in that we show the claim ‘For all $k$ it is the case that $P$ holds for every transition sequence of length $k$’ by induction on $k$.

**Problem 4.16** Prove the remaining cases of Theorem 4.13.

**A moment's thought 4.17** Why is induction on the length of transition sequences not a very useful proof technique for properties of a big-step semantics?

**Problem 4.18** Prove, using a suitable proof technique, that the big-step semantics of statements is *deterministic*, that is, that for any statement $S$ and state $s$ we have that if $\langle S, s \rangle s'$ and $\langle S, s \rangle s''$ then $s' = s''$. (You may assume that the big-step semantics of arithmetic and Boolean expressions are deterministic.)

**Problem 4.19** Describe what it means for a *small-step semantics* to be deterministic. Then prove, using a suitable proof technique, that the small-step semantics of statements is deterministic.

The equivalence results that we have shown in this chapter are reassuring: our big-step semantics and our small-step semantics are in agreement in a very precise sense. This allows us to choose freely between the two semantics whenever we want to reason about **Bims**. However, one must not forget that these are results that are particular to the semantics presented in this chapter. We are not dealing with a result that states that every big-step semantics will be equivalent to every small-step semantics for the same language. Such a result cannot be true.

**Problem 4.20** Define a ‘pathological’ big-step semantics for **Bims** with the property that it is not equivalent to the small-step semantics for **Bims** presented in this chapter.

Rather, our result should be thought of as a goal that has been reached: we have given two descriptions of the behaviour of **Bims** statements which agree in a well-defined sense. In general, this is a reasonable requirement of a language-design effort.