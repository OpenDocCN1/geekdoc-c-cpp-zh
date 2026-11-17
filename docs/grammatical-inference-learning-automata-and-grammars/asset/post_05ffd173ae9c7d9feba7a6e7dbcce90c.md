
## 9.2 Learning from membership queries alone

In the previous section we used algorithm LSTAR to prove that DFAs were learnable when we could access an Oracle that answered membership and strong equivalence queries. A reasonable question is to try to learn with less powerful queries. We prove here that membership queries alone are insufficient to learn DFAs. In fact, we prove the stronger result that we can also use subset queries and weak equivalence queries, without doing much better.

The intuition is to keep in mind **lock automata**: these automata recognise just one string of length $n$. With a two-letter alphabet there are $2^n$ such automata, each of size $n$. It is easy to see that to discard the $2^n - 1$ other automata, one will need $2^n - 1$ queries...

### **Lemma 9.2.1** _If class_ $\mathcal{L}$ _contains a non-empty set_ $L_\cap$ _and n sets_ $L_1, \dots, L_n$ _such that_ $\forall i, j \in [n] L_i \cap L_j = L_\cap$_, any algorithm using membership, weak equivalence and subset queries needs in the worst case to make n-1 queries._

Proof. The Oracle will answer each query as follows:
- To MQ($\epsilon$) with $x \in L_\cap$, Yes, and the learner cannot discard any language.
- To MQ($x$) with $x \in L_1 \setminus L_\cap$, NO, and only language $L_1$ can be discarded by the learner.
- To WEQ($L_\cap$), NO, and only language $L_\cap$ can be discarded by the learner.
- To WEQ($L_i$), NO, and only language $L_i$ can be discarded.
- To SSQ($L_\cap$), YES, and no language can be discarded.
- To SSQ($L_i$), NO, with counter-example $x_i$ from $L_i \setminus L_\cap$ and only language $L_i$ can be discarded.

### **Corollary 9.2.2** $\mathcal{DFA}(\Sigma)$ _cannot be identified by a polynomial number of membership, weak equivalence and subset queries._

Proof. Let us consider $L_\cap = \emptyset$, and $L_i = \{m_i\}$ where $m_j$ is the number $i$ written in base 2 over $n$ bits using alphabet $\{0, 1\}$. Therefore, as this class is of size $2^n + 1$ and corresponds exactly to the situation covered by Lemma 9.2.1, a total of $2^n$ membership queries, subset queries and weak equivalence queries will be needed to learn.

## 9.3 Learning from equivalence queries alone

The goal of this section is to give the **approximate fingerprints** proof (see Section 7.5.4) that equivalence queries alone are insufficient for tractable learning of DFAs. The result, as a corollary, applies to more complex classes. The proof is due to Dana Angluin, and is as instructive as the result itself.

### **Theorem 9.3.1** $\mathcal{DFA}(\Sigma)$ _cannot be identified by a polynomial number of strong equivalence queries._

The rest of the section is devoted to the proof of Theorem 9.3.1. Let us first describe the idea.

The goal is to make use of *approximate fingerprints*: let us consider for each value of n, a special class of languages (represented by automata of size n) H_n over a fixed alphabet $\Sigma = \{a, b\}$.

We aim to build two languages I_n and E_n (indexed by an integer n) where I_n contains strings that belong to all languages in H_n and E_n contains strings that belong to only very few languages in H_n.

Then given any candidate language C (perhaps not in H_n), and given any polynomial r(), with an integer n sufficiently large, we can always find a string w of length less than r(n) such that:

|{L \in \mathcal{H}_n : [w \in I_n \iff w \in L]}| < \frac{|\mathcal{H}_n|}{r(n)}

Answering No to EQ(C) and returning w as a counter-example therefore will result in only eliminating a sub-polynomial fraction of H_n, i.e. those automata that are consistent with C on this particular string.

By *sub-polynomial fraction* we mean a fraction of H_n; we intend that by repeating this process a polynomial number of times, there will always be too many candidates left for identification to take place.

We now start the technical proof of Theorem 9.3.1.

Proof We build H_n as follows:

L(i, n) = \{ucvcw : u \in \Sigma^{i-1}, c \in \Sigma, v \in \Sigma^{2^n - i}, w \in \Sigma^{n-i}, i \in [n]\}

Note: L(i, n) is accepted by a DFA with 3n + 1 states (see Figure 9.1). We also notice that there are only n languages L(i, n), for a given value of n. We continue the construction as follows. By concatenating n of these L(i, n) we get languages that only contain strings of length 2n^2:

\mathcal{H}_n = \{L(i, n) L(i_2, n) \cdots L(i_n, n), \forall j \in [n], i_j \in [n]\}

Each language L(i_1, n) L(i_2, n) ... L(i_n, n) is accepted by a DFA which has 3n^2 - 1 states. The number |H_n| of such languages is n^n.

![](img/95878dcde648d53d16168218a2f181c3_204_0.png)

Fig. 9.1. The automaton for L(i, n).

We now consider $I_n$, the intersection of all the languages in $\mathcal{H}_n$. The strings in this language have the property of coinciding, in each of the $n$ substrings, in each of the $n$ positions. Thus:

```
$I_n = \{x_1 x_1 x_2 x_2 \cdots x_n x_n : \forall i, x_i \in \Sigma^n\}$
```

Now notice that if querying with a language $C$ whose intersection with $I_n$ is not $I_n$, all the Oracle has to do is answer with a string from $I_n \setminus C$ and no language in $\mathcal{H}_n$ is eliminated.

