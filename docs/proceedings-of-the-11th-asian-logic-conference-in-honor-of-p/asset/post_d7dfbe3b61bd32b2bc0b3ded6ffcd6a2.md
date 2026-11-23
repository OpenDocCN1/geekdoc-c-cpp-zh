
cube for each \( i \in \omega \) with \( |A_i| < \aleph_0 \). Then, as the sets \( A_i \) are uniformly computably enumerable, it is straightforward to see that the saturated model of \( T \) is computable. Also, as \( \{A_i : |A_i| < \aleph_0 \} \) is not \( S \)-limitwise monotonic, no nonsaturated model of \( T \) can be computable.

## 4. Relativized Limitwise Monotonicity

For many other applications of limitwise monotonicity in effective algebra and computable model theory, the notion needs to be relativized. In many of these cases, a relativized version of Theorem 2.2 is useful.

### Definition 4.1. A function \( F \) is a-limitwise monotonic if there is an a-computable approximation function \( f(\cdot, \cdot) \) such that, for all \( x \),

- (i) \( F(x) = \lim_s f(x, s) \).
- (ii) For all \( s \), \( f(x, s) \le f(x, s+1) \).

A set \( S \) is an a-limitwise monotonic set if it is the range of an a-limitwise monotonic function.

### Corollary 4.2. There is a \( \Delta^0_3 \) set \( A \) which is not \( \mathbf{0}' \)-limitwise monotonic.

