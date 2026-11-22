considering, in which the waiting costs depend only on the total arrival rate, one might hope that this problem would not occur. As we shall see, however, even in this much simpler model the total waiting-cost per unit time is not in general jointly convex in \(\lambda\), even when each class-\(i\) waiting-cost function, \(G_i(\lambda)\), is convex in \(\lambda\). As a result the objective function for social optimization may fail to be jointly concave.

To see what can happen, consider a system with two classes. (The extension to more than two classes is straightforward.) In this case, the objective function for social optimization takes the form,

\(\mathcal{U}(\lambda_1, \lambda_2) = U_1(\lambda_1) + U_2(\lambda_2) - f(\lambda_1, \lambda_2),\)

where \(f(\lambda_1, \lambda_2) := \lambda_1 G_1(\lambda_1 + \lambda_2) + \lambda_2 G_2(\lambda_1 + \lambda_2)\). That is, \(f(\lambda_1, \lambda_2)\) is the total waiting cost per unit time expressed as a function of the two flows, \(\lambda_1\) and \(\lambda_2\).

Let us assume that \(G_i(\lambda)\) is convex in \(\lambda\), and \(G_i(\lambda) \to \infty\) as \(\lambda \to \infty\), \(i = 1, 2\) (as is the case, for example, in the \(M/GI/1\) queue with linear arrival costs and \(FIFO\) queue discipline.) Then Assumptions 5 and 6 both hold. We have shown that both the individual optimization and the class optimization problem have unique solutions in this case, but, as we shall see presently, the social optimization problem may not.

As a consequence of the assumed convexity of \(G_i(\cdot)\), \(i = 1, 2\), the combined waiting-cost function, \(f(\lambda_1, \lambda_2)\) is convex in \(\lambda_1\) and convex in \(\lambda_2\). To check for joint convexity, we evaluate

\(\Delta := \left( \frac{\partial^2 f}{\partial \lambda_1^2} \right) \left( \frac{\partial^2 f}{\partial \lambda_2^2} \right) - \left( \frac{\partial^2 f}{\partial \lambda_1 \partial \lambda_2} \right)^2\)

and check to see if \(\Delta\) is nonnegative. Now

\(\frac{\partial^2 f}{\partial \lambda_1^2} = 2A + C, \quad \frac{\partial^2 f}{\partial \lambda_2^2} = 2B + C, \quad \frac{\partial^2 f}{\partial \lambda_1 \lambda_2} = A + B + C,\)

where

\(A := G'_1(\lambda_1 + \lambda_2) ; \quad B := G'_2(\lambda_1 + \lambda_2) ; \quad C := \lambda_1 G''_1(\lambda_1 + \lambda_2) + \lambda_2 G''_2(\lambda_1 + \lambda_2) .\)

It follows that

\(\Delta = (2A + C)(2B + C) - (A + B + C)^2\)
\(= 4AB + 2(4 + B)C + C^2 - (A + B)^2 - 2(A + B)C - C^2\)
\(= 4AB - A^2 - 2AB - B^2\)
\(= -(A - B)^2,\)

which is strictly negative unless \(A = B\), that is, unless \(G'_1(\lambda_1 + \lambda_2) = G'_2(\lambda_1 + \lambda_2)\). Thus \(f(\lambda_1, \lambda_2)\) is not in general a jointly convex function of \(\lambda_1\) and \(\lambda_2\).

In the special case of a system with linear waiting costs, we have \(G_i(\cdot) = b_i \cdot W(\cdot)\), where \(W(\lambda)\) is the expected waiting time in the system for a customer (regardless of class). In this case we see that \(\Delta = -((b_1 - b_2)W'(\lambda_1 + \lambda_2))^2,\)