Notice also that $I_n$ can be recognised by a DFA (it is a finite language). But it can be easily proved that this DFA has to have an exponential number of states.

We now turn to defining $E_n$.

Let $d_{Hamming}$ be the Hamming distance (used in this case because all strings have identical length, see Definition 3.4.1, page 55). We build $E_n$ as a set containing strings that are 'far away' from strings in $I_n$.

```
$E_n = \{x_1 y_1 x_2 y_2 \cdots x_n y_n : \forall i \in [n], x_i \in \Sigma^n \ y_i \in \Sigma^n \wedge d_{Hamming}(x_i, y_i) > \frac{n}{4}\}$
```

$E_n$ contains strings that are far (for the Hamming distance) from strings in $I_n$. Furthermore since a string $xy$ belongs to $L(i, n)$ only if $x(i) = y(i)$ we have:

```
\(\forall w \in E_n, \quad |\{L \in \mathcal{H}_n : w \in L\}| \le \left(\frac{3n}{4}\right)^n\)
```

Therefore since the size of $\mathcal{H}_n$ is exponentially larger than the above quantity$^\dagger$, $E_n$ is defined as required, and if an equivalence query EQ($\mathcal{A}$) is made for $\mathbb{L}(\mathcal{A}) \cap E_n \neq \emptyset$ the Oracle can return a string from $E_n$ and only a sub-polynomial fraction of languages in $\mathcal{H}_n$ is eliminated.

The situation is summarised in Figure 9.2: a DFA that would recognise all strings from $I_n$ and none from $E_n$ would be of exponential size.

![](img/95878dcde648d53d16168218a2f181c3_205_0.png)

Fig. 9.2. The impossible situation: no automaton with the behaviour of $\mathcal{A}$ can be of polynomial size.

$^\dagger n^\alpha$ is exponentially larger than $\left(\frac{3n}{4}\right)^n$ because $\frac{\left(\frac{3n}{4}\right)^n}{n^\alpha} = \left(\frac{3}{4}\right)^n$.

Formally:

Let r() be any polynomial. There exists n such that given any DFA A with r(n) states,
- either $\exists w \in E_n : w \notin L(A)$,
- or $\exists w \in I_n : w \notin L(A)$.

To prove this we make three claims:

### **Claim 1.** $\forall w \in \Sigma^n, \exists c < 1 : |\{x \in \Sigma^n : d_{Hamming}(x, w) \le \frac{n}{4}\}| < 2^{cn}$. From this it follows that there are fewer than $2^{cn}$ strings close to w.

### **Claim 2.** Given any polynomial r(), there exists n such that if A is a complete DFA of size less than r(n) with $I_n \subseteq L_A$ and $q_i$ is any state of A, then $\exists x, y \in \Sigma^n, d_{Hamming}(x, y) > \frac{n}{4}$ such that $\delta(q_i, x) = \delta(q_i, y)$.
The reason for this is that there are $2^n$ strings of size n and since the DFA is complete, given any state $q_i$ there is another state $q_j$ reached by at least $\frac{2^n}{r(n)}$ strings. And since $\frac{2^n}{r(n)} > 2^{cn}$, then necessarily two of these strings are at distance at least $\frac{n}{4}$ from each other.

### **Claim 3.** Let A be a DFA of size less than r(n) such that $I_n \subseteq L_A$. Then $L_A \cap E_n \neq \emptyset$. Indeed from Claim 2, $\exists x_1, y_1 \in \Sigma^n, d(x_1, y_1) > \frac{n}{4}$ and $\delta(q_i, x_1) = \delta(q_i, y_1)$. Then $\delta(q_i, x_1 x_1) = \delta(q_i, x_1 y_1) = q_1$. By induction, $\forall i, \exists x_i, y_i \in \Sigma^n, d_{Hamming}(x_i, y_i) > \frac{n}{4}$ such that $\delta(q_{i-1}, x_i) = \delta(q_{i-1}, y_i)$. Therefore $\delta(q_{i-1}, ..., x_i) = \delta(q_{i-1}, x_i y_i) = q_i$ Concluding: $\exists x_1, ..., x_n, y_1, ..., y_n \in \Sigma^n$, with $\forall i \le n d_{Hamming}(x_i, y_i) > \frac{n}{4}$ such that $\delta(q_i, x_1 x_1 x_2 x_2 ... x_n x_n) = \delta(q_i, x_1 x_1 x_2 x_2 ... x_n y_n)$. And since $x_1 x_1 x_2 x_2 ... x_n x_n \in I_n \subseteq L_A$ then $x_1 y_1 x_2 y_2 ... x_n y_n \in L_A$.

### **Corollary 9.3.2** $\mathcal{DFA}(\Sigma)$ cannot be polynomially identified in the limit with a polynomial number of prediction errors when learning from an informant.

**Proof [sketch]** A prediction error (see Definition 7.3.4, page 155) is made when the new string is inconsistent with the current hypothesis. If we could make only a polynomial number of prediction errors we could deduce an algorithm that identifies with a polynomial number of strong equivalence queries.

## 9.4 PAC active learning results

There is a general agreement that equivalence queries play the same part as a structurally complete sample (all rules of the grammar are exercised), but also as the error parameter $\epsilon$ in PAC learning. The idea therefore is to use the learning algorithm LSTAR but replace the equivalence queries by sampling: if on a random sample the target automaton and the hypothesis automaton coincide, then (with high confidence) the error, if any, must be very low.
