# Lemma 2.

```
\(\delta(G_1||G_2,x^1,y^1)=\delta(G_1,x^1,y^1)+\delta(G_2,z^1,w^1)-c(x)-c(y)\)
\(\delta(G_1||G_2,x^1,y^{01})=\min \left\{ \begin{array}{l} \delta(G_1,x^1,y^{01})+\delta(G_2,z^1,w^{00})-c(x), \\ \delta(G_1,x^1,y^{00})+\delta(G_2,z^1,w^{01})-c(x), \\ \delta(G_1,x^1,y^{01})+\delta(G_2,z^1,w^{01})-c(x)-M(y,w) \end{array} \right\}\)
\(\delta(G_1||G_2,x^1,y^{00})=\delta(G_1,x^1,y^{01})+\delta(G_2,z^0,w^{00})-c(y)\)
\(\delta(G_1||G_2,x^0,y^1)=\min \left\{ \begin{array}{l} \delta(G_1,x^{01},y^1)+\delta(G_2,z^0,w^1)-c(y), \\ \delta(G_1,x^{00},y^1)+\delta(G_2,z^{01},w^1)-c(y), \\ \delta(G_1,x^{01},y^1)+\delta(G_2,z^{01},w^1)-c(y)-M(x,z) \end{array} \right\}\)
\(\delta(G_1||G_2,x^0,y^{00})=\min \left\{ \begin{array}{l} \delta(G_1,x^{01},y^{00})+\delta(G_2,z^{00},w^{00}), \\ \delta(G_1,x^{00},y^{00})+\delta(G_2,z^{01},w^{00}), \\ \delta(G_1,x^{01},y^{00})+\delta(G_2,z^{01},w^{00})-M(x,z) \end{array} \right\}\)
\(\delta(G_1||G_2,x^0,y^{01})=\min \left\{ \begin{array}{l} \delta(G_1,x^{01},y^{01})+\delta(G_2,z^{00},w^{01}), \\ \delta(G_1,x^{01},y^{00})+\delta(G_2,z^{00},w^{01})-M(y,w), \\ \delta(G_1,x^{01},y^{01})+\delta(G_2,z^{00},w^{00})-M(x,z), \\ \delta(G_1,x^{01},y^{01})+\delta(G_2,z^{01},w^{01})-M(x,z)-M(y,w), \\ \delta(G_1,x^{01},y^{00})+\delta(G_2,z^{01},w^{01})-M(x,z)-M(y,w), \\ \delta(G_1,x^{01},y^{00})+\delta(G_2,z^{00},w^{01}), \\ \delta(G_1,x^{00},y^{00})+\delta(G_2,z^{01},w^{01})-M(x,z), \\ \delta(G_1,x^{00},y^{01})+\delta(G_2,z^{01},w^{00}), \\ \delta(G_1,x^{00},y^{01})+\delta(G_2,z^{00},w^{01})-M(y,w), \\ \delta(G_1,x^{00},y^{01})+\delta(G_2,z^{01},w^{01})-M(y,w), \\ \delta(G_1,x^{00},y^{00})+\delta(G_2,z^{01},w^{01}) \end{array} \right\}\)
\(\delta(G_1||G_2,x^0,y^1)=\delta(G_1,x^{01},y^1)+\delta(G_2,z^0,w^1)-c(y)\)
\(\delta(G_1||G_2,x^{00},y^{00})=\delta(G_1,x^{00},y^{00})+\delta(G_2,z^{00},w^{00})\)
\(\delta(G_1||G_2,x^{00},y^{01})=\min \left\{ \begin{array}{l} \delta(G_1,x^{00},y^{00})+\delta(G_2,z^{00},w^{01}), \\ \delta(G_1,x^{00},y^{01})+\delta(G_2,z^{00},w^{00}), \\ \delta(G_1,x^{00},y^{01})+\delta(G_2,z^{00},w^{01})-M(y,w) \end{array} \right\}\)
```

where \(M(u,v)=\max\{l(u),l(v)\}\).

# Proof.

Assume that \((\alpha,\beta)\)-independent dominating set of \(G_1||G_2\) is constructed by a parallel connection of (a, b)-independent dominating set of \(G_1\) and (c, d)-independent dominating set of \(G_2\), for \(\alpha, \beta \in \{1, 01, 00\}\), where a, b, c, d \(\in \{1, 01, 00\}\). Let D be the \((\alpha,\beta)\)-independent dominating set of \(G_1||G_2\). \(D_1=G_1 \cap D\), and \(D_2=G_2 \cap D\). We only consider all the possibilities of \(\alpha\). With the same argument, property \(\beta\) holds similarly.
If \(\alpha=1\), then it means that \(x(z)=y \in D\). Thus, \(x \in D_1\) and \(z \in D_2\). It implies that \(\alpha=1\) and \(c=1\). We have to deduct the double-counting of \(c(x)(=c(z))\) in the minimum weight of an \((\alpha,\beta)\)-independent dominating set of \(G_1||G_2\). If \(\alpha=01\), then it means that \(x(z) \notin D\) and \(x(z)\) is dominated by a vertex in D with the minimum edge distance. Then, all the possibilities of \(\alpha\) and c are (1) \(\alpha=00\) and c = 01, (2) \(\alpha=01\) and c = 00, and (3) \(\alpha=01\) and c = 01. In the third case, we have to remove the larger one of \(\ell(x)\) and \(\ell(z)\) with respect to \(G_1\)