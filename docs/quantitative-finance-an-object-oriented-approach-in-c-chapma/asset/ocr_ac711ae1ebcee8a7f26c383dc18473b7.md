lognormal, allowing one to calculate the time \( t < T_1 \) value of the M-Binary as

\( V_i = B(t, T_m) E[V_{T_m}] = \beta N_m(Sh; SCS) \prod_{j=1}^n (X_{i(j)}(t))^{\alpha_j} \quad (4.52) \)

where \( N_m(\cdot; SCS) \) is the cumulative distribution function of the \( m \)-variate normal distribution with mean 0 and covariance matrix \( SCS \), and

\(\begin{aligned} \beta &= B(t, T) \exp \left\{ \alpha^\top \mu + \frac{1}{2} \alpha^\top \Gamma \alpha \right\} & \text{scalar} \\ h &= D^{-1}(\ell + A(\mu + D \alpha)) & \text{vector} \\ C &= D^{-1}(A \Gamma A^T) D^{-1} & \text{matrix} \end{aligned}\)

\( A \) and \( S \) are matrices and \( \alpha \) is a vector as per (4.51), and \( \mu \) is an \( n \)-dimensional vector with

\( \mu_j = - \ln \frac{B(t, T_{k(j)})}{T_{k(j)}(t, T_{k(j)})} - \frac{1}{2} \int_t^{T_{k(j)}} \sigma^2_{X_{i(j)}}(s) ds \quad (4.53) \)

\( \Gamma \) is the \( n \times n \) covariance matrix of logarithmic asset prices for the \( n \) (asset,time) combinations, i.e.,

\( \Gamma_{jl} = \int_t^{\min(T_{k(j)}, T_{k(l)})} \sigma_{X_{i(j)}}(s) \sigma_{X_{i(l)}}(s) ds \quad (4.54) \)

Furthermore, \( \ell \) is an \( m \)-dimensional vector with

\( \ell_i = \left( \sum_{j=1}^n A_{ji} \ln X_{i(j)}(t) \right) - \ln a_i \quad (4.55) \)

Lastly, \( D \) is an \( m \times m \) diagonal matrix given by

\( D^2 = \text{diag}(A \Gamma A^T) \quad (4.56) \)

# 4.3.2 M-Binaries with exercise dimension one

In (4.52), the dimension of the required normal distribution is the *exercise dimension*, i.e. the number of indicator functions multiplied together to form the “payoff indicator”. For a substantial number of common exotic payoffs, this dimension is one, and thus only a univariate normal distribution is required to price these options.

The simplest M-Binary is a cash-or-nothing option with payoff

\( \mathbb{I}\{S X_1(T_1) > a_1\} \quad (4.57) \)

i.e. we have \( N = M = n = m = 1 \) and

\( \alpha = 0 \quad A = 1 \quad a = a_1 \quad i(1) = 1 \quad \bar{k}(1) = 1 \)

where \( S = 1 \) or \( -1 \) depending on whether we have an “up” or “down” type