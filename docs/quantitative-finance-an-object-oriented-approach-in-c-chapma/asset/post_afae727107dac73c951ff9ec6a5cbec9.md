
then

\( V_b(X(T), T) = \begin{cases} (X(T) - K)\mathbb{I}\{X(T) > K\} & \text{for } b \le K \\ X(T)\mathbb{I}\{X(T) > b\} - K\mathbb{I}\{X(T) > b\} & \text{for } b > K \end{cases} \)

and the value \( V_b(X(t), t) \) for \( t < T \) can be written in terms of known Black-Scholes solutions (without having to solve (4.77) explicitly) by a simple static replication argument. If \( b \le K \), the payoff \( V_b(X(T), T) \) is identical to that of a European call option, while for \( b > K \), \( V_b \) can be represented as the difference of an asset-or-nothing option (4.59) (also called an _asset binary_) and \( K \) cash-or-nothing options (4.57) (also called a _bond binary_).

Making these results explicit for the case of a down-and-out call option with barrier \( b > K \), we have

\( V_{do}(X(t), t) = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \) (4.81)

\( h_{1,2} = \frac{\ln \frac{X(t)}{b} + (r \pm \frac{1}{2}\sigma^2)(T-t)}{\sigma \sqrt{T-t}} \)

and thus

\( V_{do}(X(t), t) = V_b(X(t), t) - \dot{V}_b(X(t), t) \)

\( = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) - \left( \frac{b}{X(t)} \right)^{\frac{2r}{\sigma^2}-1} \left( \frac{b^2}{X(t)} N(h_1^*) - Ke^{-r(T-t)} N(h_2^*) \right) \) (4.82)

with

\( h^*_{1,2} = \frac{\ln \frac{b}{X(t)} + (r \pm \frac{1}{2}\sigma^2)(T-t)}{\sigma \sqrt{T-t}} \)

which matches the corresponding formula given by Reiner and Rubinstein (1991).

Given the price of a down-and-out call option, the price of a down-and-in call option can be obtained by in/out parity, i.e.

\( V_{di}(X(t), t) = V_O(X(t), t) - V_{do}(X(t), t) \) (4.83)

where \( V_O \) is the price of a standard call option.

To obtain the "up" options, we can make use of what Buchen (2001) calls _up/down symmetry_, which gives

\( V_{uo}(X(t), t) = \dot{V}_{di}(X(t), t) \) (4.84)

To see that this property holds, it suffices to note that

\( V_{ui}(b, t) = \dot{V}_{di}(b, t) = V_O(b, t) \),

