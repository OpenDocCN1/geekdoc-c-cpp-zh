where \(\lambda = \sum_{k \in M} \lambda_k\). Without loss of generality, we shall assume here that \(\delta_i = 0\), for all \(i \in M\). (To accommodate nonzero tolls, simply replace \(r_i\) by \(r_i - \delta_i\) throughout the analysis.)

Given fixed values of the arrival rates, \(\lambda_k, k \neq i\), the optimal strategy for the manager of class \(i\) is therefore to choose a value for \(\lambda_i\) such that

\(\lambda_i = \arg \max_{(\lambda_i \ge 0)} \{ \lambda_i (r_i - G_i(\lambda_i + \bar{\lambda}_i)) \} , \quad (4.59)\)

where

\(\bar{\lambda}_i := \sum_{k \neq i} \lambda_k = \lambda - \lambda_i .\)

For each \(i \in M\) the following $KKT$ conditions are necessary for \(\lambda_i\) to maximize \(B_i(\lambda)\), with \(\lambda_k\) fixed for \(k \neq i\):

\(r_i \le G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i) , \quad (4.60)\)
\(r_i = G_i(\lambda_i + \bar{\lambda}_i) + \lambda_i G'_i(\lambda_i + \bar{\lambda}_i), \text{ if } \lambda_i > 0 . \quad (4.61)\)

Therefore, (4.48) and (4.49) must hold simultaneously for all \(i \in M\) in order for an allocation \(\lambda = (\lambda_i, i \in M)\) to be class optimal.

We shall focus our attention in this section on the special case of an \(M/GI/1\) queue with linear waiting costs and FIFO discipline. We shall also assume that the service times are class independent. To summarize, then, we make the following assumption:

# Assumption 7

+   1. the utility function for each class is linear: \(U_i(\lambda_i) = r_i \cdot \lambda_i, i \in M\), where \(r_1 > r_2 > \cdots > r_m\);

+   2. the queue discipline is FIFO,

+   3. the facility operates as an \(M/GI/1\) queue in steady state, with a service-time distribution that is class independent with mean \(\mathbf{E}[S] = 1/\mu\) and second moment \(\mathbf{E}[S^2] = 2\beta/\mu^2\);

+   4. the waiting-cost function for each class \(i\) is linear in the expected (steady-state) waiting time in the system with \(h_i =\) waiting cost per unit time, \(i \in M\).

We already know (cf. Section 4.4.2) that in this case Assumption 6 is satisfied and therefore there exists a unique class-optimal allocation, \(\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)\). Under Assumption 7 we shall be able to derive closed-form expressions for the class-optimal arrival rates.

Let \(W(\lambda)\) denote the expected steady-state waiting time in the system when the \(\lambda = \sum_{k \in M} \lambda_k\), the total arrival rate. (Assumption 7 (2) and (3) imply that the expected steady-state waiting time in the system is independent of class and depends only on the total arrival rate \(\lambda\).) From the Pollaczek-Khintchine formula we have

\(W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} ,\)