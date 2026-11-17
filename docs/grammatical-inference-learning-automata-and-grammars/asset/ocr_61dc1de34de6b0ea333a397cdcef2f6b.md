Also if $\wp$ and $\varsigma_M$ can be computed by polynomial time algorithms, then $\mathbf{A}_1$ is polynomial time if $\mathbf{A}_2$ is. This can be extended with care to definitions of polynomial learning such as those from Section 7.3.

We visit in the following sections different results obtained by using the reduction technique.

# 7.4.1 With more, get more

Our first example is very simple. The idea is just that any class we can learn from text is also learnable from an informant. Surprisingly, this may not be true if complexity considerations are taken into account.

![](bbox=[0.25, 0.31, 0.75, 0.48])

$\overline{\wp_P} : \Sigma^* \cup \{0, 1\} \to 2^{\Sigma^*}$, $\overline{\varsigma_P}(w, 0) = \emptyset$, and $\overline{\varsigma_P}(w, 1) = \{w\}$. Hence any class identifiable from text is also identifiable from an informant.

# 7.4.2 About safe languages

Safe languages are languages of infinite strings. In substance, a language is safe when the limits of all the prefixes are themselves in the language. As an example suppose strings $a^nb^\omega$ belong to $L$ ($\forall n \in \mathbb{N}$), then, for the language to be safe, string $a^\omega$ should belong too.

**Definition 7.4.3.** An $\omega$-language $L$ is *safe if_def*

```
$\forall w \in \Sigma^\omega, (\forall n \in \text{PREF}(w), \exists v \in \Sigma^\omega \text{ such that } u.v \in L) \implies w \in L.$
```

It can be easily shown that this definition is equivalent to:

```
$\forall w \in \Sigma^\omega, \text{PREF}(w) \subseteq \text{PREF}(L) \implies w \in L$
```

or even by taking the negation of the last line:

```
$\forall w \in \Sigma^\omega, w \notin L \implies (\exists u \in \text{PREF}(w) \text{ such that } \forall v \in \Sigma^\omega, u.v \notin L).$
```

**Definition 7.4.4.** A Büchi automaton is a quintuple $\mathcal{A} = (Q, \Sigma, \delta, F, q_1)$ where $\Sigma$ is an alphabet, $Q$ is a finite set of states, $q_1 \in Q$ is an initial state, $\delta : Q \times \Sigma \to 2^Q$ is a transition function and $F \subseteq Q$ is a set of marked states. These states are distinguished from the others but not 'final', as the strings are infinite.