Disclaimer: These notes have not been subjected to the usual scrutiny reserved for formal publications.

# 15.1 Lovasz Local Lemma

Definition 15.1 For events $\mathcal{E}$ and $\mathcal{F}$, $\mathcal{E}$ is mutually independent of $\mathcal{F}$ if:

Pr($\mathcal{E}|\mathcal{F}$) = Pr($\mathcal{E}$).

Moreover, for a set of events $(\mathcal{F}_i) = \{\mathcal{F}_1, \mathcal{F}_2, \cdots, \mathcal{F}_l\}$, then $\mathcal{E}$ is mutually independent of the set $(\mathcal{F}_i)$ if for all subsets $\mathcal{F} \subset (\mathcal{F}_i) = \{\mathcal{F}_1, \mathcal{F}_2, \cdots, \mathcal{F}_l\}$,

Pr($\mathcal{E}|\mathcal{F}$) = Pr($\mathcal{E}$).

Definition 15.2 We denote good event as $\mathcal{G}$, for example, in k-SAT problem f, $\mathcal{G}$ is event that f is satisfied by random assignment. If Pr($\mathcal{G}$) > 0, then f is satisfiable. In k-SAT, $\mathcal{G} = \cap_{i=1}^m \mathcal{G}_i$, where $\mathcal{G}_i$ is clause i is satisfied. Given that Pr($\mathcal{B}_i$) $\le p < 1$, where $\mathcal{B}_i = \overline{\mathcal{G}_i}$, and $\mathcal{G}_i$'s are independent, we have that

Pr($\mathcal{G}_i$) $\ge 1 - p$

# 15.1.1 Lemma1

Lemma 15.3 For Ek-SAT (=CNF) problem f, where clause has size k. With random assignment ($p = \frac{1}{2}$, and $e(d+1)p \le 1$ where $d \ge e$), if no variable appears in more than $\frac{2^{k-3}}{k}$ clauses, then $\mathcal{F}$ is satisfiable.

Observation: Let $\mathcal{G}_i$ be the i-th clause being satisfied, and $\mathcal{B}_i = \overline{\mathcal{G}_i}$ be the i-th clause not being satisfied. We have

Pr($\mathcal{B}_i$) = $2^{-k}$

and

$d \le k \times \frac{2^{k-2}}{k} = 2^{k-2}$

therefore, we have

Pr($\mathcal{B}_i$) = $2^{-k} = \frac{1}{4d} \le p \le \frac{1}{e(d+1)}$.

# 15.1.2 Lemma2

Lemma 15.4 $\forall S \subset \{1, 2, \cdots, n\}$, if $e(d+1)p \le 1$, then Pr($\mathcal{B}_i | \cap_{j \in S} \mathcal{G}_j$) $\le \frac{1}{d+1}$. That is, Pr($\mathcal{G}_i | \cap_{j \in S} \mathcal{G}_j$) $\ge 1 - \frac{1}{d+1}$.

Proof: We prove this lemma by using the principle of mathematical induction. The induction here is applied on the size (cardinality) of the set S. Let m = |S|. Base case m = 0: Obviously, we have that Pr($\mathcal{B}_i$) $\le p \le \frac{1}{e(d+1)} \le \frac{1}{d+1}$.