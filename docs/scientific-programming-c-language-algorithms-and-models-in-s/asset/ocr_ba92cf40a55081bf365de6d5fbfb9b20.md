\(\phi_i(x_j) \equiv \delta_{ij}, \qquad (8.11)\)

where \(\delta_{ij}\), called the Kronecker symbol, is defined by the relation

\(\delta_{ij} = \begin{cases} 0 & \text{if } i \neq j, \\ 1 & \text{if } i = j. \end{cases}\)

The equation (8.11) fixes in this way the coefficients \(a_i\),

\(f(x_j) = L(x_j, \vec{a}) = \sum_{i=1}^n a_i \phi_i(x_j) = \sum_{i=1}^n a_i \delta_{ij} = a_j.\)

Again, thanks to the arbitrariness with which the functions \(\phi_i\) are defined, we can choose the following polynomials for them

\(\phi_i(x) \equiv \alpha \prod_{j \neq i} (x - x_j). \qquad (8.12)\)

This choice automatically satisfies the condition (8.11). Indeed, for each point \(x_j \neq x_i\) the value of the function \(\phi_i(x_j)\) is zero because at least one factor of the product is zero. Instead, for \(i = j\), we have

\(\phi_i(x_i) = \alpha \prod_{j \neq i} (x_i - x_j) \equiv 1 \Rightarrow \alpha = \prod_{j \neq i} \frac{1}{(x_i - x_j)}. \qquad (8.13)\)

By substituting (8.13) in (8.12) we have

\(\phi_i(x) = \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}.\)

In this way we have determined all the necessary parameters to build the interpolating polynomial \(L(x, \vec{a})\), called the *Lagrange polynomial*. By substituting the expressions of \(a_i\) and \(\phi_i\) in (8.10) we obtain the explicit expression of the Lagrange polynomial of degree \(n-1\) approximating the function \(f(x)\) in the best way:

\(L_{n-1}(x, \vec{a}) = \sum_{i=1}^n f(x_i) \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}. \qquad (8.14)\)