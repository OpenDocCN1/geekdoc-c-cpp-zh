# 4.1.1.3 Preemptive-Resume Priority Queue Discipline

Suppose customers are served in order of class, with class 1 receiving the highest priority, class 2 next highest, and so forth. When a customer arrives to an empty system, that customer is placed immediately into service. At the completion of service, a customer from the highest-priority class among those in the queue is placed immediately into service. If a higher-priority customer arrives while a lower-priority customer is in service, that service is interrupted and the higher-priority customer is placed in service immediately. At the next instant when there is no higher-priority customers in the system, service of the lower-priority customer is resumed where it left off.

In this case the steady-state expected delay (waiting time in the queue), \(D_i(\lambda)\), depends on \(\lambda\) only through its first \(i\) components and is given by

\(D_i(\lambda) = \frac{\sum_{k=1}^i \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^i \lambda_k / \mu_k)},\)

when (4.7) holds, with \(D_i(\lambda) = \infty\) when (4.7) does not hold. In this context delay is defined as the waiting time in the queue before entering service for the first time. The steady-state expected waiting time in the system for class \(i\) is given by

\(W_i(\lambda) = D_i(\lambda) + \frac{(\sum_{k=1}^{i-1} \rho_k)(1/\mu_i)}{1 - \sum_{k=1}^{i-1} \rho_k} + \frac{1}{\mu_i}.\)

The second term in this expression is the expected waiting time in the queue after entering service for the first time, caused by preemption. The third term is the expected time in service. The sum of the second and third terms, namely,

\(\frac{1/\mu_i}{1 - \sum_{k=1}^{i-1} \rho_k},\)

constitutes the expected completion time, where the completion time is defined as the time from the first entrance into service until service is completed. The waiting-cost function, \(G_i(\lambda)\) for class \(i\) is given by

\(G_i(\lambda) = h_i W_i(\lambda)\)

when (4.7) holds, with \(G_i(\lambda) = \infty\) when (4.7) does not hold.

Again, it is easily verified that \(G_i(\lambda)\) defined in this way satisfies our basic assumptions; that is, \(G_i(\lambda)\) is differentiable and strictly increasing in \(\lambda_i \ge 0\), and differentiable and nondecreasing in \(\lambda_k \ge 0, k \neq i\).

# 4.2 General Multiclass Model: Optimal Solutions

As in our previous models, the solution to the decision problem depends on who is making the decision. In the case of multiple classes, the decision may be made by the individual customers, each concerned only with its own net utility (individual optimality), by an agent for the class as a whole (class optimality), or by a system operator, who might be interested in maximizing the aggregate