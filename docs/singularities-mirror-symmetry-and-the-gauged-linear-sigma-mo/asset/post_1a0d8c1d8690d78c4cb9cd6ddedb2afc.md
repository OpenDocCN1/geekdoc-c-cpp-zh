

where \( t(\psi) = \sum_{k=0}^\infty \sum_{i=1}^N t_{k,i} v^k \phi_i, \{t_{k,i}\} (1 \le i \le N, k \ge 0) \) are formal variables, and

\(\Lambda^l_{g,n}(a_1, \dots, a_n) := \sum_{l=0}^\infty \frac{1}{l!} \Lambda_{g,n+l}(a_1, \dots, a_n, t, \dots, t)\)

is a deformation of the CohFT depending on the choice of a parameter \( t \in H \). The total ancestor potential is identified with an element of the Fock space via the so-called dilaton shift

\( t_{k,i} = q_{k,i} + \delta_{k,1}c_1, \)

where \( 1 = \sum_{i=0}^N c_i \phi_i \).

Let us fix a basis \(\{\phi_i\}_{j=1}^N\) of \( H \) and define

(4.1) \( v_i := \mathbf{i} \text{Mir}^{-1}(\phi_i), \quad \omega := \mathbf{i} \text{Mir}^{-1}(1) \in \Gamma(\Sigma, \mathbb{F}). \)

Put

\( P = \bigoplus_{1 \le i \le N} \bigoplus_{k=0}^\infty \mathbb{C}v_i z^{-k-1} \subset \widehat{\mathbb{H}}(f_Q, \mathbb{C}). \)

Then we have the following mirror symmetry theorem.

### THEOREM 4.1 ([9]). The subspace \( P \) is a homogeneous opposite subspace for which \( \partial_P \) is a Hodge grading operator and

\(\mathcal{A}_{\omega,v}(h, \mathbf{q}) = \mathcal{A}^Y_{\tau_{w,q}}(h, \mathbf{q}),\)

where \( q = e^{\tau_0(Q)} \).

## 5. The quartic example

The main goal in this section is to show on an example that the basis \( v = (v_1, \dots, v_N) \) used in our mirror Theorem 4.1 can be computed explicitly in terms of hypergeometric functions. Furthermore, this allows us to extend analytically the total ancestor potential for all \( Q \in \Sigma \) and to obtain explicit formulas for the corresponding monodromy transformations.

### 5.1. Good basis via Birkhoff factorization.

DEFINITION 5.1. A set of vectors in \(\widehat{\mathbb{H}}(f, \mathbb{C})\) is said to be a *good basis* if they form the basis of \(\sigma_P(Q_J) \cap \widehat{\mathbb{H}}(f, \mathbb{C})\) for some homogeneous opposite subspace \( P \) such that \(\sigma_P(\tau_J^{\ge a}) \subset \widehat{\mathbb{H}}^{\ge a}\) (i.e. the section \(\sigma_P\) is compatible with the Kashiwara–Malgrange filtration).

Let \(\phi = (\phi_1, \dots, \phi_N)\) and \(\varphi = (x^{\beta n} dx/Q, \dots, x^{\beta n} dx/Q)\) be row vectors whose entries form bases respectively of \( H \) as a \(\mathbb{C}\)-vector space and of \(\widehat{\mathbb{H}}_+(f_Q, \mathbb{C})\) as a \(\mathbb{C}[[z]]\)-module. Here, \(\beta_i = (\beta_{i,1}, \dots, \beta_{i,n})\) are multi-indices and we abbreviated

\( x^{\beta_1} := x_1^{\beta_{1,1}} \cdots x_n^{\beta_{1,n}}, \quad d\mathbf{z} := dx_1 \wedge \cdots \wedge dx_n. \)

By definition the mirror map has the form

\(\text{Mir}(\varphi) = \phi S(\tau, 1, -z) I(Q, z),\)

where, slightly abusing the notation we denoted by \( S(\tau, 1, -z) \), the matrix representing the operator series \( S(\tau, 1, -z) \) in the basis \(\phi\) and \( I(Q, z) \) is a \( N \times N \) matrix whose \( (i, j) \) entry is the coefficient in front of \(\phi_i\) in \( I^j(Q, z).\)

