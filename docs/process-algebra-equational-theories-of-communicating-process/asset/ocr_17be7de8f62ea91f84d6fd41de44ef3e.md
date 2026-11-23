# 7.6 Recursion, buffers, and bags

```
= (1 + i?0.D_{1,0} + i?1.D_{0,1}) || ((o!0)^{m+1} || (o!1)^{m+1})
+ (o!0)^{m+1} || (Bag || (o!1)^{m+1})
+ (o!1)^{m+1} || (Bag || (o!0)^{m+1})
= i?0.(D_{1,0} || (o!0)^{m+1} || (o!1)^{m+1})
+ i?1.(D_{0,1} || (o!0)^{m+1} || (o!1)^{m+1})
+ o!0.((o!0)^m || Bag || (o!1)^{m+1})
+ o!1.((o!1)^m || Bag || (o!0)^{m+1})
= i?0.D_{n+2,m+1} + i?1.D_{n+1,m+2} + o!0.D_{n,m+1} + o!1.D_{n+1,m}.
```

The above derivation show that processes $D_{n,m}$ form a solution of specification $E$. Hence, by RSP, it follows that $(BCP + FMA + E + F + RSP)(A, \theta) \models D_{n,m} = B_{n,m}$, and in particular that $(BCP + FMA + E + F + RSP)(A, \theta) \models Bag = B_{0,0}$.

The above proposition shows that there is a specification for a bag over a data set of two elements in the theory $BCP_{rec}(A, \theta)$ using just one guarded recursive equation. Such a finite guarded recursive specification does not exist in the theory $TSP_{rec}(A)$. For a proof of this fact, the interested reader is referred to (Bergstra & Klop, 1984b). Recall Definition 5.7.5 (Definability). An interesting consequence of these observations is that the parallel composition does add expressive power, even in the absence of communication. It is possible to finitely define a process that cannot be finitely defined when parallel composition is absent, not even when sequential composition is present. More precisely, when $A$ contains at least four actions, there are processes that are finitely definable over $BCP(A, \theta)$ that are not finitely definable over $TSP(A)$; the requirement on $A$ is necessary because the mentioned proof in (Bergstra & Klop, 1984b) essentially uses the fact that the specification of the bag with two data elements uses four actions.

The expressive power of finite guarded recursive specifications over the signatures of theories $BCP(A, \gamma)$ and $TSP(A)$ is probably incomparable. To show this, it remains to give a finite guarded recursive specification over the signature of $TSP(A)$ that defines a process that cannot be finitely defined over $BCP(A, \gamma)$; see Exercise 7.6.10. Note that the theories with general recursion, $BCP_{rec}(A, \gamma)$ and $TSP_{rec}(A)$, are equally expressive (as defined in Definition 5.7.2 (Expressiveness)). Already in the basic theory $BPA_{rec}(A)$, it is possible to specify all countable computable processes; this does not change with the extensions with sequential composition or parallel composition. Without recursion, $BCP(A, \gamma)$ and $TSP(A)$ are also equally expressive. Both theories extend the basic theory $BSP(A)$ and all closed $BCP(A, \gamma)$- and $TSP(A)$-terms can be rewritten to equivalent $BSP(A)$-terms, which makes these three theories equally expressive.