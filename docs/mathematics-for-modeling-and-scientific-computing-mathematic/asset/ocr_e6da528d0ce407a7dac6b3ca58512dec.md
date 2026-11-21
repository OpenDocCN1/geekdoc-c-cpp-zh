If $u$ is a solution of [3.13], by applying the chain rule, we obtain

$$ \frac{d}{ds} [u(s, X(s; t, x))] = (\partial_t u)(s, X(s; t, x)) + \frac{d}{ds} X(s; t, x) \times (\partial_x u)(s, X(s; t, x)) = ((\partial_t + a \partial_x) u)(s, X(s; t, x)) = -(u \times \partial_x a)(s, X(s; t, x)). $$

It then remains to integrate this simple linear equation, satisfied by \( s \mapsto u(s, X(s; t, x)) \), to obtain

$$ u(t, x) = u_{\text{init}}(X(0; t, x)) \, J(0; t, x), \tag{3.15} $$

with

$$ J(s; t, x) = \exp \left( \int_t^s (\partial_x a)(\sigma, X(\sigma; t, x)) \, d\sigma \right). \tag{3.16} $$

In fact, \( J(s; t; x) \) is nothing other than the Jacobian of the change in variable \( y = X(s; t, x) \) (or equivalently \( x = X(t; s, y) \)). By differentiating (3.14), we obtain that \( Y(s; t, x) = \partial_x X(s; t, x) \) satisfies

$$ \frac{d}{ds} Y(s; t, x) = (\partial_x a)(s, X(s; t, x)) \times Y(s; t, x), \quad Y(t; t; x) = 1. $$

Again, we have a simple linear differential equation whose solution is

$$ Y(s; t, x) = \exp \left( \int_t^s (\partial_x a)(\sigma, X(\sigma; t, x)) \, d\sigma \right). $$

We thus have \( J(s; t; x) = \partial_x X(s; t, x) \) and \( dy = J(s; t, x) \, dx \). In particular, we deduce from this that [3.13] is indeed a conservation equation since the change in variable \( y = X(0; t, x) \), \( dy = J(0; t; x) \, dx \) gives

$$ \int_{\mathbb{R}} u(t, x) \, dx = \int_{\mathbb{R}} u_{\text{init}}(X(0; t, x)) \, J(0; t, x) \, dx = \int_{\mathbb{R}} u_{\text{init}}(y) \, dy. $$

This treatment assumes that the characteristic curves \( X(s; t, x) \) are well-defined, i.e. that we can apply the Cauchy–Lipschitz theorem to solve [3.14]. For example, we assume that

+   h1) \( a \) is of class \( C^1 \),

+   h2) there exists \( C > 0 \), such that for all \( t, x \in \mathbb{R} \), we have \( |a(t, x)| \leq C(1 + |x|) \).