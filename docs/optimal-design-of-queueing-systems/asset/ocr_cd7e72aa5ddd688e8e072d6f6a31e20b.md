is the customer's own waiting cost, \( hW(\lambda) \). By contrast, the formula for \( \lambda^* \) takes into account both the internal effect, \( hW(\lambda) \), and the external effect, \( h\lambda W'(\lambda) \).

It follows that individually optimizing customers can be induced to behave in a socially optimal way by charging each entering customer a fee or congestion toll equal to the external effect, \( h\lambda W'(\lambda) \). In this way arrival control can be decentralized, in the sense that each individual customer can be left to make its own decision. (Again, note that these results hold for any system in which \( W(\lambda) \) is a well defined function satisfying conditions (1)-(3). See Chapter 2 for further analyzing and generalizing.)

# 1.3 Optimal Arrival Rate and Service Rate

Now let us consider an \( M/M/1 \) queue in which both the arrival rate \( \lambda \) and the service rate \( \mu \) are decision variables. We shall use a reward/cost model that combines the features of the models of the last two sections. There is a reward \( r \) per entering customer, a waiting cost \( h \) per unit time per customer in the system, and a service cost \( c \) per unit time per unit of service rate. The objective function (to be maximized) is the steady-state expected net benefit per unit time, \( B(\lambda, \mu) \), that is,

```
\( B(\lambda, \mu) = \lambda - r - h \cdot L(\lambda, \mu) - c \cdot \mu, \quad 0 \le \lambda < \mu ,\)
```

with \( B(0, 0) = 0 \). (Note that \( B(\lambda, \mu) \) has a discontinuity at \( (0, 0) \).) If \( c \ge r \), then obviously the optimal solution is \( \lambda^* = \mu^* = 0 \), with net benefit \( B(0, 0) = 0 \), since for all \( 0 \le \lambda < \mu \) we have \( B(\lambda, \mu) < 0 \). Henceforth we shall assume that \( c < r \), in which case we can exclude the point \( (0, 0) \) and restrict attention to the region \( \{(\lambda, \mu) : 0 \le \lambda < \mu \} \), since it contains pairs \( (\lambda, \mu) \) for which \( B(\lambda, \mu) > 0 \). Note that \( B(\lambda, \mu) \) is continuously differentiable over this region.

Following the program of the previous two sections, let us use the first-order optimality conditions to try to identify the optimal pair, \( (\lambda^*, \mu^*) \). Differentiating \( B(\lambda, \mu) \) with respect to \( \lambda \) and \( \mu \) and setting the derivatives equal to zero leads to the equations,

```
\(\frac{\partial}{\partial \lambda} B(\lambda, \mu) = r - h \cdot \frac{\partial}{\partial \lambda} L(\lambda, \mu) = 0 ,\)
\(\frac{\partial}{\partial \mu} B(\lambda, \mu) = -h \cdot \frac{\partial}{\partial \mu} L(\lambda, \mu) - c = 0 .\)
```

Since \( L(\lambda, \mu) = L(\mu / (\mu - \lambda)) \), for \( 0 \le \lambda < \mu \), we have

```
\(\frac{\partial}{\partial \lambda} L(\lambda, \mu) = \frac{\mu}{(\mu - \lambda)^2} , \quad \frac{\partial}{\partial \mu} L(\lambda, \mu) = \frac{-\lambda}{(\mu - \lambda)^2} ,\)
```

from which we obtain the following two simultaneous equations for \( \lambda \) and \( \mu \),

```
\(\frac{h \cdot \mu}{(\mu - \lambda)^2} = r ,\)
```