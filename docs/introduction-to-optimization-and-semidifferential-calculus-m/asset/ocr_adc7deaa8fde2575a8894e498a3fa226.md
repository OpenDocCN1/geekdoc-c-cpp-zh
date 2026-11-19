(ii) If there exists \( x \in U \) such that (3.26) is verified and if there exists a neighborhood \( V(x) \) of \( x \) such that \( f \) is convex on \( U \cap V(x) \), then
\(\forall y \in V(x) \cap U, \quad f(y) \ge f(x), \quad (3.27)\)
that is, \( x \) is a local minimizer of \( f \) on \( U \).

Proof. (i) If \( f \) has a local minimum at \( x \in U \), then there exists a ball \( B_\epsilon(x) = \{y \in \mathbb{R}^n : \|y-x\| < \epsilon\} \) of radius \( \epsilon, 0 < \epsilon \le 1 \), such that
\(\forall y \in U \cap B_\epsilon(x), \quad f(y) \ge f(x).\)

Given \( y \in U \), choose \( \bar{t} = \min\{\epsilon / (2\|y-x\|), 1\} \) so that for all \( t, 0 < t < \bar{t} \), we have \( ty + (1-t)x \in U \cap B_\epsilon(x) \). Hence,
\(\forall t \in ]0, \bar{t}], \quad f(x + t(y-x)) - f(x) = f(ty + (1-t)x) - f(x) \ge 0.\)

Dividing by \( t > 0 \), for all \( y \in U \),
\(\forall t \text{ such that } 0 < t \le \bar{t}, \quad \frac{f(x + t(y-x)) - f(x)}{t} \ge 0\)
and going to the limit as \( t \) goes to 0,
\(\forall y \in U, \quad df(x; y-x) \ge 0.\)

(ii) Since \( f \) is convex on \( U \cap V(x) \),
\(\forall y \in U \cap V(x), \forall t \in ]0, 1] \quad f(y + (1-t)x) \le t f(y) + (1-t)f(x)\)
and since \( f \) is semidifferentiable at \( x \) in the direction \( y-x \),
\( f(x + t(y-x)) - f(x) \le t[f(y) - f(x)] \Rightarrow df(x; y-x) \le f(y) - f(x).\)

So, if (3.26) is verified, then
\(\forall y \in U \cap V(x), \quad f(y) - f(x) \ge df(x; y-x) \ge 0\)
and \( x \) is a local minimizer of \( f \) on \( U \).

# 3.4 ▶ Arbitrary Convex Objective Function

Recall that we can associate with a function \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) and a set \( U \), the function \( f_U \) so that
\(\inf f(U) = \inf f_U(\mathbb{R}^n) \quad \text{and} \quad \text{argmin } f(U) = \text{argmin } f_U(\mathbb{R}^n). \quad (3.28)\)

If \(\text{dom } f_U = \emptyset\), then
\( f(x) = +\infty \text{ on } U \quad \text{and} \quad \text{argmin } f(U) = U. \quad (3.29)\)

If \(\text{dom } f_U \neq \emptyset\), then
\(\text{argmin } f(U) = \text{argmin } f_U(\mathbb{R}^n) \subset \text{dom } f_U = U \cap \text{dom } f, \quad (3.30)\)
but \(\text{argmin } f(U)\) might be empty.