![](bbox=[0.18, 0.11, 0.82, 0.31])

Figure 2.7. Example of an admissible grid: the segment \(G_i G_j\) cuts the edge common to \(T_i\) and \(T_j\), at a right angle

# 2.4. Finite element approximations of elliptic equations

# 2.4.1. \(\mathbb{P}_1\) approximation in one dimension

The finite element (FE) method uses the variational formulation of problem [2.2]: we have seen that [2.2] leads to the relation

\(\lambda \int_0^1 u(x)\varphi(x) dx + \int_0^1 k(x) \frac{d}{dx}u(x) \frac{d}{dx}\varphi(x) dx = \int_0^1 f(x)\varphi(x) dx, \quad [2.28]\)

which is satisfied for all \(\varphi \in C^1([0,1])\), such that \(\varphi(0) = 0 = \varphi(1)\). The idea is to use a restricted class of such test functions \(\varphi\) that describe finite-dimensional vector space; we thus seek an approximation of the solution \(u\) as an element of that space. We continue to use a partition of \([0, 1]\)

\(x_0 = 0 < x_1 < ... < x_I < x_{I+1} = 1\)

and we use the notation

\(h_{i+1/2} = x_{i+1} - x_i, \quad h = \max \{h_{i+1/2}, \quad i \in \{0, ..., I\}\}.\)

We now define a finite-dimensional space meant to approximate the “natural” functional space for (2.28). This approximation space is given by

\(V_h = \{ \varphi \in C^0([0,1]), \quad \varphi(0) = 0 = \varphi(1), \quad \varphi|_{\mathscr{T}_j} \in \mathbb{P}_1 \text{ for all } j \in \{0, ..., I\} \}\)

where \(\mathscr{T}_j = [x_j, x_{j+1}]\) (note that \(\bigcup_{j=0}^I \mathscr{T}_j = [0, 1]\)) and \(\mathbb{P}_1\) denotes the set of polynomial of degree \(\le 1\).