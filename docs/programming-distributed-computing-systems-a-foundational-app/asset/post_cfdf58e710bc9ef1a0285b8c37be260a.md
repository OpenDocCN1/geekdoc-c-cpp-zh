
The actor $a$'s new state becomes $b(v)$, that is, its behavior $b$ is applied to the incoming message value $v$. Notice that the reduction context $\mathbf{R}$ is discarded.$^4$

## 4.2.4 Fairness

### Computation Sequences and Paths

If $\kappa$ is a configuration, then the *computation tree* $\tau(\kappa)$ is the set of all finite sequences of labeled transitions $[\kappa_i \xrightarrow{l} \kappa_{i+1} \mid i < n]$ for some $n \in \mathcal{N}$, with $\kappa = \kappa_0$. Such sequences are called *computation sequences*. These sequences are partially ordered by the initial segment relation. A *computation path* from $\kappa$ is a maximal linearly ordered set of computation sequences in the computation tree, $\tau(\kappa)$. We denote a computation path by its maximal sequence. $\tau^\infty(\kappa)$ denotes the set of all (possibly infinite) paths from $\kappa$.

### Fair Computation Paths

Not all computation paths are admissible. Unfair computation paths, where enabled transitions never happen, are ruled out. A transition labeled $l$ is *enabled* in a configuration $\kappa$, if and only if there is a configuration $\kappa'$ such that $\kappa \xrightarrow{l} \kappa'$.

A path $\pi = [\kappa_i \xrightarrow{l_i} \kappa_{i+1} \mid i < \infty]$ in the computation tree $\tau^\infty(\kappa)$ is *fair* if each enabled transition eventually happens or becomes permanently disabled. A transition with label of the form [rcv : $a$, $v$] becomes permanently disabled if the actor $a$ starts processing another message and never again becomes ready to accept a new message. For a configuration $\kappa$ we define $\mathcal{F}(\kappa)$ to be the subset of paths in $\tau^\infty(\kappa)$ that are fair. Notice that finite computation paths are fair by maximality, since all enabled transitions must have happened.

Since transition labels have sufficient information to determine computation paths, we can refer to a computation path $[\kappa_i \xrightarrow{l} \kappa_{i+1} \mid i < \infty]$ as $\pi = \kappa_i l_i l_{i+1} \dots$, where $\kappa_j \xrightarrow{l_j} \kappa_{j+1}$, for $j \ge i$.

## 4.3 Equivalence of Actor Programs

Programs (expressions) are considered to be *equivalent* if they behave the same when placed in any observing context.

In deterministic functional languages, such as the call-by-value $\lambda$ calculus, an observing context is a complete program with a hole, such that all the free variables in the expressions being observed are captured when the expressions are placed in the hole. “Behave the same” typically means that both converge or both diverge. In actor expressions, we define _observing configurations_ as “observing contexts,” and three different notions of “behave the same” to account for nondeterministic computation.

### 4.3.1 Events, Observing Configurations, and Observations

An _observing configuration_ is a configuration that contains an actor state with a hole. Instead of termination as the criterion for similar behavior, we introduce an observer primitive, `event`, and observe whether in a given computation `event` is executed.

We extend the operational semantics by adding the following rule:

```
\(\alpha_i | \mathsf{R} \gg \mathsf{event}() \gg \mathsf{I}_d \| \mu \Rightarrow^{\mathsf{ev}} \alpha_i | \mathsf{R} \gg \mathsf{nil} \gg \mathsf{I}_d \| \mu\)
```

The _observing configurations_ are configurations over the extended language of the form \(\alpha_i | \mathsf{C}[\mathsf{I}_d] \| \mu\), where C is a hole-containing expression or _context_. See figure 4.7 for the syntax of contexts. We assume that the context C has exactly one hole. We use $\mathcal{O}$ to denote the set of observing configurations, and let O range over $\mathcal{O}$. For a given expression e, the observing configurations for e are those \(\mathsf{O} \in \mathcal{O}\) such that filling the hole in O with e results in a valid configuration. That is, any free variables in e must refer to actor names in the configuration: \(\mathsf{fv}(e) \subseteq \mathsf{dom}(\mu) \cup \{a\}\).

Since the actor language is nondeterministic, we distinguish between three different possible scenarios:

- `event` occurs in *all* possible computation paths, or
- `event` occurs in *some* computation paths, but not others, or
- `event` occurs in *no* computation paths.

| C ::= | Contexts |
|---|---|
| [] | Hole |
| A, N, X | Value |
| pr(C, C) | Pair constructor |
| \(\lambda X.C\) | Functional abstraction |
| C(C) | Function application |
| F(C, ..., C) | Primitive function application |
| br(C, C) | Conditional execution |
| letrec X = C in C | Recursive definition |
| send(C, C) | Message send |
| new(C) | Actor creation |
| ready(C) | Behavior change |
| event() | Observation event |

