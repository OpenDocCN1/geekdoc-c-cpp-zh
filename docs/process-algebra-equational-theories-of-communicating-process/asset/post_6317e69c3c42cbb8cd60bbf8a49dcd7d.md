
$C(T_1)$. It needs to be proven that all pairs in $R$ satisfy the transfer conditions of Definition 3.1.10 (Bisimilarity). These conditions trivially hold for all pairs $(p, p)$ with $p$ a closed $\Sigma_1$-term. This means that only elements of $R$ of the form $(a(p, s(q)), s(a(p, q)))$ with $p, q$ in $C(T_1)$ need to be considered. Assume that $(a(p, s(q)), s(a(p, q)))$ is such an element.

- (i) Assume that $a(p, s(q)) \xrightarrow{l} r$ for some $r \in C(T_1)$. Inspection of the deduction rules given in Example 3.2.1 and the fact that $s(q) \xrightarrow{l} q$ show that necessarily $r \equiv a(p, q)$. Since also $s(a(p, q)) \xrightarrow{l} a(p, q)$, the fact that $(a(p, q), a(p, q)) \in R$ proves that the first transfer condition is satisfied.

- (ii) Assume that $s(a(p, q)) \xrightarrow{l} r$ for some $r \in C(T_1)$. It easily follows from the deduction rules of Example 3.2.1 that $r \equiv a(p, q)$. Since also $a(p, s(q)) \xrightarrow{l} a(p, q)$ and $(a(p, q), a(p, q)) \in R$, also this transfer condition is satisfied.

- (iii) Assume that $a(p, s(q)) \downarrow$. Since $s(q)$ cannot terminate, this yields a contradiction. Thus, $a(p, s(q))$ cannot terminate, which means that the third transfer condition is trivially satisfied.

- (iv) Since also $s(a(p, q))$ cannot terminate, also the final transfer condition is satisfied, completing the proof. $\square$

Based on Proposition 2.3.9 (Soundness) and Definitions 2.3.15 (Equivalence classes) and 2.3.18 (Quotient algebra), the above theorem has two immediate corollaries. The second corollary shows that two closed $\Sigma_1$-terms that are derivably equal in theory $T_1$ are bisimilar.

## Corollary 3.2.10 (Soundness)
Let $s$ and $t$ be $\Sigma_1$-terms. If $T_1 \vdash s = t$, then $M_1 \models s = t$.

## Corollary 3.2.11 (Soundness)
Let $p$ and $q$ be closed $\Sigma_1$-terms. If $T_1 \vdash p = q$, then $p \simeq q$.

As mentioned, it can be shown that the model $M_1$ is ground-complete for theory $T_1$, and thus that two bisimilar closed $\Sigma_1$-terms are derivably equal in $T_1$. The proof of this completeness result needs two auxiliary properties. The first one states that a closed $\Sigma_1$-term that corresponds to a termination state is derivably equal to $0$. The second one states that a closed $\Sigma_1$-term $p$ that can make a step towards another closed term $q$ is derivably equal to $s(q)$. These two results are crucial in the ground-completeness result because they allow a reduction of the problem to basic $\Sigma_1$-terms as defined in Definition 2.2.10.

## Lemma 3.2.12
For any closed $\Sigma_1$-term $p$, $p \downarrow$ implies that $T_1 \vdash p = \mathbf{0}$.

Proof The proof goes via structural induction on $p$. Assume that $p \downarrow$.

- (i) Assume $p \equiv \mathbf{0}$. Obviously, $T_1 \vdash p = \mathbf{0}$, satisfying the property.

- (ii) Assume $p \equiv s(q)$ for some $q \in C(T_1)$. Since under this assumption not $p \downarrow$, the property follows trivially in this case.

- (iii) Assume $p \equiv \mathbf{a}(q, r)$ for some $q, r \in C(T_1)$. From $p \downarrow$ and the deduction rules in Example 3.2.1, it follows that $q \downarrow$ and $r \downarrow$. Induction gives that $T_1 \vdash q = \mathbf{0}$ and $T_1 \vdash r = \mathbf{0}$. Hence, $T_1 \vdash p = \mathbf{a}(q, r) = \mathbf{a}(\mathbf{0}, \mathbf{0}) \stackrel{\text{PA1}}{=} \mathbf{0}$, completing the proof in this case.

- (iv) Assume $p \equiv \mathbf{m}(q, r)$ for some $q, r \in C(T_1)$. From $p \downarrow$ and the deduction rules of Example 3.2.1, it follows that (a) $q \downarrow$ or (b) $r \downarrow$.

  - (a) Induction gives that $T_1 \vdash q = \mathbf{0}$. Hence, using Exercise 2.2.8 and the conservativity result of Proposition 2.2.17, $T_1 \vdash p = \mathbf{m}(q, r) = \mathbf{m}(r, q) = \mathbf{m}(\mathbf{0}, r) \stackrel{\text{PA3}}{=} \mathbf{0}$, completing this case.

  - (b) Induction gives that $T_1 \vdash r = \mathbf{0}$. Hence, $T_1 \vdash p = \mathbf{m}(q, r) = \mathbf{m}(q, \mathbf{0}) \stackrel{\text{PA3}}{=} \mathbf{0}$, completing also this final case.

