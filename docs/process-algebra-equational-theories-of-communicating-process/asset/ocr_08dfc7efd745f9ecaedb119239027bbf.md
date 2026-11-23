expresses the assumption that \(\tau\)-prefix iteration behaves fairly and divergence does not occur. It is therefore interesting to consider fairness in the current context with general recursion. Consider the following example.

# Example 8.8.11 (Tossing a coin)

Suppose a statistician carries out an experiment: he tosses a coin until head comes up. Assuming that the probability of tossing heads is between 0 and 1 (so, not equal to 0 or to 1), this process can be described by the following recursive equation.

```
S = toss(\(\tau\).tail.S + \(\tau\).head.1).
```

In this specification, a non-deterministic choice is used to indicate that the choice cannot be influenced by another process (for instance, by blocking one alternative, or only offering a synchronization with one alternative). It is unclear at what point the outcome is determined: presumably after the moment the coin is thrown into the air, but before the moment the outcome is observed. The moment of choice itself cannot be observed, and this is why silent steps are used. In Section 11.2, a theory with probabilities is discussed that allows for a better description of examples in which probabilities play a role.

Assume now that the experiment is carried out in a closed room. Standing outside, an observer cannot observe anything occurring. However, if head comes up, the statistician yells: 'Head!', which means that the outside observer can 'observe' the head action, whereas actions from \(I = \{toss, tail\}\) are still hidden from the observer. Thus, the observer observes the process \(\tau_I(S)\). Because the coin is fair, after a number of tails (zero or more), head will come up. So, following this intuition, one would expect the following equality:

```
\(\tau_I(S) = \tau.head.1\),
```

saying that after some internal activity head is observed. Figure 8.11 shows that the transition system associated with \(S\) where all actions from \(I\) are replaced by the silent step and the transition system associated with \(\tau.head.1\) are indeed rooted branching bisimilar.

The question now arises whether the expected equality can also be derived from the axioms of the equational theories considered so far. The Fair-Iteration Axiom of the previous section only considers a \(\tau\)-loop consisting of a single \(\tau\) action, and not a cycle consisting of more than one \(\tau\)-step. This axiom cannot be applied to prove the above equality. In fact, none of the axioms considered so far allows the derivation of the equality. Still, it is preferable to be able to derive this identity equationally.

The Fair-Iteration Axiom can be rephrased in a setting with recursion in the form of the following conditional axiom (see also Section 5.3). The axiom is