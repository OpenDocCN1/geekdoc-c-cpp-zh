Let \( E \subset \mathbb{R}^m \) and \( \phi : E \to \mathbb{R}^* \). The indicator \( \chi_E \) of \( E \) and the zero extension \( \bar{\phi} \) of \( \phi \) are defined by the formulae

```
\(\chi_E(x) := \left\{ \begin{array}{ll} 1 & \text{if } x \in E, \\ 0 & \text{if } x \in \mathbb{R}^m - E, \end{array} \right. \quad \bar{\phi}(x) := \left\{ \begin{array}{ll} \phi(x) & \text{if } x \in E, \\ 0 & \text{if } x \in \mathbb{R}^m - E, \end{array} \right.\)
```

respectively. The support of \( \phi \) is the set \(\text{spt } \phi := \text{cl}\{ \phi \neq 0 \}\).

Let \( \Omega \subset \mathbb{R}^m \) be an open set. The linear space of all \( \phi \in C(\Omega; \mathbb{R}^*) \) with \(\text{spt } \phi \in \Omega\) is denoted by \( C_c(\Omega; \mathbb{R}^*) \). The spaces \( C_c(\Omega) \), \( C_c^k(\Omega; \mathbb{R}^*) \), \( C_c^\infty(\Omega; \mathbb{R}^*) \), etc., are defined similarly. We always identify \( \phi \in C_c(\Omega; \mathbb{R}^*) \) with its zero extension \( \bar{\phi} \in C_c(\mathbb{R}^m; \mathbb{R}^*) \). This simple convention, which will cause no confusion, legitimizes the inclusions

```
\( C_c(U; \mathbb{R}^*) \subset C_c(\Omega; \mathbb{R}^*) \subset C_c^m(\mathbb{R}^m; \mathbb{R}^*), \\
C_c^k(U; \mathbb{R}^*) \subset C_c^k(\Omega; \mathbb{R}^*) \subset C_c^m(\mathbb{R}^m; \mathbb{R}^*) \\
(1.1.2) \)
```

where \( U \subset \Omega \) is an open set and \( k = 1, 2, \dots, \infty \).

Throughout this book, the ambient space is \( \mathbb{R}^n \) where \( n \ge 1 \) is a fixed integer. By \( \{e_1, \dots, e_n\} \) we denote the standard basis in \( \mathbb{R}^n \), i.e.,

```
\( e_i := (0, \dots, 1 \underset{i\text{-th place}}{\dots}, 0), \quad i = 1, \dots, n. \)
```

The projection in the direction of \( e_i \) is the linear map

```
\( \pi_i : x \mapsto \sum_{j \neq i} (x \cdot e_j) e_j : \mathbb{R}^n \to \mathbb{R}^n. \)
```

As the set \( \Pi_i := \pi_i(\mathbb{R}^n) \) is a linear subspace of \( \mathbb{R}^n \) with bases

```
\( e_1, \dots, e_{i-1}, e_{i+1}, \dots, e_n, \)
```

it is isomorphic to \( \mathbb{R}^{n-1} \). For each \( x \in \Pi_i \), the set \( \pi_i^{-1}(x) \) is isometric to \( \mathbb{R} \). Thus whenever convenient, we tacitly identify the space \( \Pi_i \) with \( \mathbb{R}^{n-1} \), and the set \( \pi_i^{-1}(x) \) with \( \mathbb{R} \). Note that if \( n=1 \), then \( \pi_1(x) = 0 \) for each \( x \in \mathbb{R}^1 \), and hence \( \pi_1(\mathbb{R}^1) = \{0\} \).

A cell in \( \mathbb{R}^n \) is the set \( A := \prod_{j=1}^n [a_j, b_j] \) where \( a_j < b_j \) are real numbers. If \( b_1 - a_1 = \dots = b_n - a_n \), the cell \( A \) is called a _cube_. A _figure_ is a finite, possibly empty, union of cells. A \( k \)-cube is a cube

```
\( \prod_{j=1}^n [i_j 2^{-k}, (i_j + 1) 2^{-k}] \)
```

where \( k \) and \( i_1, \dots, i_n \) are integers. The family of all \( k \)-cubes is denoted by \( \mathfrak{D}_k \), and the elements of the union \( \mathfrak{DC} := \bigcup_{k \in \mathbb{Z}} \mathfrak{D}_k \) are called _dyadic cubes_. A _dyadic figure_ is a finite, possibly empty, union of dyadic cubes. The family of all dyadic figures in \( \mathbb{R}^n \) is denoted by \( \mathfrak{DF} \).

At places we employ unspecified positive constants depending on certain parameters, such as the dimension \( n \). If \( \kappa \) is a constant depending _only_ on