## Lemma 3.2.13
For any closed $\Sigma_1$-terms $p$ and $p'$, $p \xrightarrow{1} p'$ implies that $T_1 \vdash p = s(p')$.

Proof The proof goes via structural induction on $p$. Assume that $p \xrightarrow{1} p'$.

- (i) Assume $p \equiv \mathbf{0}$. In this case $p \xrightarrow{1}$, so the property is satisfied.

- (ii) Assume $p \equiv s(q)$ for some $q \in C(T_1)$. Since $s(q) \xrightarrow{1} q$, it follows that $p' \equiv q$. Hence $T_1 \vdash p = s(q) = s(p')$, proving the property in this case.

- (iii) Assume $p \equiv \mathbf{a}(q, r)$ for some $q, r \in C(T_1)$. From $p \xrightarrow{1} p'$ and the deduction rules in Example 3.2.1, it follows that (a) $p' \equiv \mathbf{a}(q, r')$ with $r \xrightarrow{1} r'$ or (b) $p' \equiv q$ with $q \xrightarrow{1} q'$ and $r \downarrow$.

  - (a) Induction gives that $T_1 \vdash r = s(r')$. Hence, $T_1 \vdash p = \mathbf{a}(q, r) = \mathbf{a}(q, s(r')) \stackrel{\text{PA5}}{=} s(\mathbf{a}(q, r')) = s(p')$, completing this case.

  - (b) Induction gives that $T_1 \vdash q = s(q')$. Furthermore, Lemma 3.2.12 implies that $T_1 \vdash r = \mathbf{0}$. Hence, $T_1 \vdash p = \mathbf{a}(q, r) \stackrel{\text{PA1}}{=} \mathbf{a}(q, \mathbf{0}) \equiv q = s(q') = s(p')$, completing also this case.

- (iv) Assume \( p \equiv m(q, r) \) for some \( q, r \in C(T_1) \). From \( p \xrightarrow{1} p' \) and the deduction rules of Example 3.2.1, it follows that \( p' \equiv a(m(q, r'), q') \) with \( q \xrightarrow{1} q' \) and \( r \xrightarrow{1} r' \). Induction yields that \( T_1 \vdash q = s(q') \) and \( T_1 \vdash r = s(r') \). Hence, \( T_1 \vdash p = m(q, r) = m(q, s(r')) \stackrel{\text{PA}}{=} a(m(q, r'), q) = a(m(q, r'), s(q')) \stackrel{\text{PA}}{=} s(a(m(q, r'), q')) = s(p') \), completing the proof.

## Theorem 3.2.14 (Ground-completeness of \( T_1 \))
Theory \( T_1 \) is a ground-complete axiomatization of the model \( M_1 \), i.e., for any closed \( \Sigma_1 \)-terms \( p \) and \( q \), \( M_1 \models p = q \) implies \( T_1 \vdash p = q \).

**Proof** Assume \( M_1 \models p = q \). It must be shown that \( T_1 \vdash p = q \). In Example 2.2.13, it has been shown that each closed \( \Sigma_1 \)-term can be written as a basic \( \Sigma_1 \)-term, as defined in Definition 2.2.10. Thus, assume that \( p_1 \) and \( q_1 \) are basic \( \Sigma_1 \)-terms such that \( T_1 \vdash p = p_1 \) and \( T_1 \vdash q = q_1 \). It follows from Corollary 3.2.11 that \( p \leftrightarrow p_1 \) and \( q \leftrightarrow q_1 \). Since \( M_1 \models p = q \), also \( p \leftrightarrow q \). The fact that bisimilarity is an equivalence implies that \( p_1 \leftrightarrow q_1 \). Assuming that it can be shown that \( T_1 \vdash p_1 = q_1 \), it follows that \( T_1 \vdash p = p_1 = q_1 = q \), which is the desired result.

The proof that \( T_1 \vdash p_1 = q_1 \) under the assumption that \( p_1 \leftrightarrow q_1 \) is a structural-induction proof on the structure of \( p_1 \). Since \( p_1 \) is a basic term, only two cases need to be considered.

- (i) Assume \( p_1 \equiv 0 \). It follows both that \( T_1 \vdash p_1 = 0 \) and that \( p_1 \downarrow \). Since \( p_1 \leftrightarrow q_1 \), the third transfer condition of Definition 3.1.10 (Bisimilarity) yields that \( q_1 \downarrow \). Lemma 3.2.12 yields that \( T_1 \vdash q_1 = 0 \). Thus, \( T_1 \vdash p_1 = 0 = q_1 \), proving the desired property in this case.

- (ii) Assume \( p_1 \equiv s(r) \) for some basic \( \Sigma_1 \)-term \( r \). Then, \( p_1 \xrightarrow{1} r \). Lemma 3.2.13 yields that \( T_1 \vdash p_1 = s(r) \). Since \( p_1 \leftrightarrow q_1 \), the first transfer condition of Definition 3.1.10 (Bisimilarity) yields that \( q_1 \xrightarrow{1} s \) for some \( s \in C(T_1) \) such that \( r \leftrightarrow s \). In fact, it follows from the structure of basic terms that \( s \) must be a basic \( \Sigma_1 \)-term. Induction yields that \( T_1 \vdash r = s \). From \( q_1 \xrightarrow{1} s \) and Lemma 3.2.13, it follows that \( T_1 \vdash q_1 = s(r) \). Combining the results obtained so far gives \( T_1 \vdash p_1 = s(r) = s(q_1) \), proving the desired property also in this case.

The ground-completeness result has an immediate corollary that proves the claim that two bisimilar closed \( \Sigma_1 \)-terms are derivably equal in \( T_1 \).