that the active domains of the up-and-in and the image of the down-and-in option are both \( x < b \), and that the terminal value at expiry (if the barrier wasn't hit) is zero in both cases. In summary, we have the main result of Buchen (2001):

```
V_{dio} = V_b - \dot{V}_b^* \qquad (4.85)
V_{di} = V_O - (V_b - \dot{V}_b) \qquad (4.86)
V_{ii} = \dot{V}_O^* - (\dot{V}_b^* - V_b) \qquad (4.87)
V_{uo} = (V_O - \dot{V}_O^*) - (V_b - \dot{V}_b^*) \qquad (4.88)
```

This result holds analogously for puts, in which case \(V_O\) is the price of a standard European put option and

```
V_b(X(T), T) = \begin{cases} (K - X(T)) I[\{X(T) < K\}] & \text{for } b > K \\ K I[\{X(T) < b\}] - X(T) I[\{X(T) < b\}] & \text{for } b \le K \end{cases}
```

can be represented either as a standard put or a difference between \(K\) bond binaries and an asset binary. (4.85)-(4.88) then become (note the reversal of “up” and “down”)

```
V_{uo} = V_b - \dot{V}_b^* \qquad (4.89)
V_{di} = V_O - (V_b - \dot{V}_b) \qquad (4.90)
V_{ii} = \dot{V}_O^* - (\dot{V}_b^* - V_b) \qquad (4.91)
V_{dio} = (V_O - \dot{V}_O^*) - (V_b - \dot{V}_b^*) \qquad (4.92)
```

The derivation of the barrier option prices in terms of \(V_O, V_b\) and their images was fairly generic in terms of the payoff function \(f(x)\). Consequently, this approach can be applied directly to price options which combine exotic payoff functions \(f(x)\) with barrier features, as long as it is possible to evaluate \(V_O\) and \(V_b\).

Lookback options. Buchen and Konstandatos (2005) develop the method reviewed in the previous section further to yield a similar modular pricing approach for lookback options. This analogy between lookback and barrier options is not surprising; for example, a down-and-out option conditions on the minimum value of the underlying asset over the life of the option in the sense that the option is knocked out if and only if this minimum is less than the barrier.

Starting point of the analysis is the PDE representation of the option price, which can be stated as the following

### Theorem 4.10

Let \(X\) be the price process of a non-dividend-paying asset following Black-Scholes-type dynamics with constant continuously compounded interest rate $r$ and volatility $\sigma$. Denote by

$Y(t) = \min_{0 \le s \le t} X(\tau)$
$Z(T) = \max_{0 \le s \le t} X(\tau)$

the continuously monitored minimum and maximum of the asset price from the inception of the option contract to time $t$. Then the price $U$ of a European option with time $T$ payoff of

$U(x, y, T) = f(x, y) \quad \text{resp.} \quad U(x, z, T) = F(x, z)$

satisfies

$\mathcal{L}U = -\frac{\partial U}{\partial t} + rU - rx \frac{\partial U}{\partial x} - \frac{1}{2} \sigma^2 x^2 \frac{\partial^2 U}{\partial x^2} = 0$ (4.93)

with

$U(x, y, T) = f(x, y) \quad \text{and} \quad \partial_y U(y, y, t) = 0$

resp.

$U(x, z, T) = F(x, z) \quad \text{and} \quad \partial_z U(z, z, t) = 0$

This is a commonly cited, but non-trivial result, as the role of the maximum resp. minimum has been reduced from that of a variable to that of a parameter. It is worth outlining the derivation, which appears in Wilmott, Howison and Dewynne (1995). Define

$I_n(t) = \int_0^t (X(s))^n ds$ (4.94)

and

$Z_n(t) = (I_n(t))^{\frac{1}{n}}$ (4.95)

Under the Black-Scholes assumptions, sample paths of the process $X(s)$ are almost surely continuous, and as Wilmott et al. note, results from stochastic calculus allow us to assume continuity without loss of generality. Consequently,

$\lim_{n \to \infty} Z_n(t) = \max_{0 \le s \le t} X(\tau)$ (4.96)
$\lim_{n \to -\infty} Z_n(t) = \min_{0 \le s \le t} X(\tau)$ (4.97)

By its definition as the integral (4.94), (and consequently $Z_n(t)$) follows a process of finite variation, and thus

$dZ_n(t) = \frac{1}{n}(I_n(t))^{\frac{1}{n}-1} dI_n(t) = \frac{1}{n} \frac{X(t)^n}{Z_n(t)^{n-1}} dt$ (4.98)

Approximating $U(x, z, t)$ by $U(x, z_n, t)$ and applying Ito's Lemma, we have

$dU_n = \frac{\partial U}{\partial t} dt + \frac{\partial U}{\partial X} dX + \frac{\partial U}{\partial Z_n} dZ_n + \frac{1}{2} \frac{\partial^2 U}{\partial X^2} (dX)^2$ (4.99)

where any second-order terms involving $Z_n$ vanish because $Z_n$ is of finite variation. Setting up a portfolio

\(\Pi = U - \Delta X \quad \text{with} \quad \Delta = \frac{\partial U}{\partial X}\)

we get the locally riskless dynamics

\(d\Pi = \frac{\partial U}{\partial t} dt + \frac{\partial U}{\partial Z_n} dZ_n + \frac{1}{2} \frac{\partial^2 U}{\partial X^2} (dX)^2 \quad (4.100)\)

which on the other hand must equal

\(d\Pi = r \Pi dt = r \left( U - \frac{\partial U}{\partial X} X \right) dt \quad (4.101)\)

in order to preclude arbitrage. Combining (4.100) and (4.101) and inserting the dynamics of \(Z_n\) and \(X\) results in the PDE

\(\frac{\partial U}{\partial t} + \frac{\partial U}{\partial Z_n} \frac{1}{n} \frac{X(t)^n}{Z_n(t)^{n-1}} + \frac{\partial U}{\partial X} X + \frac{1}{2} \sigma^2 X^2 \frac{\partial^2 U}{\partial X^2} - rU = 0 \quad (4.102)\)

Since

\(X(t) \le \max_{0 \le r \le t} X(\tau) = \lim_{n \to \infty} Z_n(t),\)

the coefficient of the partial derivative with respect to \(Z_n\) tends to zero as \(n\) tends to infinity, as well as for \(n\) to \(-\infty\), since

\(X(t) \ge \min_{0 \le r \le t} X(\tau) = \lim_{n \to -\infty} Z_n(t).\)

Thus (4.93) must hold.

The boundary conditions on the partial derivative of the lookback option price with respect to the maximum (resp. minimum) can be justified by noting that when the current price of the underlying asset is equal to the current maximum (resp. minimum), it follows from the properties of Brownian motion that there is zero probability that the current maximum (resp. minimum) at expiry of the option. Therefore, in this situation the option price must be insensitive to small changes in the extremum. □

Buchen and Konstandatos (2005) then note that the minimum–type lookback option pricing problem of Theorem 4.10 “closely resembles the PDE specified by a down–and–out barrier option with barrier level \(x=y\), the only difference being the boundary condition at \(x=y\).”28 This resemblance becomes evident when one considers the partial differential equation, which \(V := \partial_2 U\) must satisfy. Since the second argument of \(U\) acts only as a parameter in the PDE (4.93), \(\mathcal{L}U = 0\) implies \(\mathcal{L}V = 0\). The boundary conditions become \(V(x, y, T) = \partial_2 f(x, y)\) (resp. \(V(x, z, T) = \partial_2 f(x, y)\)) and \(V(y, y, t) = 0\) (resp. \(V(z, z, t) = 0\)). For the minimum–type lookback, this problem matches (4.76), the PDE and boundary conditions satisfied by a down–and–out barrier option, and the maximum–type lookback can analogously be matched with an
