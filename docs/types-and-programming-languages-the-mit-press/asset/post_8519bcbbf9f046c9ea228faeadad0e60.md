
### 3.2.6 PROPOSITION: T = S.

Proof: T was defined as the smallest set satisfying certain conditions. So it suffices to show (a) that S satisfies these conditions, and (b) that any set satisfying the conditions has S as a subset (i.e., that S is the smallest set satisfying the conditions).

For part (a), we must check that each of the three conditions in Definition 3.2.1 holds of S. First, since $S_1 = \{true, false, 0\}$, it is clear that the constants are in $S$. Second, if $t_1 \in S$, then (since $S = \bigcup S_i$) there must be some $i$ such that $t_1 \in S_i$. But then, by the definition of $S_{i+1}$, we must have $\text{succ } t_1 \in S_{i+1}$, hence $\text{succ } t_1 \in S$; similarly, we see that $\text{pred } t_1 \in S$ and $\text{iszero } t_1 \in S$. Third, if $t_1 \in S$, $t_2 \in S$, and $t_3 \in S$, then if $t_1$ then $t_2$ else $t_3 \in S$, by a similar argument.

For part (b), suppose that some set $S'$ satisfies the three conditions in Definition 3.2.1. We will argue, by complete induction on $i$, that every $S_i \subseteq S'$, from which it clearly follows that $S \subseteq S'$.

Suppose that $S_j \subseteq S'$ for all $j < i$; we must show that $S_i \subseteq S'$. Since the definition of $S_i$ has two classes (for $i = 0$ and $i > 0$), there are two cases to consider. If $i = 0$, then $S_i = \emptyset$; but $\emptyset \subseteq S'$ trivially. Otherwise, $i = j + 1$ for some $j$. Let $t$ be some element of $S_{j+1}$. Since $S_{j+1}$ is defined as the union of three smaller sets, $t$ must come from one of these sets; there are three possibilities to consider: (1) If $t$ is a constant, then $t \in S'$ by condition 1. (2) If $t$ has the form $\text{succ } t_1$, $\text{pred } t_1$, or $\text{iszero } t_1$, for some $t_1 \in S_j$, then, by the induction hypothesis, $t_1 \in S'$, and so, by condition (2), $t \in S'$. (3) If $t$ has the form if $t_1$ then $t_2$ else $t_3$ for some $t_1, t_2, t_3 \in S_i$, then again, by the induction hypothesis, $t_1, t_2$, and $t_3$ are all in $S'$, and, by condition 3, so is $t$. Thus, we have shown that each $S_i \subseteq S'$. By the definition of $S$ as the union of all the $S_i$, this gives $S \subseteq S'$, completing the argument.

It is worth noting that this proof goes by complete induction on the natural numbers, not the more familiar “base case / induction case” form. For each $i$, we suppose that the desired predicate holds for all numbers strictly less than $i$ and prove that it then holds for $i$ as well. In essence, every step here is an induction step; the only thing that is special about the case where $i = 0$ is that the set of smaller values of $i$, for which we can invoke the induction hypothesis, happens to be empty. The same remark will apply to most induction proofs we will see throughout the book—particularly proofs by “structural induction.”

## 3.3 Induction on Terms

The explicit characterization of the set of terms $\mathcal{T}$ in Proposition 3.2.6 justifies an important principle for reasoning about its elements. If $t \in \mathcal{T}$, then one of three things must be true about $t$: (1) $t$ is a constant, or (2) $t$ has the form $\text{succ } t_1$, $\text{pred } t_1$, or $\text{iszero } t_1$ for some smaller term $t_1$, or (3) $t$ has the form if $t_1$ then $t_2$ else $t_3$ for some smaller terms $t_1$, $t_2$, and $t_3$. We can put this observation to work in two ways: we can give inductive definitions of functions over the set of terms, and we can give inductive proofs of properties of terms. For example, here is a simple inductive definition of a function mapping each term $t$ to the set of constants used in $t$.

### 3.3.1 DEFINITION: The set of constants appearing in a term $t$, written $\text{Consts}(t)$, is defined as follows:

```
Consts(true) = {true}
Consts(false) = {false}
Consts(0) = {0}
Consts(succ $t_1$) = Consts($t_1$)
Consts(pred $t_1$) = Consts($t_1$)
Consts(iszero $t_1$) = Consts($t_1$)
Consts(if $t_1$ then $t_2$ else $t_3$) = Consts($t_1$) $\cup$ Consts($t_2$) $\cup$ Consts($t_3$)
```

Another property of terms that can be calculated by an inductive definition is its size.

### 3.3.2 DEFINITION: The size of a term $t$, written $\text{size}(t)$, is defined as follows:

