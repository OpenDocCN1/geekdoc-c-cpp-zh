and

$R = 1 + R1 \cdot R0 \cdot R.$
$Rn = 1 + kr?l \cdot r!ln.Rn + \sum_{d \in D} kr?dn.r!ln.Rn$
$+ \sum_{d \in D} krd?(1 - n).o!d.rl?(1 - n).1.$

The composition of the four processes of the Alternating-Bit Protocol, enforcing communication, is represented by

$\partial_H(S || K || L || R),$

where $H = \{p?x, p!x | x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\}$.

The next step is to derive a recursive specification for this process. Consider the following recursive specification, using variables $X, X1_d, X2_d, Y, Y1_d,$ and $Y2_d$ (for each $d \in D$).

$X = 1 + \sum_{d \in D} i?d.X1_d,$
$X1_d = skd!(t_o.d.kr \uparrow r!rl1.(t.ls? \perp.X1_d + t.ls?1.X1_d)$
$+ t.kr?d.o!d.X2_d),$
$X2_d = r!l0.(t.ls? \uparrow kd?0.(t.kr? \perp.X2_d + t.kr?d0.X2_d) + t.ls?0.Y),$
$Y = 1 + \sum_{d \in D} i?d.Y1_d,$
$Y1_d = skd!1.(t.kr? \uparrow r!rl0.(t.ls? \perp.Y1_d + t.kr?0.Y1_d)$
$+ t.kr?1.o!d.Y2_d),$
$Y2_d = r!l1.(t.ls? \uparrow kd?1.(t.kr? \perp.Y2_d + t.kr?d1.Y2_d) + t.ls?1.X).$

It can be proved that process $\partial_H(S || K || L || R)$ is a solution of this recursive specification, i.e., that it satisfies the equation for $X$. The following list shows the processes that should be substituted for the variables in the above specification.

$X = \partial_H(S || K || L || R),$
$X1_d = \partial_H(S0_d \cdot S1 \cdot S || K || L || R),$
$X2_d = \partial_H(T0_d \cdot S1 \cdot S || K || L || r!l0.R0 \cdot R),$
$Y = \partial_H(S1 \cdot S || K || L || R0 \cdot R),$
$Y1_d = \partial_H(S1_d \cdot S || K || L || R0 \cdot R),$
$Y2_d = \partial_H(T1_d \cdot S || K || s!rl1.R).$

The expansion theorem for handshaking communication, Theorem 7.4.10, can be used to show that these processes form a solution. Part of the calculations are given in the following. In fact, these calculations show how the above specification and the process expressions to be substituted for the variables are *derived*. It is not necessary to 'invent' them beforehand.

The transition system for X is depicted in Figure 7.8. Here, the sum over different data elements in the nodes of X and Y is not shown, but just one,