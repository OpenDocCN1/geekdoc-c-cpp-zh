
- (v) θ(x + y)∂x = θ(x + y).
Proof: See exercises.

## Proposition 11.1.2 (Closed-term identities)
The following two identities are derivable from BSPθ(A, <), for all closed terms p, q:

- (i) θ(θ(p)) = θ(p);
- (ii) p + θp = p.

Proof: See exercises.

The standard extension of the basic theory with communication and recursion turns out to cause a problem in the development of a standard term model.

## Example 11.1.3 (Priority anomaly)
Suppose the term deduction system for BSPθ(A, <-) of Table 11.2 is extended with the usual rules for parallel composition, encapsulation, and recursion. Assume actions a, b, c ∈ A with priority ordering b < c and communication function γ(a, b) = c. Consider the following (unguarded) recursive equation:

X = a.1 || δc2(θ(b.1 + X)).

Then, it can be inferred that X ↪ 1 || 1 if and only if X ↪. This is a contradiction.

The contradiction illustrated in the above example ensues from the combination of communication, priorities, and unguarded recursion. It shows that the standard term deduction system for theory TCPθrec(A, <-, γ), TCP with priorities and recursion, does not define a transition system for all the closed terms in the theory. The problem can be avoided by restricting the set of recursive equations to guarded recursive equations, or in other words, by considering only processes that are definable over theory TCPθ(A, <-, γ), TCP with priorities, as defined in Definition 5.7.5 (Definability). TCPθgre(A, <-, γ) denotes theory TCP with priorities and guarded recursion. The standard term model for this theory based on the usual deduction rules for communication and recursion is well-defined (in the sense that a proof of the existence of a transition system in the transition-system space, based on Definition 3.2.3 (Transition-system space induced by a deduction system), is finite; in terms of the meta-theoretical framework of (Verhoef, 1994), it can be shown that a stratification for the deduction rules exists. The following two examples are formulated in theory TCPθgre(A, <-, γ).

## Example 11.1.4 (Interrupts)
A printer $P$ has to print a sequence of data $d_0, d_1, \dots$, where $d_i \in D$ (for some given finite data set $D$), but can be interrupted by a keyboard $K$. There is a (nameless) communication port between $P$ and $K$. The standard communication function is used. Assume the following atomic actions:

- (i) $\text{key}(\text{break}), !\text{break}, \text{key}(\text{start}), !\text{start}$ (actions of $K$);
- (ii) $?\text{break}, ?\text{start}$, and $\text{print}(d)$ for $d \in D$ (actions of $P$).

Consider the following guarded recursive specification.

```
K = 1 + key(break).!break.K + key(start).!start.K
P = W0
Wi = 1 + ?start.Pi + ?break.Wi (i ∈ N)
Pi = print(di).Pi+1 + ?break.Pi + ?break.Wi (i ∈ N).
```

In this specification, $P_i$ is the state of the printer after $d_0, \dots, d_{i-1}$ have been printed and it is ready to print $d_i$, and $W_i$ is the state of the printer after $d_0, \dots, d_{i-1}$ have been printed and it is waiting for a start signal. The encapsulation set is

```
H = {?break, !break, ?start, !start}.
```

Now it has to be enforced that commands from the keyboard are accepted by the printer right away, and that no further print actions take place. Priorities are used to enforce this. The priority partial ordering on the set of action is given by

```
print(d) < ?break, print(d) < ?start,
```

for each $d \in D$.

For the composed system $\theta(H(K \| P))$, the following recursive specification can be derived:

```
Xi = 1 + key(break).?break.Xi + key(start).?start.Yi
Yi = print(di).Yi+1 + key(break).?break.Xi + key(start).?start.Yi,
```

for each $i \in \mathbf{N}$. Expressions $\theta(\theta_H(K \| W_i))$ are a solution for the $X_i$, and expressions $\theta(\theta_H(K \| P_i))$ are a solution for the $Y_i$.

## Example 11.1.5 (Error handling)
A file $F$ contains a sequence of data $d_0, d_1, \dots$, with $d_i \in D$ for some given finite data set $D$, that has to be printed out by printer $P$, unless a file crash occurs. If a file crash occurs, an error message should be printed. There is a communication process between processes $F$ and $P$. Standard communication is used. Consider the following actions:

- (i) $\text{get}(d), !d$ (for $d \in D$), and $\text{crash}$ (actions of $F$);
- (ii) ?d . print(d) (for d ∈ D), observe(crash), and print(crash) (actions of P).

Consider the following guarded recursive specifications.

```
F = F_0
F_i = 1 + get(d_i) . d_i . F_{i+1} + crash . 1   (i \in \mathbf{N})
P = 1 + \sum_{d \in D} ?d . print(d) . P + observe(crash) . print(crash) . 1.
```

In this specification, $F_i$ is the state of the file after $d_0, \dots, d_{i-1}$ have been sent.

The encapsulation set is

```
$H = \{?d, !d \mid d \in D\}$.
```

To enforce that the observation of the file crash only occurs when the file has actually crashed, priorities are used. The priority partial ordering is given by

```
$observe(crash) < get(d), observe(crash) < ?d,$
```

for each $d \in D$.

For the composed system $\theta_{\{H\}}(F \| P)$, the following recursive specification can be derived,

```
X_i = 1 + get(d_i) . d_i . Y_i + crash . observe(crash) . print(crash) . 1
Y_i = print(d_i) . X_{i+1} + get(d_{i+1}) . print(d_i) . d_{i+1} . Y_{i+1}
    + crash . print(d_i) . observe(crash) . print(crash) . 1,
```

for each $i \in \mathbf{N}$. Expressions $\theta_{\{H\}}(F_i \| P))$ are a solution for the $X_i$, and expressions $\theta_{\{H\}}(F_{i+1} \| print(d) . P))$ are a solution for the $Y_i$.

