We might assume that the distribution is known with an unknown parameter. For example, imagine that \( W \) follows a Poisson distribution with mean \( \mu \) given by

\( f^W(w) = \frac{\mu^w e^{-\mu}}{w!}, \quad w = 0, 1, 2, \dots \)

We may assume that we know \( \mu \), in which case we could solve this problem using the analytical solution given at the beginning of the chapter. Assume, instead, that \( \mu \) is unknown, but with a known distribution

\( p_k^\mu = Prob[\mu = \mu_k] \).

Note that this distribution \( p^\mu = (p_k^\mu)_{k=1}^K \) would be modeled in our initial state \( S^0 \).

# 3.4 Designing policies

We have already introduced two choices of stepsize policies which we write as \( \alpha^\pi(S^n) \) to mimic our style elsewhere for writing policies.

A wide range of stepsize policies (often called stepsize rules) have been suggested in the literature. One of the simplest and most popular is the harmonic stepsize policy given by

\( \alpha^{harmonic}(S^n|\theta^{step}) = \frac{\theta^{step}}{\theta^{step} + n - 1} \).

Figure 3.1 illustrates the behavior of the harmonic stepsize rule for different values of \( \theta^{step} \).

The harmonic stepsize policy is also known as a deterministic policy, because we know its value for a given \( n \) in advance. The challenge with deterministic policies is that they are not allowed to adapt to the data. For this reason, it is often useful to use a stochastic rule. One of the earliest and simplest examples is Kesten's rule

\( \alpha^{kesten}(S^n|\theta^{step}) = \frac{\theta^{step}}{\theta^{step} + K^n - 1} \),

where \( K^n \) is a counter that counts how many times the gradient has switched direction. We determine this by asking if the product (or inner product, if \( x \) is a vector) \( (\nabla_x F(x^n, W^{n+1}))^T \nabla_x F(x^{n-1}, W^n) < 0 \). If