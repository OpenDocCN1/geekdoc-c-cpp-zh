the integral

```
$$ \int_a^b f(t, X(t)) dW(t) \qquad (4.2) $$
```

cannot be defined in the classical (Lebesgue/Stieltjes) manner. To deal with stochastic differential equations such as (4.1), Itô calculus (introduced by K. Itô in 1944) is required. The fundamental result, on which this calculus is based, is the Itô lemma.

**Theorem 4.3** Let \( f : [0, T] \times \mathbb{R} \to \mathbb{R} \) be a function continuously differentiable in its first argument and twice continuously differentiable in its second argument. Then the dynamics of \( Y(t) = f(t, X(t)) \) are given by

```
$$ df(t, X(t)) = \partial_t f(t, X(t)) dt + \partial_2 f(t, X(t)) dX(t) + \frac{1}{2} \partial_2^2 f(t, X(t)) d\langle X \rangle(t) $$
```

where \( \partial_t \) denotes the derivative with respect to the \( i \)-th argument and \( d\langle X \rangle(t) = (dX(t))^2 \) is the quadratic variation of \( X \), calculated according to the rules \( (dt)^2 = 0 \), \( dt \cdot dW(t) = 0 \) and \( (dW(t))^2 = dt \).

Setting \( \mu(t, X(t)) \equiv \mu \) and \( \sigma(t, X(t)) \equiv \sigma \), the solution to (4.1) becomes

```
$$ X(t) = X(0) + \mu t + \sigma W(t) \qquad (4.3) $$
```

which is commonly termed generalised Brownian motion. In the Black/Scholes framework, proportional returns of a stock \( S(t) \) are modelled by a trend plus a random term, i.e.

```
$$ dS(t) = S(t)(\mu dt + \sigma dW(t)) \qquad (4.4) $$
```

Setting \( dX(t) \equiv dW(t) \) and \( f(t, X(t)) = e^{(\mu - \frac{1}{2}\sigma^2)t + \sigma X(t)} \) in the Itô lemma, one easily verifies that the geometric Brownian motion

```
$$ S(t) = S(0) \exp \left\{ \left( \mu - \frac{1}{2} \sigma^2 \right) t + \sigma W(t) \right\} \qquad (4.5) $$
```

solves (4.4).

# 4.2.1 The Black/Scholes partial differential equation

To value an option, Black and Scholes (1973) use an arbitrage pricing approach. Since the stock price is the only source of uncertainty in this framework, suppose that a European call option paying

```
$$ C(T, S(T)) = \max(0, S(T) - K) \qquad (4.6) $$
```

at time \( T \) has a time \( t \le T \) price \( C(t, S(t)) \), which is a function of time and the current stock price. Consider a portfolio in \( V(t, S(t)) \) consisting of a long position in the call and a short position in

```
$$ \Delta = \partial_2 C(t, S(t)) \qquad (4.7) $$
```