Let \( v = (v_1, \dots, v_N) \) be the row vector whose entries are given by the mirror map (see formula (4.1)). These vectors provide a *good basis* for the twisted de Rham cohomology group $\hat{\mathbb{H}}_1(f_Q, \mathbb{C})$. By definition, $v = \varphi A(Q, z)$ where $A(Q, z)$ is a $N \times N$ matrix whose entries are in $\mathbb{C}[[z]]$, and

$I\varphi = \text{Mir}(\varphi) A(Q, z) = \varphi S(\tau, 1, -z) I(Q, z) A(Q, z)$.

Therefore, we get

(5.1) $I(Q, z)^{-1} = -i A(Q, z) S(\tau, 1, -z)$.

Note that $I(Q, z)$ is a matrix that is given explicitly in terms of the $I$-functions, i.e., it is a matrix whose entries are some explicitly given hypergeometric series. The above formula (5.1) allows us to find both matrices $A$ and $Q$ by computing the Birkhoff factorization of the matrix $I(Q, z)^{-1}$. Moreover, using degree reasons, one can prove that $A(Q, z)$ is polynomial in $z$. Therefore, the Birkhoff factorization can be performed not only perturbatively but, in fact, we can get explicit closed formulas in terms of the generalized hypergeometric functions.

### 5.2. Good basis for the quartic.

In this section we would like to give the good basis $v$ for the case when $d_1 = d_2 = d_3 = d_4 = 1/4$. This is the case when our orbifold $Y$ is a quotient of the quartic K3-surface by a finite group. The computations are very long, so here we only give the final answer. The details will appear elsewhere.

Let us fix a set of monomial holomorphic forms $x^{\beta_i} dx/Q$ ($1 \le i \le N = 81$). We split the indices $\beta_i$ into blocks which fall into one of the following four types:

- (o) $\{(0, 0, 0, 0), (1, 1, 1, 1), (2, 2, 2, 2)\}$.
- (n) All permutations of $\{(n, 0, 0, 0), (n+1, 1, 1, 1)\}$, where $1 \le n \le 3$.
- (m,n) All permutations of $\{(n, n, 0, 0), (0, 0, 4-n, 4-n)\}$, where $1 \le n \le 2$.
- (m,n) All permutations of $\{(m, m, 0, 0)\}$, where $1 \le m \neq n \le 3$.

Put $D = Q\partial_Q Q - Q^2\partial_Q + Q$, $h_k^{(a)} = 1 + \frac{1}{2^k} + \dots + \frac{1}{k^k}$ ($a = 1, 2$). The formulas for $I^{\beta_i}(Q, z)$ are the following:

Type (0). We have:

$I^{(0,0,0)}(Q, z) = f_{0;1}(Q) + f_{0;2}(Q)z^{-1} + f_{0;3}(Q)z^{-2}/2,$
$I^{(1,1,1,1)}(Q, z) = zDI(Q, z),$
$I^{(2,2,2,2)}(Q, z) = (zD)^2 I(Q, z),$

where

$f_{0;1}(Q) = 1 + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k},$
$f_{0;2}(Q) = \log Q + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k} (\log Q + h_{4k}^{(1)} - h_k^{(1)}),$
$f_{0;3}(Q) = (\log Q)^2 + \sum_{k=1}^{\infty} \frac{(4k)!}{(k!)^4} Q^{4k} \left( (\log Q + h_{4k}^{(1)} - h_k^{(1)})^2 - h_{4k}^{(2)} + \frac{1}{4} h_k^{(2)} \right).$

The functions $f_{0;1}, f_{0;2},$ and $f_{0;3}$ are solutions to the 3rd order Picard-Fuchs equation

$(Q\partial_Q)^3 f = 4^4 Q^4 (Q\partial_Q + 1)(Q\partial_Q + 2)(Q\partial_Q + 3)f,$

satisfying the quadratic relation $f_{0;2}^2 = f_{0;1} f_{0;3}$. The equation $\text{Im}(4^4 Q^4) = 0$ defines 4 lines that split $\Sigma = \mathbb{C} \setminus \{0, \pm \frac{1}{4}, \pm \frac{i}{4}\}$ into 8 sectors. One can check that

