[PLUSBSS]
a1 -> v1   a2 -> v2
-------------------
   a1 + a2 -> v       where v = v1 + v2

[MINUSBSS]
a1 -> v1   a2 -> v2
-------------------
   a1 - a2 -> v       where v = v1 - v2

[MULTBSS]
a1 -> v1   a2 -> v2
-------------------
   a1 * a2 -> v       where v = v1 * v2

[PARENTBSS]
     a1 -> v1
-------------
   (a1) -> v1

[NUMBSS]
     n -> v if N[n] = v

# Table 3.2 Big-step transition rules for Aexp

possible to prove the claim $a \to v$ by starting from the axioms and using the transition rules until we reach the conclusion $a \to v$.

# *Defining a structural operational semantics*

We now have a big-step semantics of **Aexp** given by the transition system $(\Gamma, \to, T)$ where the set of configurations $\Gamma = \mathbf{Aexp} \cup \mathbb{Z}$, where the transition relation $\to$ is defined by the rules of Table 3.2 and the set of terminal configurations is $T = \mathbb{Z}$.

This is our first example of a structural operational semantics, and all the examples that we give later on will follow the same pattern. A structural operational semantics assumes that we have given an abstract syntax and then defines a transition system $(\Gamma, \to, T)$ as follows.

+   - First, determine the format that transitions are supposed to have. All transitions in our transition system must adhere to this format.
+   - Next, we define the set $\Gamma$ of configurations and define the subset $T \subseteq \Gamma$ of terminal configurations.
+   - Finally, we define the transition relation $\to$ by a set of transition rules. A transition exists if and only if it can be proved from the axioms using the transition rules.

Note that our transition rules in Table 3.2 are syntax-directed in the sense that for every formation rule in our syntactic category we have a number of transition rules for it. We always make this requirement.