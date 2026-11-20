
It follows that \(\mathbf{E}[Z] \le (1 + \frac{\lambda^2}{2})^n\). Note then that for \(\lambda = \frac{1}{\sqrt{n}}\),

```
\mathbf{Pr}(Z \ge (1+\lambda)^{t\sqrt{n}}) \le \frac{\mathbf{E}[Z]}{(1+\lambda)^{t\sqrt{n}}}
= \frac{(1 + \frac{\lambda^2}{2})^n}{(1+\lambda)^{t\sqrt{n}}}
= \frac{(1 + \frac{t^2}{2n})^n}{(1 + \frac{t}{\sqrt{n}})^{t\sqrt{n}}}
\le \frac{e^{t^2/2}}{e^{t^2}} = e^{-t^2/2}.
```

where we are cheating on the denominator of \(\le\) inequality.

### 3.1.3 Chernoff Inequality

Now that we have given an intuition on the proof we can move to the rigorous proof.

Let \(X_1, \cdots, X_n\) be Independent Bernoulli R.V.s where \(0 \le X_i \le 1\). Let \(X = \sum_{i=1}^n X_i\) and \(\mu = \mathbf{E}[X]\). For all \(0 < \epsilon \le 1\)

```
\mathbf{Pr}(X \ge \mu(1 + \epsilon)) \le e^{-\mu(\epsilon^2/3)}
\mathbf{Pr}(X \le \mu(1 - \epsilon)) \le e^{-\mu(\epsilon^2/2)}
```

We want to know:

```
\mathbf{Pr}(X \ge \mu(1 + \epsilon))
```

Note as \(X\) is non-negative, we can choose an arbitrary t, then we exponentiate both sides and raise both sides to the power t for some arbitrary t,

```
\mathbf{Pr}(e^X \ge e^{\mu(1+\epsilon)})
\mathbf{Pr}(e^{tX} \ge e^{t\mu(1+\epsilon)})
```

Applying Markov's inequality:

```
\mathbf{Pr}(e^{tX} \ge e^{t\mu(1+\epsilon)}) \le \frac{\mathbf{E}[e^{tX}]}{e^{t\mu(1+\epsilon)}} (A)
```

Because the \(X_i = \text{Bernoulli}(p_i)\) and \(1 + x \le e^x\) then

```
\mathbf{E}[e^{tX_i}] = p_i e^t + (1 - p_i) = 1 + p_i(e^t - 1) \le e^{p_i(e^t - 1)}
```

Then the moment generating function:

```
\mathbf{E}[e^{tX}] \le \prod_{i=1}^n e^{p_i(e^t - 1)} = e^{\mu(e^t - 1)} (B)
```

Let's substitute B in A:

\(\mathbf{Pr}(e^{tX} \ge e^{t\mu(1+\varepsilon)}) \le (\frac{e^{\varepsilon}}{e^{t(1+\varepsilon)}})^\mu = (e^{-(1+\varepsilon)\log(1+\varepsilon)})^\mu\) (C)

In the last equality we plugged in \(t = \ln(1+\varepsilon)\) to minimize.

Taylor expansion for : \(\log(1+\varepsilon) = \varepsilon - \varepsilon^2/2 + \varepsilon^3/3 \cdots\) Then: \((1+\varepsilon)\log(1+\varepsilon) = \varepsilon - \varepsilon^2/2 + \varepsilon^2 + \varepsilon^3/3 - \varepsilon^3/2 + \cdots \ge \varepsilon + \varepsilon^2/2 - \varepsilon^3/6 = \varepsilon + \varepsilon^2/3\) Using this in C:

\((\frac{e^\varepsilon}{(1+\varepsilon)^{1+\varepsilon}})^\mu \le e^{\varepsilon^2/3 \cdot \mu}\)

## Markov's inequality:

For X≥0 (always takes non-neg. values)

for any a≥0,

Pr(X≥a) ≤ μ/a

where μ = E[X].

## Chebyshev's:

For r.v. X with μ = E[X] & σ² = Var(x),

For any k > 0,

Pr(|X-μ| ≥ kσ) ≤ 1/k²

or Pr(|X-μ| ≥ r) ≤ Var(x)/r²

### Proof:

Let Y = (X-μ)² & a = (kσ)² (Note Y ≥ 0)

Then,