the above generalized hypergeometric equation is a symmetric square of a Gauss hypergeometric equation and that the function \(\tau_0(Q) := f_{0;2}(Q)/f_{0;1}(Q)\) coincides with the corresponding Schwarz triangular map. Furthermore, \(\tau_0(Q)\) is a multi-valued analytic function on \(\Sigma\) and its restriction to each of the 8 sectors defined above consists of a set of holomorphic branches. The various holomorphic branches map the 8 sectors of \(\Sigma\) into hyperbolic triangles that provide a triangulation of the half-plane

(5.2) \(\mathbb{H}_0 := \{\tau_0 \in \mathbb{C} \mid \text{Re}(\tau_0) < 0\}.\)

We refer to [21] for some background on the Schwarz triangular map.

The part of the good basis corresponding to the Type (0) block takes the form

\(v_{0,0,0,0} = dx/(Qf_{0;1}),\)
\(v_{1,1,1,1} = \left(x_1 \cdots x_4 - z\phi(Q)\right) \left(1 - 4^4 Q^4\right)^{1/2} dx/Q^3,\)
\(v_{2,2,2,2} = \left((x_1 \cdots x_4)^2 - z \left(\frac{2Q}{1 - 4^4 Q^4} + \phi(Q)\right) x_1 \cdots x_4 + \frac{z^2}{2} \left(\frac{Q^2}{1 - 4^4 Q^4} + \phi(Q)^2\right)\right) \times \left(1 - 4^4 Q^4\right) f_{0;1} dx/Q^3,\)

where \(\phi(Q) = Df_{0;1}/f_{0;1}\).

Type (n): \(1 \le n \le 3\). We have

\(I^{(n,0,0,0)}(Q,z) = f_{n;1}(Q) \mathbf{1}_{(n,0,0,0)} + f_{n;2}(Q) z^{-1} \mathbf{1}_{(n,0,0)}\)
\(I^{(n+1,1,1,1)}(Q,z) = z Q \partial_Q Q I^{(n,0,0,0)}(Q,z),\)

where

\(f_{n;1} = 1 + \sum_{k=1}^\infty \frac{(4k)!}{(k!)^4 \prod_{i=1}^3 (i-n/4)} Q^{4k}\)
\(f_{n;2} = \log Q + \sum_{k=1}^\infty \frac{(4k)!}{(k!)^4 \prod_{i=1}^3 (i-n/4)} Q^{4k} \left( \log Q + h_{4k}^{(1)} - \frac{3}{4} h_k^{(1)} - \left( \frac{1}{4-n} + \cdots + \frac{1}{4k-n} \right) \right).\)

After the substitution \(x = 4^4 Q^4\), the above two functions become solutions to the hypergeometric equation

\(x(1-x)\partial_x^2 f + (c - (a+b+1)x)\partial_x f - abf = 0,\)

with parameters \(a = 1-i/4, b = 1+j/4, \text{and } c = 1, \text{where } \{i,j\} = \{1,2,3\} - \{n\}.\) Similarly to the previous case, the holomorphic branches of the Schwarz map \(\tau_n(Q) := f_{n;2}(Q)/f_{n;1}(Q)\) will map the 8 sectors of \(\Sigma\) into hyperbolic triangles that provide a triangulation of the half-plane

(5.3) \(\mathbb{H}_n := \{\tau_n \in \mathbb{C} \mid \text{Re}(\tau_n) < -a_n\},\)

where \(a_n = \frac{3}{4} \ln 2\) for \(n=1,3\) and \(a_2 = \frac{1}{2} \ln 2\).

For the good basis we get

\(v_{n,0,0,0} = dx/(Qf_{n;1})\)
\(v_{n+1,1,1,1} = (x_1^{n+1} x_2 x_3 x_4 - z\phi_n(Q)x_1^n) \frac{f_{n;1} dx}{Q \det(I_n)},\)

where \(\phi_n(Q) = Df_{n;1}/f_{n;1}\) and \(\det(I_n) = f_{n;1}(Df_{n;2}) - f_{n;2}(Df_{n;1})\).

