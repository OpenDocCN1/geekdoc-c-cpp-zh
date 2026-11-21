Now, by developing $a(u+th)$ and using the fact that $a(u, h) = a(h, u)$, we observe that

```
$\tilde{\mathscr{E}}_{\text{Tot}}(u+th) = \tilde{\mathscr{E}}_{\text{Tot}}(u) + t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h).$
```

Since $\tilde{\mathscr{E}}_{\text{Tot}}(u+th) \ge \tilde{\mathscr{E}}_{\text{Tot}}(u)$, it follows that

```
$t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h) \ge 0.$
```

We divide by $t > 0$ and make $t$ tend to $0$ to obtain $a(u, h) - \ell(h) \ge 0$. Since this relation is satisfied for all $h \in H_0^1((0, 1))$, we can apply it with $h = v$ and $h = -v$ for all elements $v$ of $H_0^1([0, 1])$; we conclude that $u$ satisfies (2.36).

Reciprocally, if $u$ satisfies [2.36], then we obtain

```
$\tilde{\mathscr{E}}_{\text{Tot}}(u+v) = \tilde{\mathscr{E}}_{\text{Tot}}(u) + \underbrace{a(u,v) - \ell(v)}_{=0} + \underbrace{\frac{1}{2}a(v,v)}_{\ge 0} \ge \tilde{\mathscr{E}}_{\text{Tot}}(u).$
```

The bilinear form $a$ is continuous on $H_0^1([0, 1]) \times H_0^1([0, 1])$ because the Cauchy-Schwarz inequality makes it possible to dominate $|a(u,v)| \le \|u\|_\infty \|\partial_x u\|_{L^2} \|\partial_x v\|_{L^2}$. Moreover, by writing $\kappa = \min_{x \in [0,1]} k(x) > 0$, we obtain $a(u,u) \ge \kappa \|\partial_x u\|_{L^2}^2$. By the Poincaré inequality, $u \mapsto \|\partial_x u\|_{L^2}^2$ defines a norm on $H_0^1([0, 1])$, which is equivalent to the usual norm on $H^1$; the form $a$ is therefore coercive. The Lax-Milgram theorem ensures the existence and uniqueness of a solution $u \in H_0^1([0, 1])$ of (2.36), which is therefore the solution to the minimization problem. We conclude that (2.36) is just the variational formulation of the boundary problem

```
$-\frac{\partial}{\partial x}(k(x)\frac{\partial}{\partial x}u(x)) = f(x) \quad \text{for } 0 < x < 1, \quad u(0) = u(1) = 0.$ [2.37]
```

Therefore, to every data $f$, there corresponds a minimizer $u$ of $\tilde{\mathscr{E}}_{\text{Tot}}$, the solution of (2.37). With this solution, we associate a rupture energy defined from the normal derivatives at the ends $x = 0$ and $x = 1$. More precisely, we write

```
$R = \frac{1}{2}(k(0)\frac{\partial}{\partial x}u(0))^2 + \frac{1}{2}(k(1)\frac{\partial}{\partial x}u(1))^2.$
```

This quantity depends on the applied force $f$. We will focus on forces that have a specific form characterized by an application point, and then we will look for the optimal position that minimizes rupture energy.