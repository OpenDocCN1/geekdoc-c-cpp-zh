ε_a falls below ε_s, the computation could be terminated with confidence that the root is known to be at least as accurate as the prespecified acceptable level.

Although it is always dangerous to draw general conclusions from a single example, it can be demonstrated that ε_a will always be greater than ε_s for the bisection method. This is because each time an approximate root is located using bisection as x_r = (x_l + x_u)/2, we know that the true root lies somewhere within an interval of (x_u - x_l)/2 = Δx/2. Therefore, the root must lie within ± Δx/2 of our estimate (Fig. 5.8). For instance, when Example 5.3 was terminated, we could make the definitive statement that

x_r = 14.5 ± 0.5

Because Δx/2 = x_r^{new} - x_r^{old} (Fig. 5.9), Eq. (5.2) provides an exact upper bound on the true error. For this bound to be exceeded, the true root would have to fall outside the bracketing interval, which, by definition, could never occur for the bisection method. As illustrated in a subsequent example (Example 5.7), other root-locating techniques do not always behave as nicely. Although bisection is generally slower than other methods, the

FIGURE 5.8 Three ways in which the interval may bracket the root. In [a] the true value lies at the center of the interval, whereas in [b] and [c] the true value lies near the extremes. Notice that the true value lies within ± Δx/2 of the estimate and the midpoint of the interval never exceeds half the interval length, or Δx/2.

![](bbox=[0.303, 0.383, 0.803, 0.683])

FIGURE 5.9 Graphical depiction of why the error estimate for bisection (Δx/2) is equivalent to the root estimate for the present iteration (x_r^{new}) minus the root estimate for the previous iteration (x_r^{old}).

![](bbox=[0.303, 0.713, 0.763, 0.963])