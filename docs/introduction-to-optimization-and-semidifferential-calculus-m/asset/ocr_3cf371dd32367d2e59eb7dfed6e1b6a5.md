$$
\frac{f(x+tw)-f(x)}{t} = \frac{\|x+tw\|^2 - \|x\|^2}{t} = \frac{(2x+tw) \cdot tw}{t} = (2x+tw) \cdot w \to 2x \cdot v
$$
by continuity of the scalar product. Therefore, $d_H f(x; v)$ exists for all $x$ and all $v$,
$$
d_H f(x; v) = 2x \cdot v,
$$
and as $v \mapsto d_H f(x; v)$ is linear$^{22}$ in $v$, it is Hadamard differentiable.

![](bbox=[0.35, 0.25, 0.65, 0.39])

Figure 3.3. The function $f(x) = |x|$ in a neighborhood of $x = 0$ for $n = 1$.

The second example is the norm which is Hadamard semidifferentiable at 0, but not linear with respect to the direction $v$.

Example 3.4 (Figure 3.3). Consider the norm $f(x) = \|x\| = \sqrt{x \cdot x}$ of $x$ in $\mathbb{R}^n$. It is continuous at $\mathbb{R}^n$. First consider the case $x \neq 0$. For all $w \to v$ and $t > 0$,

$$
\frac{f(x+tw)-f(x)}{t} = \frac{\|x+tw\| - \|x\|}{t} = \frac{\|x+tw\|^2 - \|x\|^2}{t} \frac{1}{\|x+tw\| + \|x\|}
$$
$$
\to 2x \cdot v \frac{1}{2\|x\|} = \frac{x}{\|x\|} \cdot v
$$

by continuity of the norm. Therefore, $d_H f(x; v)$ exists,

$d_H f(x; v) = \frac{x}{\|x\|} \cdot v,$

and since $d_H f(x; v)$ is linear with respect to $v$, the norm is Hadamard differentiable at every point $x \neq 0$. We now show that $f$ has a Hadamard semidifferential at $x = 0$ that is not linear in $v$. Indeed, for all $w \to v$ and $t > 0$,

$$
\frac{f(0+tw)-f(0)}{t} = \frac{\|tw\|}{t} = \frac{t}{t} \|w\| = \|w\| \to \|v\|
$$

by continuity of the norm. Therefore, $d_H f(0; v)$ exists,

$d_H f(0; v) = \|v\|,$

for all directions $v$, but the map $v \mapsto d_H f(0; v)$ is not linear.

We now complete the definitions by introducing the notion of directional derivative and the special case of partial derivatives.

$^{22}$Cf. Definition 4.10 of Chapter 1.