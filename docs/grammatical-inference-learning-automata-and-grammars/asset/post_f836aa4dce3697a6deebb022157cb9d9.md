
number of different languages represented by encodings of size \( n \). Following this, in order to measure sizes we define the following quantities:

- \( |G| \) is the size of a grammar (related polynomially to \( |\langle G \rangle| \)),
- \( \langle \phi \rangle \) is the number of items in the first \( (\phi(0), \dots, \phi(n)) \) elements of a presentation (therefore \( n+1 \))
- \( |\phi_n| \) is the number of symbols in the first \( n+1 \) elements of a presentation (number of bits, in the case of a binary alphabet)
- \( |L| = \min \{ |G| : L(G) = L, G \in \mathcal{G} \} \). The 'size' of a language is the size of the smallest grammar of the considered class that can generate it.

Practically, this justifies the sizes proposed in Table 7.1 (page 145). The size of an automaton, whether deterministic or not, can be the number of states, the size of a pattern or of a rational expression can be its length, and the size of a context-free grammar can be the number of non-terminal symbols if the grammar is in quadratic normal form, or this number multiplied by the length of the longest right-hand side of a rule if not.

### 7.3.2 Counting only time

The question now is to define what *efficient* identification should mean. In computer science, "efficient" is usually linked with the polynomial complexity classes. But in the case of identification in the limit, there are several ways to count.

The first definition is by far too optimistic and can only be used on very limited classes of language with extremely precise presentations since the idea is to want to identify as soon as a polynomial quantity of information has been presented to the learner. It implies that all the necessary information is given early: this is a far too strong constraint. Indeed with no additional constraint if there are two languages which cannot be differentiated through one element of presentation, then it suffices to present that element an exponential (in the size of the largest language) number of times for no identification to take place. Again, we are considering the problem for a language class \( \mathcal{L} \), a grammar class \( \mathcal{G} \) and presentations which are functions in \( [\mathbb{N} \rightarrow \mathbf{X}] \).

> **Definition 7.3.1 (Overall polynomial time)** An algorithm \( \mathbf{A} \) is said to have **overall polynomial time** iff there exists a polynomial \( p() \) such that \( \forall G \in \mathcal{G}, \forall n \ge p(||G||), \forall \phi \in \text{Pres}(L(G)), \mathbb{L}(\mathbf{A}(\phi_n)) = \mathbb{L}(G) \).

The next definition just states that to produce its next hypothesis the algorithm only requires polynomial time. In this case what can happen is that any identifying algorithm can be transformed into a **polynomial update time** learner through the following trick. Let the learner not only compute its solution but also count the time it is using: if at step \( n \) the learner notices that the computation of the hypothesis takes too long (longer than the time allowed at that point), the learner returns the previous hypothesis. It will then continue its computation as soon as a new item of data is provided and it gives the learner an extra time allowance. In this case the moment at which convergence is reached will certainly be postponed, but identification in the limit is no problem.

**Definition 7.3.2 (Polynomial update time)** An algorithm A is said to have polynomial update time iff there is a polynomial p() such that, for every presentation \(\phi\) and every integer n, constructing \(H_n = A(\phi_n)\) requires \(O(p(||\phi||))\) time.

A curious alternative (discussed in Exercise 7.15) is to accept that the time can be polynomial in the size of the previous hypothesis (\(||A(f_{n-1})||\)) and the size of the new example (\(|f(n)|\)).

### 7.3.3 Counting the number of examples

An alternative to bounding the number of examples needed to identify is to bound the number of good examples a learner needs. A 'good example' is one a teacher would want to show the learner:

**Definition 7.3.3 (Polynomial characteristic sample)** A grammar class \(\mathcal{G}\) admits polynomial characteristic samples iff there exist an algorithm A and a polynomial p() such that \(\forall G \in \mathcal{G}, \mathfrak{CS} \subseteq X\),