Perhaps the most direct application of \( \mathbf{0}' \)-limitwise monotonicity is to linear orderings. In the same spirit as \( \zeta \)-representations (see Definition 1.1), we can define the *strong* \( \eta \)-representation of an infinite set \( S \) and the *weak* \( \eta \)-representation by replacing the order type \( \zeta \) with the order type \( \eta \). It is easy to see that the set of maximal block sizes is a \( \mathbf{0}' \)-limitwise monotonic set if the \( \eta \)-representation is computable, as \( \mathbf{0}' \) can decide if a pair of points form an adjacency. Partially answering a question of Downey (see [10]), Harris established the following.

### Theorem 4.3 (Harris [14]). A set \( S \) has a computable weak \( \eta \)-representation if and only if \( S \) is \( \mathbf{0}' \)-limitwise monotonic.

We will sketch the proof of Theorem 4.3. We begin with a result independently proven by Harris and Kach.

### Proposition 4.4 (Harris [14] and Kach [18]). A function \( F \) is \( \mathbf{0}' \)-limitwise monotonic if and only if there is a computable function \( g(\cdot, \cdot) \) such that \( F(n) = \liminf_s g(n, s) \).

Kach defined a set \( A \) to be a *limit infimum set* if there is a computable function \( g \) as in Proposition 4.4 with \( A \) the range of \( \liminf_s g(\cdot, s) \). Then Proposition 4.4 can be rephrased as a set \( A \) is a limit infimum set if and only if \( A \) is a \( \mathbf{0}' \)-limitwise monotonic set.

Proof of Proposition 4.4. Let $f$ witness that $F$ is $\mathbf{0}'$-limitwise monotonic. By the Limit Lemma, there is a computable function $h$ such that $f(n,s) = \lim_t h(n,s,t)$ for all $n$ and $s$. Fixing $n$, the idea is to view $h(n,0,t), h(n,1,t), \dots, h(n,t,t)$ as approximations to $F(n)$. We define $g(n,t)$ to be the maximum value of $h(n,j,t)$ for $j < i$, where $i$ is maximal so that $h(n,i,t) = h(n,i,t-1)$. It can be verified that $g$ is indeed a limit infimum approximation to $F$ with the property $F(n) = G(n) := \liminf_t g(n,t)$. \square

For the reverse direction, let $g$ witness that $F(n) = \liminf_s g(n,s)$. Defining $f(n,s)$ by $f(n,s) = \min\{g(n,t) : t \ge s\}$ yields an approximation function that is readily verified to be a $\mathbf{0}'$-limitwise monotonic approximation to $F$ with the property $F(n) = \lim_s f(n,s)$ where $F(n) := \liminf_t g(n,t)$. \square

Proof of Theorem 4.3. Via Proposition 4.4, we may fix a function $g$ witnessing that $S$ is limit infimum. Then, for each $n$, we will build a block of size $\liminf_s g(n,s)$ in stages, putting a dense ordering between the blocks. The action at stage $s+1$ depends on the relative sizes of $g(n,s)$ and $g(n,s+1)$: if $g(n,s+1) > g(n,s)$, we can add to the outside of the current $g(n,s)$ block so that it has size $g(n,s+1)$; and if $g(n,s+1) < g(n,s)$, we can remove the outside points and incorporate them into the adjacent interval of order type $\eta$. Independent of the relative sizes, we work towards making the endpoints limit points with the order type $\eta$ between adjacent blocks. \square

Analyzing the proof a bit more carefully, it is easy to see that the maximal blocks created appear in the same order (and thus with the same multiplicity) as given by $F$. Using Theorem 2.3, Harris was thus able to characterize the sets $S$ with a computable unique $\eta$-representation, i.e., any weak $\eta$-representation where the function $f$ in Definition 1.1 (with the order type $\eta$ replacing the order type $\zeta$) is injective.

### Corollary 4.5 (Harris [14]). A set $S$ has a computable unique $\eta$-representation if and only if $S$ is $\mathbf{0}'$-limitwise monotonic.

Another application of $\mathbf{0}'$-limitwise monotonicity in linear orderings concerns shuffle sums. Recall that the shuffle sum of a set $S$ is a linear ordering obtained by taking the rationals and replacing each element by a block of cardinality a member of $S$ in such a way that the blocks representing the members of $S$ occur densely.

### Theorem 4.6 (Kach [18]). The shuffle sum of a set $S$ is computable if and only if $S$ is $\mathbf{0}'$-limitwise monotonic.

Proof (Sketch). Via Proposition 4.4, again fix a function $g$ so that $S$ is the range of $\liminf_s g(\cdot, s)$. This time we build blocks of size $g(n, s)$ densely at every stage. Again, we increase or cut back the size of blocks depending on whether $g(n, s)$ increases or decreases. The only complication is that points which are removed cannot be so easily incorporated as in Theorem 4.3. Instead, new blocks will recycle these rejected points based on a priority ranking.

Part of the interest for understanding which shuffle sums are computable stems from an earlier result in computable model theory by Hirschfeldt, answering a question of Rosenstein (see [30]).

### Theorem 4.7 (Hirschfeldt [16]). There is a complete theory $T$ in the language of linear orders having a prime model and a computable model, but no computable prime model.

Proof. By Corollary 4.2, fix a set $S \subseteq \Sigma^0_2$ that is not $\mathbf{0}'$-limitwise monotonic. Let $T$ be the theory of the shuffle sum of the set $S$. Then the shuffle sum of $S$ is the prime model; however it is not computable as $S$ was not $\mathbf{0}'$-limitwise monotonic. On the other hand, the shuffle sum of $S$ with $\zeta$ is computable and is a model of $T$.

The earliest application of $\mathbf{0}'$-limitwise monotonicity to linear orderings seems to concern isomorphism types of initial segments (i.e., convex initial sets) of linear orderings. Initial segments of linear orderings can be extremely complex, as witnessed, for example, by the initial segment of order type $\omega_1^{CK}$ of the Harrison ordering $\omega_1^{CK}(1 + \eta)$. Of interest here is how complex the classical isomorphism type of an initial segment of a computable ordering can be to still be assured a computable presentation. For example, Rosenstein asked whether every $\Pi^0_2$ initial segment of a computable linear ordering is isomorphic to a computable linear ordering (see [30]). Rosenstein had already demonstrated that this could not be strengthened to $\Pi^0_3$ using index sets (like Feiner's Theorem, see [12]). From the other direction, Raw showed every $\Sigma^0_2$ initial segment of a computable linear ordering is isomorphic to a computable linear ordering (see [29]). This was improved by Ambos-Spies, Cooper, and Lempp to every $\Sigma^0_2$ initial segment of a computable linear ordering has a computable copy (see [1]). Coles, Downey, and Khoussainov closed the gap, answering Rosenstein's question, by exhibiting a computable linear ordering with a $\Pi^0_2$ initial segment not isomorphic to a computable linear ordering. The initial segment is an $\eta$-like linear order, i.e., the result of replacing every element of the rationals with a finite block.

### Theorem 4.8 (Coles, Downey, and Khoussainov [9]). A set \( S \subseteq \omega \) is \( \Sigma^0_3 \) if and only if there is a computable linear ordering \( \mathcal{L} \) of the form \( \mathcal{L} = A + \mathcal{B} \) with \( A \) an \( \eta \)-like linear order having maximal blocks of sizes exactly those numbers in \( S \) and \( \mathcal{B} \cong \omega^* \).

The proof of Theorem 4.8 requires a reasonably nontrivial \( \Pi^0_2 \) priority argument (see [9] for details). But, granted Theorem 4.8, we can deduce the following.

### Theorem 4.9 (Coles, Downey and Khoussainov [9]). There is a computable linear ordering with a \( \Pi^0_2 \) initial segment not isomorphic to a computable linear ordering.

Proof. By Corollary 4.2, there is a \( \Sigma^0_3 \) set \( S \) which is not a \( \mathbf{0}' \)-limitwise monotonic set. By Theorem 4.8, there is a computable linear ordering \( \mathcal{L} = A + \mathcal{B} \). Then \( \mathcal{A} \) is not computable (as an isomorphism type) as \( S \) was not \( \mathbf{0}' \)-limitwise monotonic. However, the set \( A \) is \( \Pi^0_2 \), being the set of points having infinitely many points to the right.

The last application within the context of linear orderings involves the complexity of subsets rather than the complexity of intervals. Kach and J. Miller used relativizations of limitwise monotonic functions to each degree \( \mathbf{0}^{(n)} \) for \( n \in \omega \) to prove the following result.

### Theorem 4.10 (Kach and J. Miller [19]). There is a computable non-well-ordered intrinsically computably well-ordered linear order, i.e., there is a computable non-well-ordered linear order for which no computable presentation has a computable subset of order type \( \omega^* \).

Though the proof of Theorem 4.10 is rather involved, the major idea is that \( \mathbf{0}^{(2n+1)} \) can approximate the value of \( F(n) \) in a linear ordering of the form \( \cdots + \omega^n \cdot F(n) + \cdots + \omega^2 \cdot F(2) + \omega \cdot F(1) + F(0) \) in a monotonic manner.

Despite all the discussed applications of relativized limitwise monotonic functions being in the context of linear orderings, Khisamiev first relativized limitwise monotonic functions in the context of reduced abelian p-groups.

### Theorem 4.11 (Khisamiev [22]). A reduced abelian p-group \( \mathcal{G} \) of length less than \( \omega^\omega \) (say of length at most \( \omega \cdot N \)) is computable if and only if there are functions \( F_0, F_1, \dots, F_{N-1} \) such that \( F_i \) is \( \mathbf{0}^{(2i)} \)-limitwise monotonic and \( u_{\omega \cdot i + n}(\mathcal{G}) = |\{x : F_i(x) = n\}| \).

Proof (Sketch). If \( \mathcal{G} \) has length less than \( \omega^2 \), (nonuniformly) fix elements \( g_1, g_2, \dots, g_N \) with the height of \( g_i \) being \( \omega \cdot i \). The oracle \( \mathbf{0}^{(2i)} \) is powerful
