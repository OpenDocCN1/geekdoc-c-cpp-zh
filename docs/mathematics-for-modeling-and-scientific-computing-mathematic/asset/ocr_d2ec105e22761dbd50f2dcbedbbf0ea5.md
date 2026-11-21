Therefore, the consistency error does not necessarily tend to 0 when \( h \to 0 \). For example, we can define a grid where \( h_{2p} = h \) and \( h_{2p+1} = h/2 \), in which case \( h_{i+1/2} + h_{i-1/2} = 3h/2 \) and the ratio \( \frac{h_{i+1/2} + h_{i-1/2}}{2h_i} \) alternatively takes the values \( 3/4 \) and \( 3/2 \). However, that sense of consistency is satisfied when the grid is uniform, so that \( h_{i+1/2} = h_i = h \).

Nevertheless, we can show that the finite volume scheme converges. By definition, the right-hand term of [2.23] is equal to

```
\(\int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} f(y) \, dy = \lambda h_i \bar{u}_i + \mathscr{F}_{i+1/2} - \mathscr{F}_{i-1/2}\)
```

where we denote

```
\(\bar{u}_i = \frac{1}{h_i} \int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} u(y) \, dy.\)
```

Note that, on the one hand,

```
\(|\bar{u}_i - u(\bar{x}_i)| = \left| \frac{1}{h_i} \int_{\bar{x}_{i-1/2}}^{\bar{x}_{i+1/2}} (u(y) - u(\bar{x}_i)) \, dy \right| \le Ch,\)
```

and, on the other hand, using the expansion of \( u \) in \( x_{i+1/2} \),

```
\(\begin{aligned} \left| u'(\bar{x}_{i+1/2}) - \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} \right| \\ = \left| u'(\bar{x}_{i+1/2}) - \frac{u(\bar{x}_{i+1/2}) - u(\bar{x}_{i+1/2}) + u(\bar{x}_{i+1/2}) - u(\bar{x}_i)}{h_{i+1/2}} \right| \le Ch \end{aligned} \quad [2.24]\)
```

where \( C \) depends on \( \|u\|_{C^2} \). In what follows, we will again denote such a quantity as \( C \), even if value may change from one line to another. The second inequality employs the fact that \( \bar{x}_{i+1} - \bar{x}_{i+1/2} = h_{i+1/2} \), \( \bar{x}_{i+1/2} - \bar{x}_i = h_{i+1/2} = \bar{x}_{i+1} - \bar{x}_i = h_{i+1/2} + h_i/2 \). We introduce the notation

```
\(\begin{aligned} e_i &= u_i - u(\bar{x}_i), \\ R_{i+1/2} &= k(\bar{x}_{i+1/2}) \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - \mathscr{F}_{i+1/2} \\ &= k(\bar{x}_{i+1/2}) \left( \frac{u(\bar{x}_{i+1}) - u(\bar{x}_i)}{h_{i+1/2}} - u'(\bar{x}_{i+1/2}) \right), \end{aligned}\)
```