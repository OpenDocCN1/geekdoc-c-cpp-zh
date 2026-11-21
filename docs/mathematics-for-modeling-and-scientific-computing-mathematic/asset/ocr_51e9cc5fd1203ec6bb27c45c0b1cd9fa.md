with $\ell_k = \frac{d^k \ell_0}{dx^k}$. Furthermore, assumptions [A3.1] also imply that

$\max \{ \|\xi_k\|_{C^0}, k \in \{0, \dots, r+1\} \} = 1 \quad \text{and} \quad \|\ell_0\|_{C^0} = 0,$

which leads to a contradiction. We conclude from this that ii) is also satisfied.

Lemma A3.2 thus implies that there exists $C > 0$, such that for all $g \in C^{r+1}([0, 1])$, we have

$|I[g] - I_M[g]| \le C \left\| \frac{d^{r+1}g}{dx^{r+1}} \right\|_{C^0}.$

Returning to the notation of section A2, we apply this inequality to $g(x) = f(\xi_j + xh_{j+1/2})$ noting that

$\frac{d^{r+1}g}{dx^{r+1}}(x) = h_{j+1/2}^{r+1} \left( \frac{d^{r+1}f}{dx^{r+1}} \right)(\xi_j + xh_{j+1/2}).$

We deduce from this the evaluation of the error

$|I[f] - \mathscr{I}_h[f]| \le \sum_{j=1}^n h_{j+1/2}^{r+1} (\xi_{j+1} - \xi_j) C \left\| \frac{d^{r+1}f}{dx^{r+1}} \right\|_{C^0} \le h^{r+1} C(b-a) \left\| \frac{d^{r+1}f}{dx^{r+1}} \right\|_{C^0}.$

# - Poincaré inequalities:

Over the domain $[0, L]$, we consider $E = H^1([0, L])$, $F = G = L^2([0, L])$, $A = \frac{d}{dx}$, $B = \mathbb{I}$, the canonical embedding (which is compact according to the Rellich-Kondrachov theorem) and the operator

$L : u \in H^1([0, L]) \longmapsto u - \frac{1}{L} \int_0^L u(y) \, dy \in L^2([0, L]).$

The analysis conducted for the Stokes problem allows us to establish property ii). We have $\text{Ker}(A) = \mathbb{P}_0 = \text{Ker}(L)$. It follows that there exists $C > 0$, such that for all $u \in H^1([0, 1])$, we have

$\left\| u - \frac{1}{L} \int_0^L u(y) \, dy \right\|_{L^2} \le C \left\| \frac{du}{dx} \right\|_{L^2}.$

This inequality can be seen as a version of the Poincaré inequality of lemma 2.2. We also use such a version for the analysis of the diffusion equation in the periodic framework of theorem 2.3 and we could use it to treat the case of the problem with Neumann conditions.