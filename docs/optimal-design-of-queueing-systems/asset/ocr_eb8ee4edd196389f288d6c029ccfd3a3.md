tity, \(\delta\). The differential equation is now

\(\frac{d}{dt}\lambda(t) = \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta]) \quad (3.36)\)

As we already observed, a stationary point \(\lambda\) of this system, which satisfies (3.30), (3.31), is a Nash equilibrium for individually optimizing customers when entering customers are charged the toll \(\delta\). In fact, it is the unique Nash equilibrium corresponding to the toll \(\delta\) and the dynamic algorithm (3.36) converges globally to this equilibrium.

To prove the latter two assertions, define a new net utility function, \(\hat{U}\), as follows:

\(\hat{U}(\lambda) := U(\lambda) - \int_0^\lambda (G(v) + \delta) dv.\)

It is easily seen that \(\hat{U}(\lambda)\) is concave in \(\lambda\) under our assumptions. (In fact, the waiting-cost function, \(G(\lambda)\), need not be convex, just nondecreasing.) Thus \(\hat{U}(\lambda)\) has a unique global maximum, which is the unique solution to the \(KKT\) conditions. But in this case the \(KKT\) conditions are equivalent to the above conditions for a Nash equilibrium.

The new net utility function \(\hat{U}(\cdot)\) is a Lyapunov function for the dynamical system governed by the differential equation (3.36), as can be seen by the following argument. Consider \(\hat{U}(\lambda(t))\), where \(\lambda(t)\) satisfies the differential equation (3.36). We have

\(\frac{d}{dt}\hat{U}(\lambda(t)) = U'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t)\)
\(= \omega(U'(\lambda(t)) - [G(\lambda(t)) + \delta])^2\)

from which we see that \(\hat{U}(\lambda(t))\) is strictly increasing over time unless the quantity in parentheses on the last line equals zero, that is, unless \(\lambda(t)\) is a solution to the first-order conditions. It follows that the algorithm converges (with strictly increasing aggregate utility) to the unique solution to the first-order conditions, which, as we have noted, is a Nash equilibrium for individually optimizing customers when charged the fixed toll \(\delta\).

We have also shown that the stationary point to which the algorithm converges maximizes the aggregate transformed utility, \(\hat{U}(\lambda)\). But this objective function does not have an obvious economic interpretation.

Of course, if one sets the fixed toll at each resource equal to the external effect at that resource at the globally optimal flow allocation for Problem (\(P\)), then the Nash equilibrium to which the algorithm globally converges will be globally optimal flow allocation. But implementing this version of the algorithm requires that the system manager know the globally optimal flow allocation and the associated external effect. In many, if not most applications, this may be an unrealistic assumption. By contrast, the algorithm with a time-varying toll equal to the external effect associated with the *current usage* of the system can be implemented without foreknowledge of the optimal solution.