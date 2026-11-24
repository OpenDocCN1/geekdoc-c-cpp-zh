
OPEN
\[
\frac{P \xrightarrow{\bar{a}x} P' \quad a \neq x}{(\nu x)P \xrightarrow{\bar{a}x} P'}
\]

RCOM
\[
\frac{P \xrightarrow{a(x)} P' \quad Q \xrightarrow{\bar{a}u} Q' \quad u \notin \text{fn}(P)}{P \mid Q \xrightarrow{\tau} (\nu u)(P'\{u/x\} \mid Q')}
\]

Figure 3.7 \(\pi\) calculus operational semantics rules for explicit restricted channel communication.

(3.7)       (3.6)

\[
(\nu x)(a(b).P \mid \bar{a}x.Q) \xrightarrow{\tau} (\nu x)(P\{x/b\} \mid Q)
\]

\[
a(b).P \mid (\nu x)\bar{a}x.Q \xrightarrow{\tau} (\nu x)(P\{x/b\} \mid Q) \quad \text{STRUCT (3.8)}
\]

However, for completeness, we want to make it explicit that process \((\nu x)\bar{a}x.P\) can progress by creating a new channel x and writing it over channel a to the environment. The optional additional rules in figure 3.7 make this restricted channel communication explicit.

In the OPEN rule, the new label \(\bar{a}\nu x\) denotes this operation, where \(\text{fn}(\bar{a}\nu x) = \{a\}\) and \(\text{bn}(\bar{a}\nu x) = \{x\}\).