This specification can be simplified further by assuming extra priorities:

define

```
$print(e) < get(d), print(e) < ?d,$
```

for each $d, e \in D$. This expresses somewhat that the "internal" actions $get(d)$ and $?d$ are executed much faster than the external actions $print(e)$, and therefore have priority. The specification becomes:

```
X = 1 + get(d_0) . d_0 . Y_0 + crash . observe(crash) . print(crash) . 1
Y_i = get(d_{i+1}) . print(d_i) . ?d_{i+1} . Y_{i+1}
    + crash . print(d_i) . observe(crash) . print(crash) . 1,
```

for each $i \in \mathbf{N}$.

An extension of the current theory with the silent action and abstraction is not straightforward. Consider the following example. Suppose there are atomic actions $a, b, c$ with priority relation $\tau \prec c$ and $c \prec b$. By the branching law, Axiom B from Table 8.1, it holds that $a . \tau . (b . 1 + c . 1) = a . (b . 1 + c . 1)$. But then $a.c.1 = \theta(a.(\tau.(b.1 + c.1)) + c.1) = \theta(a.(b.1 + c.1)) = a.b.1,$

which is an unwanted equality. It is necessary either to require that $\tau$ always has maximal priority, or to use an even finer equivalence notion than branching bisimilarity, so-called *orthogonal* bisimilarity (Bergstra et al., 2003).

## Exercises

- 11.1.1 Prove Proposition 11.1.1 (Identities).
- 11.1.2 Prove Proposition 11.1.2 (Closed-term identities).
- 11.1.3 Consider the following generalization of Proposition 11.1.1(iv): \(\theta(x + y + z) = \theta(x) + \theta(y + z) + \theta(y) \theta(z + x) + \theta(z) \theta(x + y).\) Prove that this identity is derivable from BSP(A, <-).
- 11.1.4 Verify the problem with the operational semantics of priorities that is mentioned in Example 11.1.3 (Priority anomaly).
- 11.1.5 Give the derivation of the recursive specification in Example 11.1.4 (Interrupts) and draw the transition system of the printer process X0. Since the specification of X0 is a specification over the signature of theory BSP(A), abstraction can be applied. Consider tr(X0), with I = {key(break), ?break, key(start), ?start}. Derive a specification for tr(X0) using KFAR*, and interpret your answer.
- 11.1.6 Give the derivation concerning the first recursive specification given in Example 11.1.5 (Error handling) and draw the transition system of X0. Consider process tr(X0), with I = {?d, get(d) | d \(\in\) D}\{crash, observe(crash)}. Derive a specification for tr(X0), and interpret your answer. Do the same for the final recursive specification in Example 11.1.5, considering tr(X).

## 11.2 Probabilities

In Section 7.8, an unreliable communication channel was specified as follows. Recall that $F$ is the set of frames possibly carried by the channel.

\(K = 1 + \sum_{x \in F} \text{sk}(x? \tau x! kr.x. K + \tau kr.! \perp . K).\)

The specification will use a special internal action $\tau$ and a non-deterministic choice in order to model the uncertainty, whether or not the frame will be forwarded correctly (denoting a corrupted frame as $\perp$). In the verification of Section 9.9, a notion of fairness was needed in order to conclude that, eventually, a message will be forwarded correctly.

In practice, there is often a bound on the occurrence of failure, e.g., it is known that the channel fails at most 10 % of the time. Based on such a bound,
