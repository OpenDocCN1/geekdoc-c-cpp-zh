Consider (*) with $\varphi = \varphi^{\varepsilon}$ and $||v||_{L^{\infty}(\mathbb{R}^n, \mathbb{R}^n)} \le 1$. Employing the spherical coordinates [29, Section 3.4.4, A], calculate

```
$$
\begin{aligned}
\int_{\Omega}(\varphi^{\varepsilon}v) \cdot \nu_{E}\, d\mu_{E}
&= \int_{E} \varphi^{\varepsilon}\, \mathrm{div}\, v\, d\mathcal{L}^{n}
- \frac{1}{\varepsilon}\int_{E \cap (B_{r+\varepsilon}-B_{r})} \nu(y) \cdot \frac{y}{|y|}\, dy \n&= \int_{E} \varphi^{\varepsilon}\, \mathrm{div}\, v\, d\mathcal{L}^{n}
- \frac{1}{\varepsilon}\int_{r}^{r+\varepsilon}\left(\int_{\partial B_{s}} v \cdot \nu_{B_{s}}\, d\mathcal{H}^{n-1}\right) ds
&& (**
\) \n&\ge \int_{E} \varphi^{\varepsilon}\, \mathrm{div}\, v\, d\mathcal{L}^{n}
- \frac{1}{\varepsilon}\int_{r}^{r+\varepsilon}\left(\int_{\partial B_{s}} d\mathcal{H}^{n-1}\right) ds \n&= \int_{E} \varphi^{\varepsilon}\, \mathrm{div}\, v\, d\mathcal{L}^{n}
- \frac{1}{\varepsilon}|B_{r+\varepsilon}-B_{r}|.
\end{aligned}
$$
```

Note that $||\varphi^{\varepsilon}||_{L^{\infty}(\mathbb{R}^n)} \le 1$, $\lim_{\varepsilon \to 0}\varphi^{\varepsilon}(y) = \chi_{B_r}(y)$ for all $y \in \mathbb{R}^n$, and

```
$$
\lim_{\varepsilon \to 0} \frac{1}{\varepsilon}|B_{r+\varepsilon}-B_{r}| = \frac{d}{dr}|B_{r}| = \mathcal{H}^{n-1}(\partial B_{r}).
$$
```

Thus letting $\varepsilon \to 0$ in inequality ($**$), we obtain

```
$$
\int_{B_{r}} v \cdot \nu_{E}\, d\mu_{E} \ge \int_{E \cap B_{r}} \mathrm{div}\, v\, d\mathcal{L}^{n} - \mathcal{H}^{n-1}(\partial B_{r}),
$$
$$
\int_{B_{r}} v \cdot \nu_{E}\, d\mu_{E} = \int_{E \cap B_{r}} \mathrm{div}\, v\, d\mathcal{L}^{n} - \int_{E \cap \partial B_{r}} v \cdot \nu_{B_{r}}\, d\mathcal{H}^{n-1}
&& (***)
$$
```

where the inequality holds for all $r > 0$ with $B_r \subset \Omega$, and the equality ($***$) holds for $\mathcal{L}^{1}$ almost all $r > 0$ with $B_r \subset \Omega$. The qualifier ‘almost all’ appears because we applied Theorem 4.3.4 to the second term in the line opposite to the marker ($**$). Hence

```
$$
\int_{E \cap B_{r}} \mathrm{div}\, v\, d\mathcal{L}^{n} \le \mu_{E}(B_{r}) + \mathcal{H}^{n-1}(\partial B_{r}),
$$
$$
\int_{E \cap B_{r}} \mathrm{div}\, v\, d\mathcal{L}^{n} \le \mu_{E}(B_{r}) + \mathcal{H}^{n-1}(E \cap \partial B_{r}),
$$
```

and inequalities (1) and (2) follow from the arbitrariness of $v$.

Now assume $x = 0$ lies in $\mathscr{H}^{n} E$. According to identity (6.3.3),

```
$$
\nu_{E}(0) \cdot \lim_{r \to 0} \frac{1}{\mu_{E}(B_{r})}\int_{B_{r}} \nu_{E}\, d\mu_{E} = |\nu_{E}(0)|^{2} = 1.
$$
```

Select $\delta > 0$ so that $0 < r < \delta$ implies $B_r \subset \Omega$ and

```
$$
\nu_{E}(0) \cdot \int_{B_{r}} \nu_{E}\, d\mu_{E} \ge \frac{1}{2}\mu_{E}(B_{r}).
$$
```