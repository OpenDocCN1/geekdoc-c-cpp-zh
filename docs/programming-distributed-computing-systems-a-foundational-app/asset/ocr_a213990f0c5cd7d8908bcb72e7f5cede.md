join calculus combines the restriction, reception, and replication operators found in the $\pi$ calculus into a single (joint) receptor definition. Its semantics enables the atomic replacement of a multiset of *molecules* in a higher-order solution by another multiset of *molecules*. The join calculus, like the $\pi$ calculus, and unlike the actor model of computation, does not enforce fair execution paths, which limits reasoning about composability, in particular, considering *must*-equivalences, as opposed to *may*-equivalences.

Chapter 5 followed the join calculus syntax, semantics, and several examples from the presentation by Fournet and Gonthier (1996). Fournet and Gonthier further present a full abstract encoding of the full join calculus presented in section 5.1 into the core join calculus presented in section 5.3.1, thereby proving that these two models have the same expressive power up to observational equivalence. They further present fully abstract encodings between the summation-free asynchronous $\pi$ calculus and the join calculus, proving these calculi have the same expressive power, up to their weak output-only barbed congruences.

Chapter 10 will consider programming using join patterns in JoCaml, a programming language following the concurrency model of the join calculus.

# 5.6 Exercises

+   1. Compute the sets of received, defined, free, and bound variables in the join calculus expression 5.3.
+   2. Compute the sets of received, defined, free, and bound variables in the join calculus expression 5.6.
+   3. Using the operational semantics, reduce the following join calculus expression:
+      `def a () >> b () /\ b () >> a () in a ().`
+   4. Consider the join calculus expression 5.2, where we apply the substitution $\sigma_j = \{x/x\}$ to *heat* the defining molecule in the previous expression, since variable $x$ appears free in the multiset of rules $\mathcal{R}$. What happens if we use the empty substitution instead? Continue the join calculus reduction using the empty substitution and discuss what is wrong about it.
+   5. What is the difference between the following two join calculus expressions:
+      (a) `def s () >> P /\ s () >> Q in s ().`
+      (b) `def s () >> P in def s () >> Q in s ().`