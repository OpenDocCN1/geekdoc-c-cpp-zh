Therefore, ensuring that x (bound in a(x)) does not appear free in Q is critical to the correctness of the substitution (P | Q){u/x}.

The RES rule specifies the behavior of processes that create a new channel x, namely (vx)P. The RES rule allows internal progress within P, as long as the communication with the environment does not have anything to do with the restricted channel x. If the label τ is τ, then there is no interaction with the environment, and RES applies trivially:

```
a(b).P --a^(b)--> P      āc.Q --āc--> Q
PREFIX                   PREFIX
---------------------------------------- COM
a(b).P | āc.Q --τ--> P{c/b} | Q
---------------------------------------- RES.
(vx)(a(b).P | āc.Q) --τ--> (vx)(P{c/b} | Q)   (3.6)
```

Notice in the former example that any of a, b, and c could have been x; and the RES rule would still apply.

The two less clear cases are when α is a(b) or āb, namely, how should processes (vx)a(b).P and (vx)āb.P evolve?

According to the RES rule, the only way that these processes can evolve is if x ≠ a and x ≠ b. When a = x, we have the expressions (vx)x(b).P and (vx)x̄b.P, which should be semantically equivalent to 0, since we are trying to communicate over a channel name that is private. Therefore, by construction no rule should apply. When b = x, we have the expressions (vx)a(x).P and (vx)āx.P. We do not want to allow

```
(vx)a(x).P --a^(x)--> (vx)P,
```

since the input a(x) from the environment allows for any arbitrary name to be input over channel a. However, if x itself is sent over channel a, any free occurrences of x in P will become erroneously captured by the (vx) using this transition.

Finally, we have the expression (vx)āx.P. In this case, we want the semantics to capture the intuitive notion that the expression

```
a(b).P | (vx)āx.Q
```

can evolve as

```
(vx)(P{x/b} | Q),
```

assuming that x ∉ fn(P) ∪ {a}. The PREFIX, COM, RES and STRUCT rules could be used to make this derivation as follows:

```
x ∉ fn(P) ∪ {a}
---------------------------------
a(b).P | (vx)āx.Q ≡ (vx)(a(b).P | āx.Q)   (3.7)
```