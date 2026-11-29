and show that $\Gamma^*[CH(\Omega)^*]$ is sequentially closed in $(C(\Omega;\mathbb R^n)^*,\mathfrak S^*)$. To this end, denote by $M_c(\Omega;\mathbb R^n)$ the linear space of all compactly supported $\mathbb R^n$-valued measures in $\Omega$. For each $\mu\in M_c(\Omega;\mathbb R^n)$,

$$L_\mu:v\mapsto -\int_\Omega v\cdot d\mu:C(\Omega;\mathbb R^n)\to\mathbb R$$

is a continuous linear functional, and there is a linear map

$$\Lambda:\mu\mapsto L_\mu:M_c(\Omega;\mathbb R^n)\to C(\Omega;\mathbb R^n)^*$$

According to Theorem 10.5.5, the evaluation map

$$\mathfrak E:BV_c(\Omega)\to CH(\Omega)^*$$

is a linear bijection. The maps $\Gamma^*$, $\Lambda$, $\mathfrak E$, and

$$D:g\mapsto Dg:BV_c(\Omega)\to M_c(\Omega;\mathbb R^n)$$

are linked by the following commutative diagram:

$$\begin{array}{ccc}
BV_c(\Omega) & \xrightarrow{D} & M_c(\Omega;\mathbb R^n)\\
\downarrow{\scriptstyle \text{bijection }\mathfrak E} & & \downarrow{\scriptstyle \Lambda}\\
CH(\Omega)^* & \xrightarrow{\Gamma^*} & C(\Omega;\mathbb R^n)^*
\end{array}\qquad (11.3.3)$$

Indeed for $g\in BV_c(\Omega)$ and $v\in C(\Omega;\mathbb R^n)$, the defining equalities (10.5.3), (10.5.4), and (11.3.2) yield

$$\begin{aligned}
\langle(\Lambda\circ D)(g),v\rangle
&= \langle L_{Dg},v\rangle
= -\int_\Omega v\cdot d(Dg)
= \langle F_v,g\rangle\\
&= \langle \mathfrak E(g),F_v\rangle
= \langle \mathfrak E(g),\Gamma(v)\rangle
= \langle(\Gamma^*\circ\mathfrak E)(g),v\rangle.
\end{aligned}$$

For a bounded set $B\subset C(\Omega;\mathbb R^n)$ and $S\in C(\Omega;\mathbb R^n)^*$, let

$$|S|_B:=\sup\{|\langle S,v\rangle|:v\in B\}$$

and note that $|\cdot|_B$ are seminorms which define the strong topology $\mathfrak S^*$ in $C(\Omega;\mathbb R^n)^*$; see Section 1.2.

Proceeding to the actual proof, select $\{\alpha_i\}$ in $CH(\Omega)^*$ such that $\{\Gamma^*(\alpha_i)\}$ converges in $(C(\Omega;\mathbb R^n)^*,\mathfrak S^*)$ to some $T\in C(\Omega;\mathbb R^n)^*$. Define $g_i:=\mathfrak E^{-1}(\alpha_i)$, and infer from diagram (11.3.3) that

$$\langle\Gamma^*(\alpha_i),v\rangle=-\int_\Omega v\cdot d(Dg_i)$$