In order to make the derivation 3.8 using OPEN, we need another operational semantics rule, similar to COM, except enabling communication of restricted channels. We call that rule RCOM and it assumes that the name of the restricted channel u does not appear free in P, otherwise these free occurrences of u would be erroneously captured in the final expression \((\nu u)(P'\{u/x\} \mid Q)\). With these new rules, the alternative derivation of 3.8 follows, assuming that \(x \notin \text{fn}(P)\):

PREFIX , \(a \neq x\)
\[
\frac{\bar{a}x.Q \xrightarrow{\bar{a}x} Q}{(\nu x)\bar{a}x.Q \xrightarrow{\bar{a}x} Q} \quad \text{OPEN}
\]

\[
a(b).P \xrightarrow{a(b)} P
\]

\[
a(b).P \mid (\nu x)\bar{a}x.Q \xrightarrow{\tau} (\nu x)(P\{x/b\} \mid Q) \quad \text{RCOM}.
\]

Notice that the additional rules OPEN and RCOM are optional, since we could make the same derivation 3.8 for communicating restricted channels only with the rules in figure 3.6. The only difference if not using the additional optional rules is that process \((\nu x)\bar{a}x.P\) could make no progress in isolation, but this is also a reasonable semantics, since it can really make progress only when combined with another process \(a(b).Q\).

## 3.3 Equivalence of Processes

We have said that \((\nu x)\bar{x}a.P\) is semantically equivalent to 0, since neither expression can make any progress based on the operational semantics presented in section 3.2. That is to say, no transition rules apply to either expression. While this is a proper intuition, and it is correct, the more general question is: When are two arbitrary processes P and Q semantically equivalent?

Informally, bisimulation is a procedure through which two process expressions are compared to determine whether they are semantically equivalent. More formally, bisimulation is a symmetric binary relation R on process expressions, such that:

```
P R Q \wedge P \xrightarrow{\alpha} P' \Rightarrow \exists Q': Q \xrightarrow{\alpha} Q' \wedge P' R Q'.
```

That is, two processes, P and Q are bisimilar if they can indefinitely mimic (or simulate) the transitions of each other.

### 3.3.1 Strong Bisimilarity

In the \(\pi\) calculus, we need to refine the notion of bisimilarity to consider \(\alpha\) labels representing input from the environment, since each process must be able to mimic the other under any possible inputs from the environment. Therefore, we define strong bisimulation as a symmetric binary relation R on process expressions, such that

```
P R Q \wedge P \xrightarrow{\alpha} P',
```

where \(\mathbf{bn}(\alpha)\) is fresh (i.e., \(\mathbf{bn}(\alpha) \cap (\mathbf{fn}(P) \cup \mathbf{fn}(Q)) = \emptyset\)), implies that:

- 1. If \(\alpha = a(x)\) then 4

```
\exists Q': Q \xrightarrow{a(x)} Q' \wedge \forall u : P'\{u/x\} R Q'\{u/x\}.
```

- 2. If \(\alpha\) is not an input then

```
\exists Q': Q \xrightarrow{\alpha} Q' \wedge P' R Q'.
```

P and Q are strongly bisimilar, written $P \sim Q$, if they are related by a strong bisimulation.

Let us illustrate this definition by using some examples:

### Example 3.1

```
P = a | \bar{b}
```

```
Q = a.\bar{b}.
```

Notice that process expression P has two possible transition paths:

```
P \xrightarrow{a} \bar{b} \xrightarrow{\bar{b}} 0
P \xrightarrow{\bar{b}} a \xrightarrow{a} 0,
```

while process expression Q has only one:

```
Q \xrightarrow{a} \bar{b} \xrightarrow{\bar{b}} 0.
```

Therefore, we say that Q cannot simulate P, in particular, it cannot simulate the transition $P \xrightarrow{\bar{b}} a$, and therefore, P and Q are not strongly bisimilar, denoted $P \not\sim Q$.

### Example 3.2

```
P = a|\bar{b}
Q = a.\bar{b} + \bar{b}.a.
```

Notice that each process expression has only two possible transition paths:

```
P \xrightarrow{a} \bar{b} \xrightarrow{\bar{b}} 0
P \xrightarrow{\bar{b}} a \xrightarrow{a} 0
```

and

```
Q \xrightarrow{a} \bar{b} \xrightarrow{\bar{b}} 0
Q \xrightarrow{\bar{b}} a \xrightarrow{a} 0.
```

Therefore, we say $P \sim Q$.

### Example 3.3

```
P = a(u)
Q = a(x).(\nu)\bar{u}u
```

The transition $P \xrightarrow{a(u)} 0$ cannot be simulated by Q because x cannot be \alpha-converted to u in Q, since u appears free in Q. Therefore, P and Q are not bisimilar, even though intuitively P and Q behave the same. Because strong bisimilarity only requires to consider transitions where bn(\alpha) is fresh, it holds that P and Q are strongly bisimilar, i.e., $P \sim Q$.

In general, if P and Q are strongly bisimilar, i.e., $P \sim Q$, we cannot conclude that P and Q are bisimilar.

### Example 3.4

P = a(x).bx

Q = a(y).by.

The process P can evolve as follows:

```
P \xrightarrow{a(x)} bx.
```

The process Q can also evolve after \(\alpha\)-conversion (a(y).by \(\equiv\) a(x).bx) by using the STRUCT rule as follows:

```
Q \xrightarrow{a(x)} bx.
```

We also have \(\forall u : \overline{b}u[x/u] \mathcal{R} \overline{b}u[x/u]\) since \(\overline{b}u \sim \overline{b}u\). So Q can simulate P.

Similarly, P can simulate Q, i.e., $P \xrightarrow{a(y)} \overline{b}y$, using \(\alpha\)-conversion, the STRUCT rule, and \(\overline{b}u \sim \overline{b}u\). Therefore, $P \sim Q$. In general, $P \equiv Q$ implies $P \sim Q$.

### Example 3.5

P_1 = a(x).P + a(x).0

P_2 = a(x).P + a(x).if x = u then P.

If we assume that $P \not\rightarrow 0$ then $P_1 \not\sim P_2$ since the transition $P_1 \xrightarrow{a(x)} 0$ cannot be simulated by P_2, $P_2 \xrightarrow{a(x)} \text{if x = u then P}$, for the substitution {u/x}.

### Example 3.6

P_1 = a(x).P + a(x).0

P_2 = a(x).P + a(x).0 + a(x).if x = u then P.

P_1 and P_2 are bisimilar since they can indefinitely mimic each other. In particular, $P_2 \xrightarrow{a(u)} \text{if u = u then P}$ can be simulated by $P_1 \xrightarrow{a(u)} P$ and $P_2 \xrightarrow{a(y)} \text{if y = u then P}$ can be simulated by $P_1 \xrightarrow{a(y)} 0$. However, if we assume that $P \not\rightarrow 0$ then $P_1 \not\sim P_2$ since the transition $P_2 \xrightarrow{a(x)} \text{if x = u then P}$ can not be simulated by P_1, for all substitutions {u/x}.

In general, if $P$ and $Q$ are bisimilar, we cannot conclude that $P$ and $Q$ are strongly bisimilar, i.e., $P \sim Q$.

### Example 3.7

$P = a | \bar{a}$
$Q_1 = a.\bar{a} + \bar{a}.a + \tau$
$Q_2 = a.\bar{a} + \bar{a}.a.$

$P \sim Q_1$ but $P \not\sim Q_2$, since the empty transition cannot be simulated by $Q_2$. However, recall from example 3.2 that $(a | \bar{b}) \sim (a.\bar{b} + \bar{b}.a)$.

In general, $\sim$ is not closed under substitutions, i.e., from $P \sim Q$ we cannot conclude $P\sigma \sim Q\sigma$.

### Example 3.8

$P = c(a).(a | \bar{b})$
$Q = c(a).(a.\bar{b} + \bar{b}.a).$

$P \not\sim Q$ since for substitution $\{b/a\}$, $(a | \bar{b}) \not\sim (a.\bar{b} + \bar{b}.a)$, i.e., $(b | \bar{b}) \not\sim (b.\bar{b} + \bar{b}.b)$.

In general, $\sim$ is not preserved by input prefix, i.e., from $P \sim Q$ we cannot conclude $a(x).P \sim a(x).Q$.

### Proposition 3.1

If $P \sim Q$ and $\sigma$ is injective, then $P\sigma \sim Q\sigma$.

### Proposition 3.2

$\sim$ is an equivalence (reflexive, symmetric, and transitive).

### Proposition 3.3

$\sim$ is preserved by all operators except the input prefix.

### 3.3.2 Congruence

Two processes $P$ and $Q$ are (strongly) *congruent*, written $P \sim Q$, if $P\sigma \sim Q\sigma$ for all substitutions $\sigma$.

### Example 3.9

$P = a | \bar{b}$
$Q = a.\bar{b} + \bar{b}.a + \text{if } a=b \text{ then } \tau.$

$P \sim Q$ since every substitution $\sigma$ (including $\{b/a\}$ and $\{a/b\}$) preserves $P\sigma \sim Q\sigma$.
