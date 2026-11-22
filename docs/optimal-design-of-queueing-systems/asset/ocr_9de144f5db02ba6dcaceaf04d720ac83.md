performs work at unit rate, as long as $V(t) > 0$. The probability measure governing the evolution of $V(t)$ is therefore completely determined by the probability measure $P$ governing $\Theta$, which in turn does not depend on the scheduling rule. Hence $\{V(t), t \ge 0\}$ is invariant with respect to scheduling rules $\phi \in \Phi$, both in terms of its sample-path evolution and probabilistically. It follows that the limiting average,

$$\lim_{t \to \infty} t^{-1} \int_0^t V(s) ds ,$$

(when it exists) is also invariant. When $\{V(t), t \ge 0\}$ is ergodic, that is, when

$$\lim_{t \to \infty} t^{-1} \int_0^t V(s) ds = E[V] , \text{w.p.1} ,$$

for a suitably chosen random variable $V$, then it follows that the expectation $E[V]$ is also invariant. For example, when the $WCSS$ under study is a $GI/GI/1$ queue (see the next section), the invariant expectation in question is the steady-state expected work in the system.

A customer (along with its associated work) passes through various states while in the system. When a customer enters the system, it enters the *primary queue* and remains there until it enters *service* for the first time. If preemption is allowed, then the customer may also spend time in the *secondary queue*, which consists of customers who are not currently in service but who have received some service and have been preempted at least once. (When preemption is not allowed, the secondary queue is always empty: $Y(t) = 0$, for all $t \ge 0$. In this case we shall refer to the primary queue simply as *the queue*.)

The work in the system can be classified similarly. We can write

$$V(t) = U(t) + Y(t) + Z(t) , t \ge 0 ,$$

where $U(t)$ is the work in the *primary queue* (the sum of the work requirements of all waiting customers who have not yet received any service), $Y(t)$ is the *work in the secondary queue* (the sum of the remaining work requirements of all waiting customers who have received some service), and $Z(t)$ is the *work in service* (the remaining work of the customer in service) at time $t \ge 0$.

Furthermore, when $\{U(t), t \ge 0\}, \{Y(t), t \ge 0\}, \text{and } \{Z(t), t \ge 0\}$ are ergodic, so that

$$\lim_{t \to \infty} t^{-1} \int_0^t U(s) ds = E[U] , \text{w.p.1} , \\ \lim_{t \to \infty} t^{-1} \int_0^t Y(s) ds = E[Y] , \text{w.p.1} , \\ \lim_{t \to \infty} t^{-1} \int_0^t Z(s) ds = E[Z] , \text{w.p.1} ,$$

then we have

$$E[V] = E[U] + E[Y] + E[Z] . \quad (A.7)$$