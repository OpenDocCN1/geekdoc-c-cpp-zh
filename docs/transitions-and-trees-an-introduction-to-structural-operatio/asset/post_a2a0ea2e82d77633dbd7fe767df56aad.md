
**[while-true_bss]** Assume that ⟨while b do S, s⟩ → s' was concluded using the rule

\(\frac{\langle S, s \rangle \to s'' \quad \langle \text{while } b \text{ do } S, s'' \rangle \to s'}{\langle \text{while } b \text{ do } S, s \rangle \to s'}\)

where s \vdash b \to \mathit{tt}. By virtue of our induction hypothesis, the claim of the theorem holds for the premises of the rule, so we get that

⟨S, s⟩ ⇒* s'' and ⟨while b do S, s''⟩ ⇒* s'

and again we can apply Lemma 4.12, this time giving us

⟨S; while b do S, s⟩ ⇒* s'

But because s \vdash b \to \mathit{tt} we can use the rules [IF-TRUE_SSS] and [WHILE_SSS] to extend this to the transition sequence

⟨while b do S, s⟩ ⇒* ⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨S; while b do S, s⟩
⇒* s'.

**[while-false_bss]** Assume that ⟨while b do S, s⟩ → s was concluded because s \vdash b → ff. But then from [WHILE_SSS] and [IF-FALSE_SSS] we get the transition sequence

⟨while b do S, s⟩ ⇒* ⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨skip, s⟩
⇒ s.

Our second result tells us that our big-step semantics for Bims is able to describe all terminating transition sequences in our small-step semantics.

**Theorem 4.13** Let S ∈ Stm and s ∈ States. If ⟨S, s⟩ ⇒* s' then ⟨S, s⟩ → s'.

Again we need a lemma.

**Lemma 4.14** For all S1, S2 ∈ Stm, s ∈ States, s'' ∈ States we have that if ⟨S1; S2, s⟩ ⇒^k s'' then there exist s' ∈ States and k1, k2 such that ⟨S1, s⟩ ⇒^{k1} s' and ⟨S2, s'⟩ ⇒^{k2} s'' with k = k1 + k2

**A moment's thought 4.15** Think about the statement made in the above lemma. What does it tell us from the point of view of programming intuition?

**Proof of Lemma 4.14** Induction on the length of the transition sequence $\langle S_1; S_2, s \rangle \Rightarrow^k s'$, that is, induction on $k$.

$k=0$: There are no transition sequences of length 0, so the claim of the lemma holds vacuously in this case.

**Assume for n, show for n + 1:** We now consider that $\langle S_1; S_2, s \rangle \Rightarrow^{n+1} s'$. Then there exists a configuration $\gamma$ such that $\langle S_1; S_2, s \rangle \Rightarrow \gamma \Rightarrow^n s'$. The transition $\langle S_1; S_2, s \rangle \Rightarrow \gamma$ must have been concluded using either [COMP-1sss] or [COMP-2sss], that is, either it can be of the form $\langle S_1; S_2, s \rangle \Rightarrow \langle S_1'; S_2, s'''\rangle$, with $\gamma = \langle S_1'; S_2, s'''\rangle$, or it can be of the form $\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s'''\rangle$ with $\gamma = \langle S_2, s'''\rangle$.

In the first case we would use the rule [COMP-1sss]:

```
\frac{\langle S_1, s \rangle \Rightarrow \langle S_1', s'''\rangle}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_1'; S_2, s'''\rangle}
```

and in this case we have that $\langle S_1; S_2, s \rangle \Rightarrow \langle S_1; S_2, s'''\rangle \Rightarrow^n s'$. The induction hypothesis now gives us that there exist $k_{11}, k_{21}$ and a state $s'$ such that $n = k_{11} + k_{21}$ and $\langle S_1', s'''\rangle \Rightarrow^{k_{11}} s'$ and $\langle S_2, s'\rangle \Rightarrow^{k_{21}} s'$. But since $\langle S_1, s \rangle \Rightarrow \langle S_1', s'''\rangle$ we get that $\langle S_1, s \rangle \Rightarrow^{k_{11}+1} s'$. Now we can choose $s' = s'$ and $k_1 = k_{11} + 1, k_2 = k_{21}$.

For the other case we used the rule [COMP-2sss]:

```
\frac{\langle S_1, s \rangle \Rightarrow s'''}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s'''\rangle}
```

But this means that $\langle S_2, s'''\rangle \Rightarrow^n s''$ and here we can choose $s' = s''$ and $k_1 = 1, k_2 = n$.

