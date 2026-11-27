With this language, we can now write down a formula for the quasimap $I$-function. Because the formula expresses the $I$-function for $V//G$ in terms of the $I$-function for $V//T$ and the Weyl group, we call it an abelian/nonabelian correspondence for $I$-functions.

# THEOREM 8.2. [25] Let $G$ be a reductive algebraic group and let $T$ be a maximal torus of $G$. Suppose $G$ acts on a vector space $V$, and that the weights of the restriction of this action to $T$ are $\xi_1, \dots, \xi_n \in \chi(T)$. Then the coefficients of the $I$-function of $V//G$ satisfy

```
(8.1) \( I_\beta^{V//G}(z) = \sum_{\tilde{\beta} \to \beta} \left( \prod_\alpha \frac{\prod_{k=-\infty}^{\tilde{c}_1(L_\alpha)}(c_1(L_\alpha) + kz)}{\prod_{k=-\infty}^{-\tilde{c}_1(L_\alpha)}(c_1(L_\alpha) + kz)} \right) I_\beta^{V//T}(z) \)
```

where

```
(8.2) \( I_\beta^{V//T}(z) = \prod_{i=1}^n \frac{\prod_{k=-\infty}^{\tilde{c}_1(L_{\xi_i})}(c_1(L_{\xi_i}) + kz)}{\prod_{k=-\infty}^{\beta(\xi_i)}(c_1(L_{\xi_i}) + kz)} \)
```

The sum over all effective $\tilde{\beta}$ in $\tau^{-1}(\beta)$, the variable $\alpha$ runs over the roots of $G$, and the equality in (8.1) is equality after pulling both sides back to $H^*(A, \mathbb{Q})$.

The formula (8.2) for the coefficients of a toric $I$-function was originally given by Givental in [17] (note that the quasimap $I$-function differs from Givental's $I$-function by an exponential factor). Theorem 8.2 has natural generalizations to twisted and equivariant $I$-functions.

One application of this theorem is an abelian/nonabelian correspondence in quantum cohomology for a large class of targets. Indeed, for these targets, the correspondence was reduced to a correspondence of small $J$-functions in [10], and the wall-crossing result of [8] translates this to the relationship of small $I$-functions in Theorem 8.2. (A more general abelian/nonabelian correspondence theorem in quantum cohomology was proved using symplectic geometry by Gonzalez-Woodward in [19].) A second application, due to Kalashnikov [21], is to identify nonsingular Fano 4-folds by comparing their quantum periods, which are determined by their $I$-functions (this reference also provides an independent proof of Theorem 8.2 when the target is a quiver flag variety). Thirdly, the proof of Theorem 8.2 is very geometric, and so translates easily to the setting of K-theory, providing an analogous formula for the K-theoretic $I$-function. By providing explicit formulas for $I$-functions, Theorem 8.2 should facilitate the computation of examples in Gromov-Witten theory, and may lead to the discovery of new relationships.

We close this paper with a sketch of the proof of Theorem 8.2.

# SKETCH OF PROOF OF THEOREM 8.2. To compute the $I$-function coefficients $I_\beta^{V//G}(z)$ in (7.1), the key step is to identify the fixed locus $F_\beta$. In fact, connected components of $F_\beta$ are indexed by the isomorphism type of the principal bundle $\mathscr{P}$ of the quasimap, or equivalently by the Weyl orbits in $\tau^{-1}(\beta)$ (see Example 8.1). Choose representatives $\tilde{\beta}_i$ for these orbits and let $F_{\tilde{\beta}_i}$ represent the corresponding component of the fixed locus. As we did in Example 7.5 for Grassmannians, we can naively guess what variety $F_{\tilde{\beta}_i}$ should be.

Generalizing Example 4.3, a quasimap from $\mathbb{P}^1$ to $V//G$ may be written as a vector of homogeneous polynomials. If it is in $F_\beta$, then it has a unique basepoint at $[0:1]$, so we hope that we can choose the polynomials to be polynomials in $x$