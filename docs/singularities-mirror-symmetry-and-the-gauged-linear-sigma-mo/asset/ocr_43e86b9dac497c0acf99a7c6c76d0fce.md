# A lecture on holomorphic anomaly equations and extended holomorphic anomaly equations

Chiu-Chu Melissa Liu

# 1. Mirror symmetry for compact Calabi-Yau threefolds

Mirror symmetry relates the A-model on a compact Calabi-Yau threefold \(X\), defined in terms of the symplectic structure on \(X\), to the B-model on a mirror compact Calabi-Yau threefold \(Y\), defined in terms of the complex structure on \(Y\),

```
A-model \((X, \omega)\) \xleftrightarrow{\text{Mirror Symmetry}} B-model \((Y, \Omega)\)
```

where \(\omega\) is a Ricci flat Kähler form on \(X\) and \(\Omega\) is a holomorphic volume form (i.e. a nowhere vanishing holomorphic 3-form) on \(Y\).

The Hodge diamond of \(X\) is of the form

```
            1
        0       0
    0   h^{2,2}(X)   h^{1,2}(X)   0
1   h^{2,1}(X)   h^{1,1}(X)   h^{2,1}(X)   1 ?? No.
1.
0.
1.
```

The Hodge diamond of \(Y\) is of the same form. Let

```
\kappa := h^{1,1}(X) = h^{2,2}(X) = \dim H^2(X; \mathbb{C}) = \dim_{\mathbb{C}} \mathcal{M}_A,
```

where \(\mathcal{M}_A\) is the complexified Kähler moduli of \(X\). Then

```
\kappa = h^{2,1}(Y) = h^{1,2}(Y) = \dim H^1(Y, T_Y) = \dim_{\mathbb{C}} \mathcal{M}_B,
```

where \(\mathcal{M}_B\) is the moduli of complex structures on \(Y\).

# 2. A-model on compact Calabi-Yau threefolds

# 2.1. A-model topological closed strings: Gromov-Witten invariants.

Given a non-negative integer \(g\) and an effective curve class \(\beta\) in \(H_2(X; \mathbb{Z})\), let \(\overline{\mathcal{M}}_g(X, \beta)\) be the moduli space of genus \(g\) degree \(\beta\) stable maps to \(X\) (with no marked points). Note that \(\overline{\mathcal{M}}_g(X, \beta)\) is empty if \((g, \beta) = (0,0)\) or \((1,0)\). The