136
6. Locally BV sets

and consequently,

```
\[\int_{\mathbb{R}^n}\varphi D_if_k = \begin{cases} 0 & \text{if } i=1,\ldots,n-1, \\\-\int_{\mathbb{R}^n}\eta_{i/k}\varphi d\mu_A & \text{if } i=n.\end{cases}\]
```

As $D_if_k$ is continuous and $\varphi$ is arbitrary, we infer $D_nf_k \le 0$ and $D_if_k=0$ for $i=0,\ldots,n-1$. Consequently $f_k$ is constant with respect to the first $n-1$ variables, and decreasing with respect to the $n$-th variable. By Fubini’s theorem, there is an $\mathcal{L}^{n-1}$ negligible set $M\subset\mathbb{R}^{n-1}$ so that for each point $x\in\mathbb{R}^{n-1}-M$, the function $t\mapsto\chi_A(x,t)$ is decreasing $\mathcal{L}^1$ almost everywhere in $\mathbb{R}$. Thus for every $x\in\mathbb{R}^{n-1}-M$, there is a $t_x\in\overline{\mathbb{R}}$ such that $\chi_A(x,t)=1$ for $\mathcal{L}^1$ almost all $t<t_x$ and $\chi_A(x,t)=0$ for $\mathcal{L}^1$ almost all $t>t_x$. Using Fubini’s theorem again, we find an $\mathcal{L}^1$ negligible set $N\subset\mathbb{R}$ so that for each $t\in\mathbb{R}-N$, the function $x\mapsto\chi_A(x,t)$ is constant $\mathcal{L}^{n-1}$ almost everywhere in $\mathbb{R}^{n-1}$. This implies that the function $x\mapsto t_x$ is constant $\mathcal{L}^{n-1}$ almost everywhere in $\mathbb{R}^{n-1}-M$, and Claim 2 follows.

If $c \ne 0$, select a positive $s<|c|$ and observe that either $|B_s \cap A|=0$ or $|B_s \cap A|=|B_s|$. Observe that $\lim\chi_{E_k}=\chi_A$ in $L^1_{\mathrm{loc}}$ implies
$$\lim |B_s \cap E_k|=|B_s \cap A|.$$ Using Lemma 6.4.1, (1), we obtain
\begin{align*}
\lim \frac{|B_{rs}\cap E|}{|B_{rs}|} &= \lim \frac{|B_{rs}\cap E|}{|B_{rs}\cap E_k|} = \frac{1}{|B_s|}\lim \frac{|B_{rs}\cap E|}{r^n} \\
&= \frac{1}{|B_s|}\lim |B_s \cap E_k| = \frac{|B_s\cap A|}{|B_s|} = 0 \text{ or } 1.
\end{align*}
As $0 \in \partial^* E$, a contradiction follows from Lemma 6.3.6, (1). Thus $c = 0$ and $A$ is equivalent to $H_-$, which is the first assertion of the theorem.

An immediate consequence of Lemma 6.4.2 is that
$$\mu_H\left(B_s\right) = \mu_{H_-}(U_s) = \alpha(n-1)s^{n-1}$$ for every $s>0$. An application of Claim 2 completes the proof. $\square$

# **Corollary 6.4.4.** If $z \in \partial^* E$, then

```
\begin{align}
&\Theta(H_+(E,z)\cap E,z) = \Theta(H_- (E,z)-E,z) = 0, \tag{1}\\
&\Theta(E,z) = \frac{1}{2}, \tag{2}\\
&\lim_{r\to0}\frac{\mu_E[\overline{B(z,r)}]}{\alpha(n-1)r^{n-1}} = 1. \tag{3}
\end{align}
```

**PROOF.** If $B_+(z,r) := B(z,r)\cap H_+(E,z)$, then Lemma 6.4.1, (1) with $s=1$ and Theorem 6.4.3 imply
$$\Theta\left(H_+(E,z)\cap E,z\right) = \lim_{r\to0}\frac{|B_+(z,r)\cap E|}{\alpha(n)r^n}$$