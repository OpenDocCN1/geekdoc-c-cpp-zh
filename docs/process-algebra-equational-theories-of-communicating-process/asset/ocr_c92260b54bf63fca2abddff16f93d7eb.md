Consider a pair of serial switches controlling a lamp. Each switch has just one action, switch, and the parallel composition of the two switches should show the signal on only when the lamp is on. Give a specification for this system.

Recall Exercise 8.8.7. In this exercise, consider two processes doing a random walk on a three by three grid. Each process has actions begin, north, south, west, east, end. The processes start in the lower left and upper right corners, respectively. The processes may not occupy the same square. Specify these two processes. What are the possible states after two moves?

Consider a simple sequential programming language. Can state operators be used to give a semantics of this programming language?

As an illustration of the defining power of state operators, consider the following guarded finite recursive specification of the queue over BSP(A) extended with state operators. Only an empty signal is used. The state space is S = D ∪ {0, ⊥}, with D a set of data items. The action and effect functions are trivial except in the following cases, with d, e ∈ D:

```
effect(out, 0) = ⊥;
action(out, d) = old, effect(out, d) = 1;
action(old, e) = o!e, effect(o!e, d) = d.
```

Now define the process Queue4 as follows:

```
Queue4 = λ0(X),
X = empty :→ 1 + Σ d∈D i?d.λd(X) + out.X.
```

Define the sig function explicitly. Prove that Queue4, after signal hiding (see Table 10.14), is equal to process Queue1 of Section 7.7.

# 10.6 Choice quantification

The previous sections introduced the data type of the Booleans in a process-algebraic setting, ultimately leading to signals and the ability to reason about process states in an equational setting. This section adds a second data type. For simplicity, a single, well-known, data type is selected, the data type of the natural numbers. It is stressed, however, that also other data types could be used, including user-defined ones.

Notation 10.6.1 (Naturals) Recall the algebra of the natural numbers N = (N, +, ×, succ, 0) of Example 2.3.3 (Algebra N), that defines the following