\(||\mathcal{CS}|| \le p(||G||) \wedge\)
\(\forall \phi \in Pres(L(G)), \forall n \in N : CS \subseteq \phi_n \implies L(A(\phi_n)) = L(G).\)

Such a set CS is called a characteristic sample of G for A. If such an algorithm A exists, we say that A identifies G in the limit in CS polynomial time.

What is implied is that there is a sufficiently small set (of polynomial size), called the characteristic sample, or sometimes the teaching sample, which, when included in a presentation, makes the learner identify. We make a few additional points here:

- The first point is that the sample is only characteristic for a specific learner. The existence of a general characteristic sample (usually called a tell tale set) is also a question worth considering (see Exercise 7.6, page 169).
- The second point is that the size of the characteristic sample should be counted as a polynomial function of the number of bits needed to encode it. This is due to the possibility of being presented with very long strings. Therefore just counting the number of strings is not enough (see Exercise 7.7, page 169).
- If from an identification point of view having a characteristic sample of unmanageable size is clearly a problem, this is not so from a learning perspective: what is wrong with learning a logarithmically small grammar from a sample, one that would compress the data enormously?

### 7.3.4 Counting the number of implicit errors

In the above definitions, what causes problems and delay in identifying seems to be the presence of useless non-informative examples. An example that comes to reinforce the current hypothesis should perhaps not count negatively towards identification.

**Definition 7.3.4 (Implicit prediction errors)** Given a learning algorithm **A** and a presentation \(\phi\), **A makes an implicit prediction error (IPE)** at time \( n \) iff \(\mathbf{A}(\phi_{n-1}) \neq \phi(n)\).

An algorithm that changes its mind when the current hypothesis is seen as an error with the new presented element is said to be *consistent*.

Algorithm **A** makes a *polynomial number of implicit prediction errors* iff there is a polynomial \( p() \) such that, for each grammar \( G \) and each presentation \(\phi\) of \( L = \sqcup(G) \), \( |\{k \in \mathbb{N} : \mathbf{A}(\phi_k) \neq \phi(k+1)\}| \le p(||G||) \).

Combining ideas, one gets:

### **Definition 7.3.5** An algorithm **A** identifies a class \(\mathcal{G}\) in the limit in **IPE-polynomial time** iff

- **A** identifies \(\mathcal{G}\) in the limit,
- **A** has polynomial update time,
- **A** makes a polynomial number of implicit prediction errors.

Note that neither condition is implied by the other two.

### 7.3.5 Counting the number of mind changes

A nice alternative to counting the number of errors is that of counting the number of changes of hypothesis one makes. On its own, this is meaningless (why change?), but if combined with identification in the limit the definition makes sense:

**Definition 7.3.6 (Polynomial number of mind changes)** Given a learning algorithm **A** and a presentation \(\phi\), we say that **A changes its mind at time** \( n \) iff \(\mathbf{A}(\phi_n) \neq \mathbf{A}(\phi_{n-1})\).

An algorithm that never changes its mind when the current hypothesis is consistent with the new presented element is said to be *conservative*.

Algorithm **A** makes a *polynomial number of mind changes* (MCS) iff there is a polynomial \( p() \) such that, for each grammar \( G \) and each presentation \(\phi\) of \( L = \sqcup(G) \), \( |\{k \in \mathbb{N} : \mathbf{A}(\phi_k) \neq \mathbf{A}(\phi_{k+1})\}| \le p(||G||) \).

Combining ideas, one gets:

### **Definition 7.3.7** An algorithm **A** identifies a class \(\mathcal{G}\) in the limit in **MC-polynomial time** iff

- **A** identifies \(\mathcal{G}\) in the limit,
- **A** has polynomial update time,
- **A** makes a polynomial number of mind changes.

Here also, neither condition is implied by the two others.

Finally, it is easy to see that a consistent algorithm makes at least as many mind changes than implicit prediction errors, whereas a conservative algorithm makes at least as many implicit prediction errors as mind changes. So we deduce the following theorem:
