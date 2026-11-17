
![](img/95878dcde648d53d16168218a2f181c3_324_0.png)

In practice we will not be given a grammar from which one would compute the $k$-contexts. Instead, a basic grammar is constructed from a learning sample. This will allow us to be sure that the number of $k$-contexts remains finite. We thus denote by $k\text{-contexts}(S_+, N_i)$ the set of all $k$-contexts of the non-terminal $N_i$ with respect to the sample $S_+$.

## 15.2.3 $k$-reversible grammars

From the above we now define $k$-reversible grammars:

**Definition 15.2.5** A context-free grammar $G$ is $k$-reversible if the following two properties hold:

- (i) If there exist two rules $N_1 \to \alpha N_i \beta$ and $N_1 \to \alpha N_j \beta$ then $N_i = N_j$ (invertibility condition).
- (ii) If there exist two rules $N_i \to \alpha N$ and $N_j \to \alpha$ and there is a $k$-context common to $N_i$ and $N_j$, then $N_i = N_j$ (reset-free condition).

To say that a language is $k$-reversible (for some $k$) is nevertheless not that informative; if being $k$-reversible implies strong rules over the type of grammars, this is not true for the languages:

> **Theorem 15.2.1** For any context-free language $L$, there exists a $k$-reversible grammar $G$ such that $\mathbb{L}(G) = L$.

> **Proof** [sketch] The above result is already true even for fixed $k = 0$. One can transform any context-free grammar into a 0-reversible one, even if the transformation process can be costly. It should be noted that the above theorem says nothing about sizes. The corresponding grammar can in fact be of exponential size in the size of the original one. $\square$

## 15.2.4 The algorithm

The first step consists of building, from a sample of unlabelled trees, an initial grammar. Basically it consists of converting the unlabelled trees into derivation trees where a unique non-terminal (the axiom) is used to label every root of the trees in the sample $S_+$. All other internal nodes are labelled by non-terminals that are used exactly once. Algorithm K-REV-CF (15.2) first calls Algorithm INITIALISE-K-REV-CF (15.1) and then uses the labelled trees to merge the non-terminals until a $k$-reversible grammar is obtained.
In Algorithm K-REV-CF (15.2), the MERGE function is very simple: it consists of taking two non-terminals and merging them into just one. All the occurrences of each non-terminal in all the rules of the grammar are then replaced by the new variable.

## Algorithm 15.1: INITIALISE-K-REV-CF.

```
Data: A positive sample of unlabelled strings S+, k ∈ N
Result: A grammar G = (Σ, V, R, Ni) such that L(G) = ⋃t∈S+ Frontier(t)
V ← ∅;
for t ∈ S+ do
  t(λ) ← N1;
  for u ∈ Dom(t) do
    if t(u) = ? then t(u) ← Nith, V ← V ∪ {Nith}
  end
end
for u ∈ Dom(t) do
  if u1 ∈ Dom(t) then /* u is an internal node */
    m ← max{i ∈ N : ui ∈ Dom(t)};
    R ← R ∪ {t(u) → t(u1) ... t(um)}
  end
end
end
return G
```

## Algorithm 15.2: K-REV-CF.

```
Data: A positive sample of unlabelled strings S+, k ∈ N
Result: A k-reversible grammar G = (Σ, V, R, Ni)
INITIALISE-K-REV-CF(S+, k);
while G not reset-free and G not invertible do
  if ∃(Ni → aNiβ) ∈ R ∧ (Ni → aNjβ) ∈ R
    then MERGE(Ni, Nj); /* not reset-free */
  if ∃j, j ∈ [|V|], ∃α ∈ (Σ ∪ V)* : (Ni → α) ∈ R ∧
     (Nj → α) ∈ R ∧ ∃k-context(S+, Ni) ∩ k-contexts(S+, Nj) ≠ ∅
    then MERGE(Ni, Nj); /* not invertible */
end
return G
```

## 15.2.5 Running the algorithm

Consider the learning sample containing trees:

- ?(?(b ?(b ?a)b)a)?(b ?a))
- ?(?(a ?b)a)
- ?(b ?b ?(a ?b))
- ?(b ?b ?(a ?b))
- ?(?(a ?b))(b ?a))

The first step (running Algorithm 15.1) leads to renaming the nodes labelled by "?":

- N1 (N2(b ?b N5(a ?b)a)N4(b ?a))
- N1 (N5(b ?a)b)
- N1 (b ?a N5(b ?b))
- N1 (b ?b N7(b ?a)a)
- N1 (N8(b ?a)N9(b ?a))