**Proof of Theorem 4.13** Again we are dealing with a claim of the type “for all finite transition sequences it is the case that ... , so we must prove that for all natural numbers $k$ we have that $(S, s) \Rightarrow^k s'$ implies $(S, s) \Rightarrow s'$. In other words, we are again using induction on the length of transition sequences. This time we shall use the strong principle of induction: we assume that our claim holds for all $k' \le k$ and show the claim for $k + 1$.

$k=0$: There are no transition sequences of length 0, so the claim of the lemma holds vacuously in this case.

**Assume for $k' \le k$, show for $k + 1$:** We are now considering a transition sequence of length $k + 1$

```
$\langle S, s \rangle \Rightarrow^{k+1} s', \quad (4.11)$
```

which is in fact of the form \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle \Rightarrow^k s'\). The rest of the proof depends on the exact nature of the transition \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\), and here in particular on the transition rule used to conclude this initial transition.

We show only two cases here.

The first case is that \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\) could have been concluded using [COMP-2sss]. But then we have that \(S = S_1; S_2\) and \(S' = S_2\). By applying Lemma 4.14 to the transition sequence (4.11) we conclude that there exist natural numbers \(k_1, k_2\) and a state \(s'''\) such that \(k + 1 = k_1 + k_2\) and

\(\langle S_1, s \rangle \Rightarrow^{k_1} s''' \text{ and } \langle S_2, s''' \rangle \Rightarrow^{k_2} s'\).

We can now apply the induction hypothesis, and it gives us that

\(\langle S_1, s \rangle \rightarrow s''' \text{ and } \langle S_2, s''' \rangle \rightarrow s'\).

All that remains now is for us to use [COMPBSS].

The second case that we consider is the one where \(\langle S, s \rangle \Rightarrow \langle S', s'' \rangle\) was concluded using the rule [WHILEsss]. The transition sequence (4.11) then looks as follows:

\(\langle \text{while } b \text{ do } S, s \rangle \Rightarrow \langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle\)
\(\Rightarrow^k s''\).

We can now apply the induction hypothesis to the last part of the transition sequence, since it is of length \(k\). Here we get

\(\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \rightarrow s''\).

The further analysis depends on the value of \(b\). First consider the case where \(s \vdash b \rightarrow_\mathbb{B} \text{ff}\). In the small-step semantics [IF-FALSEsss] says that

\(\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \Rightarrow \langle \text{skip}, s \rangle\).

In the big-step semantics we get from [IF-FALSEBSS] that

\((\text{skip}, s) \rightarrow s''\)

\(\frac{(\text{skip}, s) \rightarrow s''}{\langle \text{if } b \text{ then } (S; \text{ while } b \text{ do } S) \text{ else skip}, s \rangle \rightarrow s''}\)

and (SKIPBSS) now tells us that in fact \(s'' = s\). So here we have that if \(\langle \text{while } b \text{ do } S, s \rangle \Rightarrow s''\) then \(\langle \text{while } b \text{ do } S, s \rangle \rightarrow s'\).

Next, consider the case s ⊢ b → tt. In the small-step semantics we get from [IF-TRUE_BSS] that

```
⟨if b then (S; while b do S) else skip, s⟩
⇒ ⟨(S; while b do S), s⟩
```

and the transition sequence

```
⟨(S; while b do S), s⟩ ⇒^(k-1) s''
```

By virtue of our induction hypothesis we now know that there exists a big-step transition

```
⟨(S; while b do S), s⟩ → s''
```

The derivation tree of this transition must have been concluded using [COMP_BSS], so we have that

```
⟨S, s⟩ → s''' and ⟨while b do S, s'''⟩ → s''
```

and since we are assuming that s ⊢ b → tt, the rule [WHILE-TRUE_BSS] tells us that

```
⟨while b do S, s⟩ → s''
```

as desired.

## 4.5 Two important proof techniques

In this chapter we have encountered two important proof techniques often used in structural operational semantics. They are as follows.

**Transition induction** We use this technique, if we want to prove a claim of the form 'For all transitions P holds', where P is some property. We then proceed as follows.

- For each axiom show that P holds.
- For each transition rule show that P is preserved by the rule, that is, show that if we assume that P holds for all premises in the rule, then P will also hold for its conclusion.

As we saw earlier, this is in fact induction on k, where k is the height of our derivation tree.