Pr(|X-μ| ≥ kσ) = Pr(Y ≥ a) ≤ E[Y]/a
= E[(X-μ)²]/a = Var(x)/a

Example: Suppose \( X_i = \begin{cases} 1 & \text{with prob. } 1/2 \\ 0 & \text{with prob. } 1/2 \end{cases} \). Let \( X = \sum_{i=1}^n X_i = \text{Binomial}(n, 1/2) \). Then, \( E[X] = n/2, \text{Var}(X) = n/4, \sigma = \text{stddev} = \frac{\sqrt{n}}{2} \).

From Chebyshev's, \( \Pr(|X - n/2| \ge 5\sqrt{n}) = \Pr(|X - E[X]| \ge 10\sigma) \le \frac{1}{10^2} = \frac{1}{100} \).

Hence, \( \Pr(\frac{n}{2} - 10\sigma \le X \le \frac{n}{2} + 10\sigma) \ge 0.99 \).

but \( \text{Bin}(n, 1/2) \) is within a few. What about bigger deviations? \( 10\sigma \)?

Say \( X \sim \text{Bin}(1000, 1/2) \).

Then, by Chebyshev's \( \Pr(X \ge 750) = \Pr(|X - 500| \ge 250) \le \frac{250}{250^2} = \frac{1}{250} = 0.004 \).

but in fact: \( \Pr(X \ge 750) = \sum_{k=750}^{1000} \binom{1000}{k} 2^{-1000} \approx 4.67 \times 10^{-58} \).

Can we get a better bound than using that \( X \) is the sum of independent random variables.

## Chernoff: For X~Bin(n, 1/2), for 0 <= t <= sqrt(n),

Pr(X >= n/2 + t*sqrt(n)/2) <= e^(-t^2/2)

Pr(X <= n/2 - t*sqrt(n)/2) <= e^(-t^2/2)

### First proof sketch based on Ryan O'Donnell's notes

Then, Pr(Bin(1000, 1/2) >= 750)
= Pr(X >= 500 + t*sqrt(1000)/2) <= e^(-(t*sqrt(1000)/2)^2 / 1000)
= e^(-t^2/8)
= 0.52 x 10^-34

for t = sqrt(1000)/2 so t*sqrt(1000)/2 = 250.

Let's do a change of variables so that the mean is 0.
Let Y_i = -1 + 2X_i.
Thus Y_i = {1 w.p. 1/2, -1 ...}
& let Y = sum_{i=1}^n Y_i = -n + 2X.

Then, \( E[Y]=0 \).

\( X \ge \frac{n}{2} + \frac{t\sqrt{n}}{2} \iff -n + 2X \ge -n + 2(\frac{n}{2} + \frac{t\sqrt{n}}{2}) \).
\( Y \ge \frac{t\sqrt{n}}{2} \).

\( Var(Y) = n, \sigma = \sqrt{n} \).

Think of \( Y_1 + ... + Y_{i-1} \) & adding \( Y_i \).
with Prob. \( \frac{1}{2} \) go +1 & Prob. \( \frac{1}{2} \) go -1.
So it's an unbiased random walk.

We're trying to bound Prob. \( |Y| \) is large, but can't use Markov's since not nonnegative.

Instead of adding \( \pm 1 \) at each step, let's multiply or divide by \( 1+\lambda \) at each step for some tiny \( \lambda \).

Note, \( (1+\lambda_1) \times (1+\lambda_2) = 1 + \lambda_1 + \lambda_2 + \lambda_1 \lambda_2 \approx 1 + \lambda_1 + \lambda_2 \) for tiny \( \lambda_1, \lambda_2 \), or \( (1+\lambda_1) \times (1+\lambda_2) \approx e^{\lambda_1+\lambda_2} \approx 1 + \lambda_1 + \lambda_2 \) something.

So, Position $(1+\lambda)^n$ in new walk $\approx$ Position $n$ in old walk.

Set $\lambda = \frac{1}{\sqrt{n}}$.

Then $(1+\frac{1}{\sqrt{n}})^{y_1}(1+\frac{1}{\sqrt{n}})^{y_2}\dots(1+\frac{1}{\sqrt{n}})^{y_n} = (1+\frac{1}{\sqrt{n}})^y$.

if $y=\sqrt{n}$, Then $(1+\frac{1}{\sqrt{n}})^{\sqrt{n}} \approx e$.

