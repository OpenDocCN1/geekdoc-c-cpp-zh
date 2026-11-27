is a holomorphic function on \( U \). The non-holomorphic section \( \mathcal{F}_g(z, \bar{z}) \) satisfies the following Holomorphic Anomaly Equation (BCOV [4]):

```
(4.3) 
\[ \bar{\partial}_{\mathcal{F}} \mathcal{F}_g = \frac{1}{2} \mathcal{C}^{jk} \left( D_j D_k \mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop I_1 \sqcup I_2 = \underline{n}} D_I \mathcal{F}_{g_1} D_K \mathcal{F}_{g_2} \right). \]
```

More precisely, we have

```
\[ DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \in \Gamma(\mathcal{M}_B, (T^*\mathcal{M}_B)^{\otimes 2} \otimes \mathcal{L}^{4-2g}), \]
\[ \mathcal{C} \in \Omega^{0,1}(\mathcal{M}_B, (T\mathcal{M}_B)^{\otimes 2} \otimes \mathcal{L}^{-2}), \]
```

where \( \mathcal{C} \) is defined by Equation (4.2). Using the natural pairing between \( T\mathcal{M}_B \) and \( T^*\mathcal{M}_B \), we obtain

```
\[ \mathcal{C} \circ \left( DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \right) \in \Omega^{0,1}(\mathcal{M}_B, \mathcal{L}^{2-2g}). \]
```

With the above notation, the Holomorphic Anomaly Equation (4.3) can be rewritten in the following coordinate-free form:

```
(4.4) 
\[ D''\mathcal{F}_g = \frac{1}{2} \mathcal{C} \circ \left( DD\mathcal{F}_{g-1} + \sum_{g_1+g_2=g \atop g_1+g_2=g} D\mathcal{F}_{g_1} \otimes D\mathcal{F}_{g_2} \right). \]
```

# 4.5. B-model topological open string and the extended holomorphic anomaly equation.

Let

```
\[ \Delta_{ij} := D_j D_i \mathcal{F}_{(0,1)} \]
```

be the second covariant derivatives of the disk potential, and define

```
\[ \Delta^i_j := g^{i\bar{k}} \overline{\Delta_{ki}}. \]
```

Then

```
\[ \Delta^i_{\bar{j}} d\bar{z}^{\bar{j}} \otimes \frac{\partial}{\partial z_j} \in \Omega^{0,1}(\mathcal{M}_B, T\mathcal{M}_B \otimes \mathcal{L}^{-1}). \]
```

If \( h > 0 \) and \( 2g - 2 + h > 0 \), then

```
\[ \mathcal{F}_{(g,h)}(z, \bar{z}) \in \Gamma(\mathcal{L}^{2g-2g-h}). \]
```

The limit

```
\[ \hat{F}_{(g,h)}(z) = \lim_{\bar{z} \to \infty} (w^h)^{2g-2+h} \mathcal{F}_{(g,h)}(z, \bar{z}) \]
```

is a holomorphic function on \( U \). The non-holomorphic section \( \mathcal{F}_{(g,h)}(z, \bar{z}) \) satisfies the following Extended Holomorphic Anomaly Equation (Walcher [15])

```
(4.5) 
\[ \bar{\partial}_{\mathcal{F}} \mathcal{F}_{(g,h)} = \frac{1}{2} \mathcal{C}^{jk} \left( D_j D_k \mathcal{F}_{g-1,h} + \sum'_{g_1+g_2=g \atop h_1+h_2=h} D_I \mathcal{F}_{g_1,h_1} D_K \mathcal{F}_{g_2,h_2} \right) - \Delta^i_j D_j F_{g,h-1}, \]
```

where the sum \( \sum' \) excludes the unstable case \( (g_i, h_i) = (0, 0), (0, 1) \), and the last term on the RHS corresponds to the cases \( (g_1, h_1) = (0, 1) \) or \( (g_2, h_2) = (0, 1) \).