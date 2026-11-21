Therefore, it is convenient to consider the right hand side of equation [1.1] as “a function in the state variable, with the time variable as a parameter”. (almost) every \( t \in I \), we assume that \( y \mapsto f(t, y) \) is a function in \( C_{\mu}(\Omega; \mathbb{R}^d) \). We say that \( f \in L^1(I; C_{\mu}(\Omega)) \) when there exists an \( L \in L^1(I) \) with strictly positive values, such that for all \( x, y \in \Omega \)

\( |f(t, x)| \le L(t), \quad |f(t, x) - f(t, y)| \le L(t) \mu(|x - y|). \) [1.4]

# THEOREM 1.4 (Osgood theorem).-

Let \( \mu : [0, \infty[ \to [0, \infty[ \) be a continuous, strictly increasing function, such that \( \mu(0) = 0 \). Assume further that

\( \int_0^\infty \frac{ds}{\mu(s)} = +\infty. \) [1.5]

Let \( I \) be an interval of \( \mathbb{R} \) that contains \( t_{\text{init}} \) and \( f \in L^1(I; C_{\mu}(\Omega)) \). Then, for every \( y_{\text{init}} \in \Omega \), there is an interval \( \mathscr{S} \subset I \) containing \( t_{\text{init}} \), such that the equation [1.1] has a unique solution \( t \mapsto y(t) \) defined on \( \mathscr{S} \). Equation [1.1] is understood in the sense of [1.3] being satisfied. (We say that \( y \) is a *mild solution* of [1.1].)

# PROOF.-

In fact, this statement raises two questions of a somewhat different nature. We can easily adapt the proof of the Cauchy–Peano theorem to demonstrate the existence of a continuous solution to [1.3] with the simple assumption that \( f \in L^1(I; C(\Omega)) \). However, this does not justify uniqueness, which has been found to be wrong, with the mere continuity of \( f \). Extending uniqueness to functions satisfying [1.4] is a result due to [OSG 98]. Another problem is to justify the convergence of the sequence of Picard iterations. Given \( y_0 \in C^0[]t_{\text{init}}, \infty[\), then

\( y_{k+1}(t) = y_{\text{init}} + \int_{t_{\text{init}}}^t f(s, y_k(s)) \, \mathrm{d}s, \) [1.6]

converges to one (and therefore *the*) solution of [1.3]. This issue has been studied for its part in [WIN 46].

Let us first prove uniqueness. Suppose that there are two solutions, \( y_1 \) and \( y_2 \), to [1.3], and define \( z = |y_2 - y_1| \). Therefore, for \( t \ge t_{\text{init}} \), we obtain

\( 0 \le z(t) \le \int_{t_{\text{init}}}^t L(s) \, \mu(z(s)) \, \mathrm{d}s, \quad z(t_{\text{init}}) = 0. \)

We then focus on functions \( \alpha : [t_{\text{init}}, \infty[ \to [0, \infty[ \), such that

\( 0 \le \alpha(t) \le \alpha_0 + \int_{t_{\text{init}}}^t L(s) \, \mu(\alpha(s)) \, \mathrm{d}s. \)