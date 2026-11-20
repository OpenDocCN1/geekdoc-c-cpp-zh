
## Notation

'Bad' events $B_1, \dots, B_n$.

For each $i$, let $D_i \subseteq \{B_1, \dots, B_n\} \setminus \{B_i\}$ denote the dependencies for $B_i$; and $D_i^+ = D_i \cup \{B_i\}$.

Let $x_1, \dots, x_m$ be the underlying random variables.

For event $B_i$, let $\mathrm{vbl}(B_i) = \{x_j : B_i \text{ depends on } x_j\}$.

If $B_i$ occurs we say $B_i$ is violated.

## LLL

If there exists $x_1, \dots, x_n \in [0, 1)$ such that for all $i$,
$$Pr(B_i) \le x_i \prod_{j \in D_i} (1 - x_j)$$
then
$$Pr\left(\bigcap \bar{B_i}\right) = Pr\left(\bigwedge_{i=1}^n \bar{B_i}\right) > 0.$$

## Algorithmic version

Moreover, we can find a setting of $\{x_1, \dots, x_n\}$ that violates none of the $B_i$, in expected time $\le \sum_{i=1}^n x_i/(1-x_i)$.

## Here's the algorithm

- 1. Choose an initial assignment for $x_1, \dots, x_n$.
- 2. If some $B_i$ is violated (if multiple $B_i$'s are violated, arbitrarily choose one) then resample $\mathrm{vbl}(B_i)$. Repeat

Let the execution of the algorithm be denoted as
$$E := E(1), \dots, E(T)$$
where $E(t)$ is the event $B_i$ resampled at time $t$.

We'll define a set of witness trees corresponding to $E$.

For a tree $T$, let $V(T)$ denote its vertices, and for $v \in V(T)$, let $\mathrm{Depth}(v) = Q(v) = \text{depth of } v = \text{distance from } v \text{ to the root of } T$, where $Q(r) = 0$ and its children have depth 1, etc.

For each $t' \in \{1, \dots, T\}$:

Create a witness tree $T(t')$ as follows:

- make event $E(t')$ as the root

for $t = t' - 1$ downto $1$:

- add $E(t)$ as a child of the node $E(j)$ in the current tree with largest depth and where $E(j)$ intersects $E(t)$
- if there is no such $E(j)$ then leave out $E(t)$

Note, in a witness tree:

- all children have distinct labels and
- an event $B_i$ occurs at most once at each depth.

Why? If adding $B_i$ and it already occurs at depth $d$, then we can add $B_i$ as a child of that node at depth $d$ (or of a node at higher depth).

### Lemma 0: Fix a witness tree $T$.

$$Pr(T \text{ appears in } E) = \prod_{v \in V(T)} Pr(B_v)$$

where $B_v$ is the event corresponding to node $v$.

### Proof:

Fix a witness tree $T$.

Order the vertices $V(T)$ so that higher depth are before lower depth, i.e., first the leaves at the highest depth and then work up the tree.

Consider the following algorithm:

Go through $V(T)$ in order.

For vertex $v$, resample $\mathrm{vbl}(B_v)$.

Say that $T$ was violated if for all $v \in V(T)$, the resampling of $B_v$ violated this event $B_v$.

Note, $Pr(T \text{ was violated}) = \prod_{v \in V(T)} Pr(B_v)$, since each $B_v$ only depends on $\mathrm{vbl}(B_v)$ and these are resampled at this time.

Now return to the original algorithm and the execution $E$.

For each variable $x_{ij}$ imagine an infinite list of resamplings of $x_{ij}$.

For a vertex $v \in V(T)$, consider the resampling of $\mathrm{vbl}(B_v)$ in the algorithm on $T$.

Consider $x_{ij} \in \mathrm{vbl}(B_v)$.

Note, $x_{ij}$ does not occur again on the same level of $T$.

Thus, let $n_{jv}$ be the number of occurrences of resamplings of $x_{ij}$ due to events $B_e$ which occur at depths $> \mathrm{depth}(v)$.

Note that in the algorithm for $E$, $x_{ij}$ is resampled exactly $n_{jv} + 1$ times prior to $B_v$ (the +1 is for the initial setting of $x_{ij}$'s).

Decide the random choices for the variables $x_1, \dots, x_m$ using the tree algorithm and then use them for the algorithm as well (with -1) so that the first resampling of $x_j$ in the tree gives the initial setting of $x_j$ in $E$.

In this way, if $B_v$ is violated in $T$ then in $E$ at the corresponding time $t$ the event $B_v$ will be violated prior to this time.

Therefore, $Pr(T \text{ appears in } E) \le Pr(T \text{ was violated})$.

And since $Pr(T \text{ appears in } E) = \prod_v Pr(B_v)$, this proves the lemma.

For event $B_i$, let $N_i$ be the number of times that $B_i$ is resampled in the original algorithm $E$.

Note, the running time of the algorithm is proportional to $\sum_{i=1}^n N_i$.

And, $N_i :=$ number of trees with root $B_i$ in execution $E$.

To prove the main theorem we need to show:

### Lemma 1:

$$E[N_i] \le \frac{x_i}{1-x_i}$$

Consider the following Galton-Watson tree (this is a random tree):

Fix the root to be $B_i$.

For node $B_j$:

for each $B_k \in D_j^+$:

- add $B_k$ as a child of $B_j$ with probability $x_k$
- and leave out with probability $1-x_k$

Repeat if $B_k$ is added.

Fix a tree $T$ with root $B_i$.

Let $\mathbb{P}_T := \Pr(\text{G-W process produces } T)$.

### Lemma 2:

$$\mathbb{P}_T = \frac{1-x_i}{x_i} \prod_{v \in V(T)} x'_v$$

where $x'_i = x_i \prod_{j \in D_i} (1-x_j)$.

### Proof of Lemma 2:

For $v \in V(T)$ let $W_v = D_{B_v}^+ \setminus N_{B_v}^-(v)$

since root is fixed = dependencies of $B_v$ which are not children of $v$ in $T$.

Then,
$$\mathbb{P}_T = \frac{1}{x_i} \prod_{v \in V(T)} x_v \prod_{u \in W_v} (1-x_u) \leftarrow \text{Don't include } B_v \text{ with probability } 1-x_u \text{ have to add } B_v \text{ with probability } x_v$$

$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} \frac{x_v}{1-x_v} \prod_{u \in D_v^+} (1-x_u)$$
$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} x_v \prod_{u \in D_v} (1-x_u)$$
$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} x'_v$$

Now we can prove Lemma 1 bounding $E[N_i]$.

### Proof of Lemma 1:

$$E[N_i] = \sum_{\tau} Pr(\tau \text{ appears in } E)$$
$$\le \sum_{\tau} \prod_{v \in V(\tau)} Pr(B_v) \quad (\text{by Lemma 0})$$
$$\le \sum_{\tau} \prod_{v} x_v' \quad (\text{by the hypothesis of the LLL})$$
$$= \frac{x_i}{1-x_i} \sum_{\tau} Pr_{\tau} \quad (\text{by Lemma 2})$$
$$\le \frac{x_i}{1-x_i} \quad \text{since } \sum_{\tau} Pr_{\tau} = 1 \text{ because the G-W process produces 1 tree.}$$

This proves the algorithmic version of LLL.

## A constructive proof of the general Lovász Local Lemma

Robin A. Moser*
Institute for Theoretical Computer Science
Department of Computer Science
ETH Zürich, 8092 Zürich, Switzerland
robin.moser@inf.ethz.ch

Gábor Tardos†
School of Computing Science
Simon Fraser University
Burnaby, BC, Canada
and
Rényi Institute
Budapest, Hungary
tardos@cs.sfu.ca

May 2009

## Abstract

The Lovász Local Lemma [17] is a powerful tool to non-constructively prove the existence of combinatorial objects meeting a prescribed collection of criteria. In his breakthrough paper [Be91], Beck demonstrated that a constructive variant can be given under certain more restrictive conditions. Simplifications of his procedure and relaxations of its restrictions were subsequently exhibited in several publications [Al69, MR98, CS00, Mos06, ST06, Mos08]. In [Mos09], a constructive proof was presented that works under negligible restrictions, formulated in terms of the Bounded Occurrence Satisfiability problem. In the present paper, we reformulate and improve upon these findings so as to directly apply to almost all known applications of the general Local Lemma.

Key Words and Phrases. Lovász Local Lemma, constructive proof, parallelization.

## 1 Introduction

Let $\mathcal{A}$ be a finite collection of mutually independent events in a probability space. The probability that none of these events happens is exactly $\prod_{A \in \mathcal{A}}(1 - \Pr[A])$. In particular, this probability is positive whenever no event in $\mathcal{A}$ has probability 1. László Lovász’s famous Local Lemma [Lov75] allows for limited dependence among the events, but still concludes that with positive probability none of the events happen if the individual events have bounded probability. Here is the lemma in a very general form.

### Theorem 1.1.

[17] Let $\mathcal{A}$ be a finite set of events in a probability space. For $A \in \mathcal{A}$ let $\Gamma(A)$ be a subset of $\mathcal{A}$ satisfying that $A$ is independent from the collection of events $A \setminus (\{A\} \cup \Gamma(A))$. If there exists an assignment of reals $x : A \rightarrow (0, 1)$ such that

$$\forall A \in \mathcal{A} : \Pr[A] \le x(A) \prod_{B \in \Gamma(A)} (1 - x(B)),$$

then the probability of avoiding all events in $\mathcal{A}$ is at least $\prod_{A \in \mathcal{A}}(1 - x(A))$, in particular it is positive.

*Research is supported by the SNF Grant 200021-118001/1
†Supported by NSERC grant 329527, and by OTKA grants T-046234, AT-048826 and NK-62321
