PROOF. By (1.5), the generating functions of twisted GW invariants are determined by those of the untwisted GW invariants. The coefficient of $q^d$ of the logarithm of the LHS of the equation in Corollary 1.3 has the single highest order term for $D$ as $\langle \rangle_{g,0,d}$ with a nonzero constant coefficient.

REMARK 1.4. We remark that the operator $\widehat{M(q)}$ involves differentiation with respect to $t$, denoted by $\widehat{R}$ in (1.3). One can only set $t_D = 0$ after the differentiation. Hence, one has to use $n \neq 0$ pointed GW invariants for $D$. However, as already explained, they are all explicitly determined by 0-points ones.

Secondly, one can formally rewrite (1.4) as

```
$$\mathcal{D}^D = (\mathcal{D}^{X_0})^{-1} \widehat{M}^{-1} \left( \mathcal{D}_{\mathbf{x}}^{\mathbf{x}} \left( \mathcal{D}^{X_\infty, \circ, +} \right)^{-1} \right).$$
```

When one restricts to the CY3 case with $t_D = 0$, $\mathcal{D}_{\mathbf{x}}^{\mathbf{x}}$ will apparently need to use more than \(e^{\sum_{g=0}^{h-1} P_g(q)}\) for the input, due to the extra insertions created by the differentiation in $\widehat{M}$. However, the differentiation in $\widehat{M}$ carries a degree in $q$, and the apparently extra information is actually in the lower order and, by induction, was already determined by (1.4).

# 1.3. Remarks on hypergraphs.

In a series of papers [10, 11], A. Givental devised a summation over _hypergraphs_ via the localization techniques. Initially spelled out for the case when the torus fixed points are isolated, this has been extended to more general cases, e.g., [8], which we will follow. See also [14, 18].

According to Givental's organizations of the localization in terms of the contributions from hypergraphs, there are only a *finite* number of hypergraphs for each genus. The above relation can be written in terms of finite hypergraphs. These hypergraphs are the decorated graphs of the dual graphs of strata in $\overline{M}_{g,0}$. The decoration assigns to each hypervertex a connected component of fixed loci, to which the torus fixed curve maps. The hyperedges are created by $\widehat{R}$ acting on a product of $\mathcal{D}^D$ and $\mathcal{D}^X$. The facts that $\widehat{R}$ is an exponential function of quadratic derivatives in (1.3) and $\mathcal{D}^X = \exp F^X$ creates hypergraphs via Wick's formula. Here, we use $Y$ to refer to a general variety independent of the context ($X, D$). The finiteness of the hypergraph in each power of $\hbar$, accounting for genus, has to do with the fact that the domain curves are connected. We very briefly sketch the graphs. The interested readers can consult [8, 10, 11, 18].

In the equivariant setting, as we are now, one can interpret the hypergraphs in terms of the fixed point localization. For simplicity, assume $g \ge 2$. The fixed point loci can be labeled by graphs, with vertices as either nodes or a connected union of irreducible components mapping to a connected component of the fixed loci $Y^T$. An edge connects two (not necessarily distinct) vertices if they intersect. (Contributions of fixed loci of $\overline{M}_{g,n}(Y, \beta)$ can be indexed by their images under $\text{st} : \overline{M}_{g,n}(Y, \beta) \to \overline{M}_{g,0}$. We call a vertex a _hypervertex_ if it stabilizes to an irreducible component of the stable $(g, 0)$ curve. The (necessarily genus zero) trees of vertices and edges which map to the intersecting points of hypervertices are called _hyperedges_. $^1$ A hypergraph is a connected graph consisting of hypervertices and hyperedges, with

$^1$ Here our terminology is different from that of [8, 10, 11] and is consistent with [18]. What we call vertices and edges here are called joints and legs, while hypervertices and hyperedges are called vertices and edges there.