but if $y=5\sqrt{n}$ Then $(1+\frac{1}{\sqrt{n}})^{5\sqrt{n}} \approx e^5$.

if $y=100\sqrt{n}$ Then $(1+\frac{1}{\sqrt{n}})^{100\sqrt{n}} \approx e^{100}$.

which is large so we can use Markov's ineq.

let \( Z_i := (1+\lambda)^{Y_i} \) & we'll choose \( \lambda \) later.

\( Z_i := \begin{cases} 1+\lambda & \text{w.p. } 1/2 \\ \frac{1}{1+\lambda} & \text{w.p. } 1/2 \end{cases} \).

let \( Z = Z_1 \times Z_2 \times \dots \times Z_n = (1+\lambda)^Y \).

& since the \( Y_i \)’s are independent so are the \( Z_i \)’s.

Note, \( Z \ge 0 \) so Markov's ineq. applies.

& \( E[Z] = E[Z_1 \times Z_2 \times \dots \times Z_n] = E[Z_1] \times E[Z_2] \times \dots \times E[Z_n] \) Since ... are independent.

\( E[Z_i] = \frac{1}{2}(1+\lambda) + \frac{1}{2}\left(\frac{1}{1+\lambda}\right) \)

\( = \frac{1}{2} \left( \frac{(1+\lambda) + \lambda^2 + 1}{1+\lambda} \right) = \frac{1}{2} \left( 2 + \frac{\lambda^2}{1+\lambda} \right) = 1 + \frac{\lambda^2}{2+2\lambda} \le 1 + \lambda^2 / 2 \).

Hence, \( E[Z] \le \left( 1 + \frac{\lambda^2}{2} \right)^n \).

\( X \ge \frac{n}{2} + t\sqrt{n} \iff \dots \iff Y \ge t\sqrt{n} \iff (1+\lambda)^Y \ge (1+\lambda)^{t\sqrt{n}} \iff Z \ge (1+\lambda)^{t\sqrt{n}} \).

\(\Pr\left(X \ge \frac{n}{2} + t\sqrt{n}\right) = \Pr\left(Z \ge (1+\lambda)^{t\sqrt{n}}\right) \le \frac{E[Z]}{(1+\lambda)^{t\sqrt{n}}} \le \frac{(1 + \frac{\lambda^2}{2})^n}{(1+\lambda)^{t\sqrt{n}}}\).

Fix \(\lambda = \frac{t}{\sqrt{n}}\).

Then: \(\Pr\left(X \ge \frac{n}{2} + t\sqrt{n}\right) \le \dots\) (marked "not correct!")
\(\le \frac{\left(1 + \frac{t^2}{2n}\right)^n}{\left(1 + \frac{t}{\sqrt{n}}\right)^{t\sqrt{n}}} \le \left(e^{t^2/2n}\right)^n = \dots = e^{-t^2/2}\).

To formalize, use

\(\mathbb{E}[Z_i] = 1 + \frac{\lambda^2}{2+2\lambda}\)

instead of

\(\mathbb{E}[Z_i] \le 1 + \frac{\lambda^2}{2}\).

- 2. set \(\lambda = e^{1/\sqrt{n}} - 1\)

instead of

\(\lambda = \frac{1}{\sqrt{n}}\).

## General form of Chernoff bounds: [Bernstein '24] [Chernoff '52]

let \( X_1, \dots, X_n \) be independent random variables where \( 0 \le X_i \le 1 \).

Let \( X = \sum_{i=1}^n X_i \) & \( \mu = E[X] \).

For all \( 0 < \epsilon \le 1 \),

\( \Pr\left( X \ge (1+\epsilon)\mu \right) \le e^{-\left(\frac{\epsilon^2}{3}\right)\mu} \)

\( \Pr\left( X \le (1-\epsilon)\mu \right) \le e^{-\left(\frac{\epsilon^2}{2}\right)\mu} \)

or \( \Pr\left( |X - \mu| \ge \epsilon\mu \right) \le 2e^{-\mu\epsilon^2/3} \).

Proof:

\( \Pr\left( X \ge (1+\epsilon)\mu \right) = \Pr\left( e^X \ge e^{(1+\epsilon)\mu} \right) = \Pr\left( e^{+X} \ge e^{+(1+\epsilon)\mu} \right) \le \frac{E[e^{+X}]}{e^{+(1+\epsilon)\mu}} \).
