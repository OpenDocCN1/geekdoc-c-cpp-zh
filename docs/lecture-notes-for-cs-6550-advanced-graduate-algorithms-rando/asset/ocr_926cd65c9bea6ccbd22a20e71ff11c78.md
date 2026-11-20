but the rest of the Chernoff-like proof of Section 1.5 did not use any other facts about Gaussians. We can prove (*) for Rademacher random variables using explicit calculations, but instead let's give a useful abstraction:

# Definition 19.4. A random variable $V$ is said to be *subgaussian with parameter c* if for all real $s$, we have $\mathbf{E}[e^{sV}] \le e^{c s^2}$.

(You can define subgaussian-ness alternatively as satisfying $\mathbf{Pr}[|V| > v] \le C e^{-c v^2}$ for suitable constants $c, C$; these notes by Roman Vershynin show the two definitions are equivalent for symmetric distributions.) Here are some facts:

# Fact 19.5. The following facts hold:

+   (i) (Gaussian) For $G \sim N(0,1)$, then $\mathbf{E}[e^{sG}] = e^{s^2/2}$; i.e., it is $1/2$-subgaussian.
+   (ii) (Rademacher) A Rademacher random variable is $1/2$-subgaussian.
+   (iii) (Sums) If $V_i$'s are independent and $c_i$-subgaussian, and $x$ is some vector, then $V = \sum_i x_i V_i$ is also $\sum_i c_i x_i^2$-subgaussian.

Proof. The first fact about Gaussians is a simple calculation:

$\mathbf{E}[e^{sG}] = \frac{1}{\sqrt{2\pi}} \int_{x \in \mathbb{R}} e^{sx} e^{-x^2/2} dx = \frac{1}{\sqrt{2\pi}} e^{s^2/2} \int_{x \in \mathbb{R}} e^{-(x-s)^2/2} dx = e^{s^2/2}.$

(Good — it's heartening to know that a Gaussian is also subgaussian!)

For the second fact, observe that:

$\mathbf{E}[e^{sR}] = \frac{e^s + e^{-s}}{2} = \cosh s = 1 + \frac{s^2}{2!} + \frac{s^4}{4!} + \cdots \le e^{s^2/2}.$

Finally,

$\mathbf{E}[e^{sV}] = \mathbf{E}[e^{\sum_i (s x_i) V_i}] = \prod_i \mathbf{E}[e^{s x_i V_i}] \le \prod_i e^{c_i (s x_i)^2} = e^{c s^2 \sum x_i^2} = e^{s^2 \sum_i c_i x_i^2}.$

The inequality in the middle uses the definition of subgaussian-ness.

# Lemma 19.6. If $V$ is subgaussian with parameter $c$, then $E[e^{sV^2}] \le \frac{1}{\sqrt{1-4cs}}$ for $s > 0$.

Proof. Well, suppose $G \sim N(0,1)$ is an independent Gaussian, then

$E_V[e^{sV^2}] = E_{G,V}[e^{\sqrt{2s} V G}]$

by the calculation we just did for Gaussians. (Note that we've just introduced a Gaussian into the mix, without any provocation! But it will all work out.) Let just rewrite that

$E_{G,V}[e^{\sqrt{2s} V G}] = E_G[E_V[e^{\sqrt{2s} V G}]]$.$

Using the c-subgaussian behavior of V we bound this by

$E_G[e^{c(\sqrt{2s} G)^2}] = E_G[e^{2c s G^2}]$.$

Finally, the calculation (19.4) gives this to be $\frac{1}{\sqrt{1-4cs}}$.