```
size(true) = 1
size(false) = 1
size(0) = 1
size(succ $t_1$) = size($t_1$) + 1
size(pred $t_1$) = size($t_1$) + 1
size(iszero $t_1$) = size($t_1$) + 1
size(if $t_1$ then $t_2$ else $t_3$) = size($t_1$) + size($t_2$) + size($t_3$) + 1
```

That is, the size of $t$ is the number of nodes in its abstract syntax tree. Similarly, the depth of a term $t$, written $\text{depth}(t)$, is defined as follows:

```
depth(true) = 1
depth(false) = 1
depth(0) = 1
depth(succ $t_1$) = depth($t_1$) + 1
depth(pred $t_1$) = depth($t_1$) + 1
depth(iszero $t_1$) = depth($t_1$) + 1
depth(if $t_1$ then $t_2$ else $t_3$) = max(depth($t_1$), depth($t_2$), depth($t_3$)) + 1
```

Equivalently, $\text{depth}(t)$ is the smallest $i$ such that $t \in S_i$, according to Definition 3.2.3.

Here is an inductive proof of a simple fact relating the number of constants in a term to its size. (The property in itself is entirely obvious, of course. What's interesting is the form of the inductive proof, which we'll see repeated many times as we go along).

### 3.3.3 LEMMA: The number of distinct constants in a term $t$ is no greater than the size of $t$ (i.e., $|\text{Consts}(t)| \leq \text{size}(t)$).

Proof: By induction on the depth of $t$. Assuming the desired property for all terms smaller than $t$, we must prove it for $t$ itself. There are three cases to consider:

Case: $t$ is a constant

Immediately: $|\text{Consts}(t)| = |\{t\}| = 1 = \text{size}(t)$.

Case: $t = \text{succ } t_1$, $\text{pred } t_1$, or $\text{iszero } t_1$

By the induction hypothesis, $|\text{Consts}(t_1)| \leq \text{size}(t_1)$. We now calculate as follows: $|\text{Consts}(t)| = |\text{Consts}(t_1)| \leq \text{size}(t_1) < \text{size}(t)$.

Case: $t = \text{if } t_1 \text{ then } t_2 \text{ else } t_3$

By the induction hypothesis, $|\text{Consts}(t_1)| \leq \text{size}(t_1)$, $|\text{Consts}(t_2)| \leq \text{size}(t_2)$, and $|\text{Consts}(t_3)| \leq \text{size}(t_3)$. We now calculate as follows:
$|\text{Consts}(t)| = |\text{Consts}(t_1) \cup \text{Consts}(t_2) \cup \text{Consts}(t_3)|$
$\leq |\text{Consts}(t_1)| + |\text{Consts}(t_2)| + |\text{Consts}(t_3)|$
$\leq \text{size}(t_1) + \text{size}(t_2) + \text{size}(t_3)$
$< \text{size}(t)$.

The form of this proof can be clarified by restating it as a general reasoning principle. For good measure, we include two similar principles that are often used in proofs about terms.

### 3.3.4 THEOREM [PRINCIPLES OF INDUCTION ON TERMS]: Suppose $P$ is a predicate on terms.

- Induction on depth:
  If, for each term $s$,
  given $P(r)$ for all $r$ such that $\text{depth}(r) < \text{depth}(s)$
  we can show $P(s)$,
  then $P(s)$ holds for all $s$.

- Induction on size:
  If, for each term $s$,
  given $P(r)$ for all $r$ such that $\text{size}(r) < \text{size}(s)$
  we can show $P(s)$,
  then $P(s)$ holds for all $s$.

- Structural Induction:
  If, for each term $s$,
  given $P(r)$ for all immediate subterms $r$ of $s$
  we can show $P(s)$,
  then $P(s)$ holds for all $s$.

Proof: EXERCISE (**).

Induction on depth or size of terms is analogous to complete induction on natural numbers (2.4.2). Ordinary structural induction corresponds to the ordinary natural number induction principle (2.4.1) where the induction step requires that $P(n + 1)$ be established from just the assumption $P(n)$.

Like the different styles of natural-number induction, the choice of one term induction principle over another is determined by which one leads to a simpler structure for the proof on hand—formally, they are inter-derivable. For simple proofs, it generally makes little difference whether we argue by induction on size, depth, or structure. As a matter of style, it is common practice to use structural induction wherever possible, since it works on terms directly, avoiding the detour via numbers.

Most proofs by induction on terms have a similar structure. At each step of the induction, we are given a term $t$ for which we are to show some property $P$, assuming that $P$ holds for all subterms (or all smaller terms). We do this by separately considering each of the possible forms that $t$ could have (true, false, conditional, 0, etc.), arguing in each case that $P$ must hold for any $t$ of this form. Since the only parts of this structure that vary from one inductive proof to another are the details of the arguments for the individual cases, it is common practice to elide the unvarying parts and write the proof as follows.