The corresponding trees are represented in Figure 15.3.

![](img/95878dcde648d53d16168218a2f181c3_326_0.png)

Fig. 15.3. After running Algorithm INITIALISE-K-REV-CF.

There are six 1-contexts, shown in Figure 15.4(a–f).

With each non-terminal are associated its k-contexts. Here, and with k=1,

- 1-contexts(N1) = ∅
- 1-contexts(N2) = (?(S?(b ?a))) (1-context (e))

![](img/95878dcde648d53d16168218a2f181c3_327_0.png)

Fig. 15.4. 1-contexts.

- 1-contexts(N3) = {(?b b $ a)} (1-context (b))
- 1-contexts(N4) = {(?b?b ?(a b)a)} (1-context (d))
- 1-contexts(N5) = {(?$ a)} (1-context (c))
- 1-contexts(N6) = {(?a b $ S)} (1-context (a))
- 1-contexts(N7) = {(?b b $ a)} (1-context (b))
- 1-contexts(N8) = {(?$ (b a))} (1-context (e))
- 1-contexts(N9) = {(?b?a S)} (1-context (f))

Now suppose we are running Algorithm 15.2 with k = 1.

- The initial grammar is

  N1 -> N2 N4 | N5 a | ba N6 | bb N7 a | N8 N9; N2 -> bb N3 a; N3 -> ab; N4 -> ba;
  N5 -> ab; N6 -> ab; N7 -> ab; N8 -> ba; N9 -> ba.

- Since we have the rules N3 -> ab and N7 -> ab, ba, N3 and N7 share a common 1-context, the grammar is not reset-free, so N3 and N7 are merged (into N3). At this point our running grammar is

  N1 -> N2 N4 | N5 a | ba N6 | bb N3 a | N8 N9; N2 -> bb N3 a; N3 -> ab; N4 -> ba;
  N5 -> ab; N6 -> ab; N8 -> ba; N9 -> ba.

- The algorithm then discovers that for N1 and N2 the invertibility condition doesn't hold, so they are merged, resulting in the grammar

  N1 -> N1 N4 | N5 a | ba N6 | bb N3 a | N8 N9; N3 -> ab; N4 -> ba; N5 -> ab; N6 -> ab;
  N8 -> ba; N9 -> ba.

- At this point the algorithm halts. One can notice that the grammar can be simplified without modifying the language.

## 15.2.6 Why the algorithm works

The complexity of the algorithm is clearly polynomial in the size of the learning sample. Moreover,

### Theorem 15.2.2 Algorithm 15.1 identifies context-free grammars in the limit from structured text and admits polynomial characteristic samples.

We do not give the proof here. As usual, the tree notations make things extremely cumbersome. But some of the key properties are as follows:

### Properties 15.2.3

- The order in which the merges are done doesn't matter. The resulting grammar is the same.
- Complexity is polynomial (for fixed k) with the size of the sample.
- The algorithm admits polynomial characteristic samples.

## 15.3 Constructive rewriting systems

An altogether different way of generating a language is through rewriting systems. It is possible to define special systems by giving a base and a rewrite mechanism, such that \( b \in L \), and if \( w \in L \) then \( R(w) \in L \).

These systems can be learnt from text or from an informant depending on the richness of the class of rewriting systems considered.

### 15.3.1 The general mechanism

Let \( \Sigma \) be an alphabet, \( B \) a finite subset of \( \Sigma^* \) called the base, and \( R \) a set of rules: \( (\Sigma^*)^n \rightarrow \Sigma^* \) which is some constructive function.

We expect that a certain number of properties hold. Informally,

- the smallest string(s) in \( L \) should be in \( B \),
- from two strings \( u \) and \( v \) such that \( R(u) = v \) one should be able to deduce something about \( R \),
- if the absence in \( L \) of a string is needed to deduce rules from \( R \) then an informant will be needed.

Obviously other issues are raised here that we have seen in previous sections: when attempting to learn a rule, this rule should not be masked by a different rule that is somehow learnt before. The question behind this remark is of the existence of a normal form.

It should be noted that this type of mechanism avoids the difficult question of non-linearity. The difference in size between two positive examples (strings) \( u \) and \( v \), such that \( v \) is obtained by applying \( R \) once to \( v \), is going to be small.

### 15.3.2 Pure grammars

A typical case of learning constructive rewriting systems concerns inferring pure grammars from text. Pure grammars are basically context-free grammars where there is just one alphabet: the non-terminal and terminal symbols are interchangeable.
