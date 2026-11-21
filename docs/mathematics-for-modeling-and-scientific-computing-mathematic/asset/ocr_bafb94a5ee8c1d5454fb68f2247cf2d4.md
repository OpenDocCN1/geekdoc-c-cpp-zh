PROOF- Let $u \in V$ and $\varepsilon > 0$. By density, there exists a $v_\varepsilon \in \mathscr{V}$, such that $\|u - v_\varepsilon\|_V \le \varepsilon$. Moreover, since $\varepsilon$ is fixed, there exists a $h(\varepsilon) > 0$, such that if $0 < h < h(\varepsilon)$, then $\|v_\varepsilon - r_h(\varepsilon)\|_V \le \varepsilon$. It follows that

```
\|u - u_h\|_V \le C \inf \{ \|u - v_h\|_V, v_h \in V_h \} \le C \|u - r_h(v_\varepsilon)\|_V \le C (\|u - v_\varepsilon\|_V + \|v_\varepsilon - r_h(v_\varepsilon)\|_V) \le 2C \varepsilon
```

given that $0 < h < h(\varepsilon)$.

Finally, we introduce the adjoint form

```
a_*(u, v) = a(v, u),
```

which also satisfies the assumptions of the Lax-Milgram theorem. As a result, for all $\phi \in H$, there exists a unique element $v_\phi \in V$, which, for all $v \in V$ satisfies $a_*(v_\phi, v) = (\phi|v)_H$.

# LEMMA 2.8 (Aubin-Nitsche lemma)- The following relation is satisfied:

```
\|u - u_h\|_H \le M \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{1}{\|\phi\|_H} \inf_{v_h \in V_h} \|v_\phi - v_h\| \right\} \|u - u_h\|_V
```

PROOF- We have

```
\|u - u_h\|_H = \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{(u - u_h, \phi)_H}{\|\phi\|_H} \right\}
= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a_\star(v_\phi, u - u_h)}{\|\phi\|_H} \right\} \text{ since } u - u_h \in V
= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a(u - u_h, v_\phi)}{\|\phi\|_H} \right\}
= \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{a(u - u_h, v_\phi - v_h)}{\|\phi\|_H} \right\}
\text{for all } v_h \in V_h \subset V \text{ since } a(u, v_h) = a(u_h, v_h)
\le M \sup_{\phi \in H \setminus \{0\}} \left\{ \frac{\|u - u_h\|_V \|v_\phi - v_h\|_V}{\|\phi\|_H} \right\} \text{ by continuity of } a.
```

This relation applies for all $v_h \in V_h$. In particular, it applies for $P_h v_\phi$, the orthogonal projection of $v_\phi$ onto $V_h$, which satisfies

```
\|v_\phi - P_h v_\phi\|_V = \inf \{ \|v_\phi - v_h\|_V, v_h \in V_h \}.
```