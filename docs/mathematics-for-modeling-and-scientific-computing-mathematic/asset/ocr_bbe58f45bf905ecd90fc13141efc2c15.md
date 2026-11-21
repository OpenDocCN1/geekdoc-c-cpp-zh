We follow the same steps for a variable (but regular) coefficient \(x \mapsto k(x)\). To this end, we develop \((ku')' = k'u' + ku''\). The discretization coefficients \(\alpha_{i,j}\) are thus defined by the linear system

```
\begin{align*}
\alpha_{i,i-1} + \alpha_{i,i} + \alpha_{i,i+1} &= 0 \quad (\text{coefficient with } u(x_i)), \\
-\alpha_{i,i-1}h_{i-1/2} + \alpha_{i,i+1}h_{i+1/2} &= k'(x_i) \quad (\text{coefficient with } u'(x_i)), \\
\alpha_{i,i-1}\frac{h_{i-1/2}^2}{2} + \alpha_{i,i+1}\frac{h_{i+1/2}^2}{2} &= k(x_i) \quad (\text{coefficient with } u''(x_i)).
\end{align*}
```

It follows that

```
\begin{align*}
\alpha_{i,i-1} &= \frac{\alpha_{i,i+1}h_{i+1/2} - k'(x_i)}{h_{i-1/2}}, \\
\alpha_{i,i+1}\left(\frac{h_{i+1/2}^2}{2} + \frac{h_{i-1/2}^2}{2}\frac{h_{i+1/2}}{h_{i-1/2}}\right) &= k(x_i) + k'(x_i)\frac{h_{i-1/2}^2}{2h_{i-1/2}}
\end{align*}
```

that is to say

```
\begin{align*}
\alpha_{i,i+1} &= \frac{1}{h_{i+1/2} + h_{i-1/2}}\left(\frac{2k(x_i)}{h_{i+1/2}} + k'(x_i)\frac{h_{i-1/2}}{h_{i+1/2}}\right), \\
\alpha_{i,i-1} &= \frac{1}{h_{i+1/2} + h_{i-1/2}}\left(\frac{2k(x_i)}{h_{i-1/2}} - k'(x_i)\frac{h_{i+1/2}}{h_{i-1/2}}\right), \\
\alpha_{i,i} &= -\alpha_{i,i-1} - \alpha_{i,i+1} \\
&= -\frac{1}{h_{i+1/2} + h_{i-1/2}}\left(2k(x_i)\left(\frac{1}{h_{i+1/2}} + \frac{1}{h_{i-1/2}}\right)\right. \\
&\quad \left.+ k'(x_i)\left(\frac{h_{i+1/2}}{h_{i-1/2}} - \frac{h_{i-1/2}}{h_{i+1/2}}\right)\right).
\end{align*}
```

For a uniform grid with step \(h\), this becomes

```
\(\alpha_{i,i} = -2\frac{k(x_i)}{h^2}, \quad \alpha_{i,i+1} = \frac{k(x_i)}{h^2} + \frac{k'(x_i)}{2h}, \quad \alpha_{i,i-1} = \frac{k(x_i)}{h^2} - \frac{k'(x_i)}{2h} \quad [2.18]\)
```

and the scheme is expressed as

```
\(\lambda u_i - \frac{k(x_i)}{h^2}(u_{i-1} - 2u_i + u_{i+1}) - \frac{k'(x_i)}{2h}(u_{i+1} - u_{i-1}) = f(x_i).\)
```