Figure 4.7 Contexts (expressions with holes) syntax.

We define the observation of a computation path, obs(pi), as successful if event is observed in that computation path. We then define the observation of a configuration, Obs(kappa), as a function of the observations of all its fair computation paths.

Let kappa be a configuration of the extended language, and let pi = [k_i -> ... | i < infinity] be a fair path, i.e., pi in F(kappa). Then, we define:

```
obs(pi) = {
  s if (exists infinity)(li = [ev : _])
  f otherwise
}
```

```
Obs(kappa) = {
  s if (forall pi in F(kappa))(obs(pi) = s)
  f if (forall pi in F(kappa))(obs(pi) = f)
  sf otherwise
}
```

Consider, for example, the following actor expressions and observing context:

```
e1 = send(a, 1)
e2 = send(a, 2)
e3 = seq(send(a, 1), send(a, 2))
e4 = seq(send(a, 2), send(a, 1))
O = theta, [ready(lambda n. if (n = 1, event(), ready(sink)))_a, []_a] ||' = empty
```

In the case of k1 = O -> e1 -> e4, we observe the computation path

```
pi1 = k1:[snd : a'], [rcv : a, 1], [fun : a], ..., [fun : a], [ev : a],
```

so we say that obs(pi1) = s. There are no more computation paths in the computation tree of k1, i.e., F(k1) = {pi1}, because it is a deterministic computation. So we can conclude that Obs(k1) = s.

In the case of k2 = O -> e2 -> e4, we observe the computation path

```
pi2 = k2:[snd : a'], [rcv : a, 2], [fun : a], ..., [fun : a],
```

in which event never happens, so we say that obs(pi2) = f. There are no more computation paths in the computation tree of k2, i.e., F(k2) = {pi2}, because it is a deterministic computation. So we can conclude that Obs(k2) = f.

In the cases of k3 = O -> e3 -> e4 and k4 = O -> e4 -> e3, there are computation paths that are successful and computation paths that fail to observe the event. For example, take a computation sequence that focuses on actor a' until there are no more enabled transitions on that actor. The ending configuration for both k3 and k4 would be

```
theta, [ready(lambda n. if (n = 1, event(), ready(sink)))_a, [n1]_a] ||' = {(a <- 1), (a <- 2)}.
```

| ≡₁ | s | sf | f |
|---|---|---|---|
| s | ✓ | × | × |
| sf | ✓ | ✓ | × |
| f | × | × | ✓ |

| ≡₂ | s | sf | f |
|---|---|---|---|
| s | ✓ | × | × |
| sf | ✓ | ✓ | × |
| f | × | ✓ | ✓ |

| ≡₃ | s | sf | f |
|---|---|---|---|
| s | ✓ | ✓ | × |
| sf | ✓ | ✓ | × |
| f | × | × | ✓ |

Figure 4.8 Testing (≡₁), must (≡₂), and may (≡₃) equivalences. Rows denote Obs(O(e₁)), while columns denote Obs(O(e₂)) for all observing contexts O ∈ O. A check mark (√) denotes e₁ ≡ e₂.

In this configuration there are two enabled transitions. The path that continues with the transition labeled [rcv : a, 1], similarly to τ₁, will be successful, while the path that continues with the transition labeled [rcv : a, 2], similarly to τ₂, will fail. So, we say Obs(κ₃) = Obs(κ₄) = sf.

Notice that the requirement of fairness on admissible paths is critical, since otherwise we could create an observing configuration with a ticker actor, in which actors a and d' would never make progress, and therefore we would fail to observe the event in all computation paths.

## 4.3.2 Testing, Must, and May Equivalences

The natural equivalence is when equal observations are made in all observing contexts. However, (weaker) equivalences arise if sf observations are considered as good as s observations, or if sf observations are considered as bad as f observations. See figure 4.8 for a diagrammatic representation of these equivalences.

### Definition 4.1 Testing Equivalence (or Convex, or Plotkin, or Egli-Milner)

e₁ ≡₁ e₂ if and only if Obs(O[e₁]) = Obs(O[e₂]) for all observing contexts O ∈ O.

### Definition 4.2 Must Equivalence (or Upper, or Smyth)

e₁ ≡₂ e₂ if and only if Obs(O[e₁]) = s ⇔ Obs(O[e₂]) = s for all observing contexts O ∈ O.

### Definition 4.3 May Equivalence (or Lower, or Hoare)

e₁ ≡₃ e₂ if and only if Obs(O[e₁]) = f ⇔ Obs(O[e₂]) = f for all observing contexts O ∈ O.

## 4.3.3 Equivalence Properties and Congruence

### Congruence

By construction, testing, must, and may equivalence relations are congruences:

e₁ ≡ⱼ e₂ ⇒ C ▶ e₁ ≪ⱼ C ▶ e₂ ◄ for j ∈ {1, 2, 3}.
