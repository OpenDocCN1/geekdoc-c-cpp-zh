
Examples of service-time-independent scheduling rules are the first-in, first-out (FIFO), last-in, first-out (LIFO), and service-in-random-order (SIRO) queue disciplines.

Consider an arbitrary regenerative and STI rule, \(\phi \in \Phi\). Let \(D^{(n)}\) denote the delay (waiting time in the primary queue), \(n \ge 1\). Suppose that \(\rho = \lambda E[S] < 1\). Then the stochastic processes \(\{D^{(n)}\}\), \(\{U(t)\}\), \(\{Y(t)\}\), and \(\{V(t)\}\) are regenerative with respect to the beginnings of successive busy periods and the length of a busy cycle and the number of customers served in a busy cycle both have finite mean. Let \(D\), \(U\), \(Y\), and \(V\) have the steady-state distributions of \(D^{(n)}\), \(U(t)\), \(Y(t)\), and \(V(t)\), respectively. The following theorem generalizes the results previously given for the FIFO queue discipline (cf. proof of equation (A.10)).

**Theorem A.4** Consider a GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are regenerative and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[U] = \lambda E[S]E[D] = \rho E[D], \tag{A.14}
\]

and therefore

\[
E[V] = \rho E[D] + E[Y] + \lambda E[S^2]/2, \tag{A.15}
\]

for all \(\phi \in \Phi\). The quantities \(E[V]\) and \(\rho E[D] + E[Y]\) are invariant over all \(\phi \in \Phi\).

**Proof** Since the scheduling rules \(\phi \in \Phi\) are STI, \(D^{(n)}\) and \(S^{(n)}\) are independent for all \(n \ge 0\), for all \(\phi \in \Phi\), it follows by a sample-path argument (cf., e.g., Chapter 6 of El-Taha and Stidham [60]) that (A.14) and (A.15) hold for all \(\phi \in \Phi\). The invariance of \(E[V]\) has already been established in the more general setting of a WCSS. The invariance of \(\rho E[D] + E[Y]\) follows from (A.15) and the invariance of \(E[V]\) and \(\lambda E[S^2]/2\).

Note that \(E[D]\) and \(E[Y]\) are not in general invariant over \(\phi \in \Phi\), although the quantity \(\rho E[D] + E[Y]\) is.

## A.2.2 Example: Multi-Class GI/GI/1 Queue

Consider the example of a GI/GI/1 WCSS as described at Section A.2.1, in which the admissible scheduling rules, \(\phi \in \Phi\), are regenerative. Now suppose there are \(m\) classes of customers, numbered \(i = 1, ..., m\). Independent of the state and history of the system at the \(n\)-th arrival point \(A^{(n)}\), the \(n\)-th arriving customer belongs to class \(i\) with probability \(\lambda_i / \lambda\), where \(\lambda_i > 0\), \(i \in M = \{1, ..., m\}\), and \(\sum_{i \in M} \lambda_i = \lambda\). Let \(\{S^{(n)}, n \ge 1\}\) denote the sequence of work requirements for customers of class \(i, i \in M\). We assume that, for each \(i \in M\), \(\{S^{(n)}, n \ge 1\}\) is a sequence of i.i.d. random variables and that these sequences are independent among different classes. Let \(S_i\) have the common distribution function, \(F_i(t)\), of \(S_i^{(n)}, n \ge 1\). Let \(\mu_i := (E[S_i])^{-1}\), and \(\rho_i := \lambda_i / \mu_i, i \in M\).

The following exercises show that these assumptions are compatible with our general assumptions for a GI/GI/1 WCSS, stated at the beginning of Section A.2.1.

Exercise 1 Show that the work requirements, \(S^{(n)}, n \ge 1\), of the customers arriving at the time points, \(A^{(n)}, n \ge 1\), are i.i.d., and distributed as a generic random variable \(S\) with distribution function \(F(t)\) given by

\[
F(t) = \sum_{i \in M} \left( \frac{\lambda_i}{\lambda} \right) F_i(t),
\]

and expectation

\[
\mathrm{E}[S] = \sum_{i \in M} \left( \frac{\lambda_i}{\lambda} \right) \mathrm{E}[S_i] = \frac{1}{\lambda} \sum \rho_i. \tag{A.16}
\]

Exercise 2 Let \(A_i^{(n)}\) denote the time point at which the \(n\)-th customer of class \(i\) arrives, \(n \ge 1, i \in M\) (\(A_i^{(0)} = 0\)). Show that the class-\(i\) interarrival times, \(\{A_i^{(n)} - A_i^{(n-1)}, n \ge 1\}\), are i.i.d., and distributed as a generic random variable \(A_i\) with distribution function, \(G_i(t)\), given by

\[
G_i(t) = \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) P\{A^{(n)} \le t\},
\]

and expectation

\[
\mathrm{E}[A_i] = \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) \mathrm{E}[A^{(n)}]
= \sum_{n=1}^\infty (1 - \lambda_i/\lambda)^{n-1} (\lambda_i/\lambda) (n/\lambda)
= 1/\lambda_i.
\]

Note that it follows from (A.16) that \(\rho = \lambda \mathrm{E}[S] = \sum_{i \in M} \rho_i\).

Let \(V_i(t)\), \(U_i(t)\), and \(Y_i(t)\) denote, respectively, the class-\(i\) work in the system at time \(t\), the class-\(i\) work in the primary queue, and the class-\(i\) work in the secondary queue at time \(t, t \ge 0\). Let \(D_i^{(n)}\) denote the delay (waiting time in the primary queue) of the \(n\)-th class-\(i\) customer, \(n \ge 1\). The same expressions, without the arguments \(t\) or \(n\), will denote the corresponding steady-state versions, which are well defined for each scheduling rule \(\phi \in \Phi\), provided \(\rho = \sum_{i \in M} \rho_i < 1\). (These properties follow from the theory of regenerative processes.) The following theorem is a class-by-class analogue of Theorem A.4. The proof is similar.

**Theorem A.5** Consider a multiclass GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi_m\) are regenerative and service-time independent within each class \(i \in M\). Suppose \(\rho = \sum_{i \in M} \rho_i < 1\). Then

\[
E[U_i] = \rho_i E[D_i], \tag{A.17}
\]

\[
E[V_i] = \rho_i E[D_i] + E[Y_i] + \lambda_i E[S_i^2] / 2, \tag{A.18}
\]

\(i \in M\), for all \(\phi \in \Phi_m\).

Note that \(\lambda_i E[S_i^2] / 2\) (the expected steady-state class-\(i\) work in service) is invariant, whereas \(E[V_i]\), \(E[U_i]\), \(E[Y_i]\), and \(E[D_i]\) typically depend on the scheduling rule, for each \(i \in M\). Note also that

\[
\sum_{i \in M} \lambda_i E[S_i^2] / 2 = \lambda \sum_{i \in M} \left(\frac{\lambda_i}{\lambda}\right) E[S_i^2] / 2 = \lambda E[S^2] / 2.
\]

Since \(V(t) = \sum_{i \in M} V_i(t)\), \(U(t) = \sum_{i \in M} U_i(t)\), and \(Y(t) = \sum_{i \in M} Y_i(t)\), by summing (A.18) over \(i \in M\) one recovers equation (A.15).

## A.3 GI/GI/1 WCSS with Nonpreemptive Scheduling Rules

Consider again a GI/GI/1 WCSS as defined in Section A.2.1. In this section we focus on nonpreemptive regenerative scheduling rules. As we noted, when the scheduling rule is nonpreemptive, \(Y(t) = 0\) for all \(t \ge 0\). As a result, many of the expressions derived in Section A.2 simplify and stronger invariance results apply.

We begin with the special case of service-time-independent rules.

### A.3.1 Service-Time-Independent Scheduling Rules

The following corollary of Theorem A.4 is immediate.

**Corollary A.6** Consider a GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are nonpreemptive, regenerative, and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[U] = \lambda E[S]E[D] = \rho E[D], \tag{A.19}
\]

and

\[
E[V] = \rho E[D] + \lambda E[S^2] / 2, \tag{A.20}
\]

for all \(\phi \in \Phi\). The expectations \(E[U]\), \(E[V]\) and \(E[D]\) are invariant over all \(\phi \in \Phi\).

Let \(W^{(n)} = D^{(n)} + S^{(n)}\) denote the waiting time in the system of customer \(n\), \(n \ge 1\). Let \(W\) have the steady-state distribution of \(W^{(n)}\). Then it follows from Corollary A.6 that \(W = D + S\) is also invariant over all \(\phi \in \Phi\).

### A.3.1.1 M/GI/1 Queue

Now suppose the arrival process is Poisson. Since the FIFO queue discipline is an example of a regenerative STI scheduling rule, we can assume a FIFO discipline for the purpose of evaluating all the invariant expectations in the formula (A.20). For an M/GI/1 WCSS, we have already seen (cf. Corollary A.3) that \(E[V]\) is invariant among all regenerative \(\phi \in \Phi\) and given by (A.12). (Recall that, without the restriction to nonpreemptive STI rules, \(E[U]\) and \(E[D]\) are not in general invariant.) Now, with the additional restriction to nonpreemptive STI scheduling rules, we have the following additional result.

**Corollary A.7** Consider an M/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi\) are nonpreemptive, regenerative, and STI. Suppose \(\rho = \lambda E[S] < 1\). Then

\[
E[V] = E[D] = \left( \frac{1}{1-\rho} \right) \frac{\lambda E[S^2]}{2}, \tag{A.21}
\]

\[
E[U] = \left( \frac{\rho}{1-\rho} \right) \frac{\lambda E[S^2]}{2}, \tag{A.22}
\]

for all \(\phi \in \Phi\).

### A.3.2 Multi-Class GI/GI/1 WCSS

Consider the multi-class GI/GI/1 WCSS introduced in Section A.2.2. Within the admissible set \(\Phi\), we now restrict attention to nonpreemptive regenerative scheduling rules which are service-time independent (e.g., FIFO) within each class \(i\). The class of all such scheduling rules will be denoted \(\Phi_m\).

The following corollary of Theorem A.5 is immediate.

**Corollary A.8** Consider a multiclass GI/GI/1 WCSS in which the scheduling rules \(\phi \in \Phi_m\) are regenerative and nonpreemptive, and service-time independent within each class \(i \in M\). Suppose \(\rho = \sum_{i \in M} \rho_i < 1\). Then

\[
E[U_i] = \rho_i E[D_i], \tag{A.23}
\]

\[
E[V_i] = \rho_i E[D_i] + \lambda_i E[S_i^2]/2, \tag{A.24}
\]

\(i \in M\), for all \(\phi \in \Phi_m\).

### A.3.2.1 Conservation Laws for Multi-Class Queues under Nonpreemptive Rules

Consider an arbitrary scheduling rule \(\phi \in \Phi_m\). We can write equation (A.24) in equivalent form as

\[
E[V_i] = \rho_i E[D_i] + \rho_i \gamma_i, \tag{A.25}
\]

where \(\gamma_i := E[S_i^2]/2E[S_i]\). Summing both sides of this equation and equation (A.23) over \(i \in M\) and combining the results, we conclude that the vector, \((E[D_1], \dots, E[D_m])\), of expected steady-state delays satisfies the conservation law,

\[
\sum_{i \in M} \rho_i E[D_i] = E[U] = E[V] - \sum_{i \in M} \rho_i \gamma_i, \tag{A.26}
\]

in which the right-hand-side is invariant over \(\phi \in \Phi_m\).

Since \(E[W_i] = E[D_i] + E[S_i]\), this leads to the following conservation law satisfied by the vector, \((E[W_1], \dots, E[W_m])\), of expected steady-state waiting times in the system:

\[
\sum_{i \in M} \rho_i E[W_i] = E[U] + \sum_{i \in M} \rho_i E[S_i] = E[V] + \sum_{i \in M} \rho_i \left( \frac{1}{\mu_i} - \gamma_i \right). \tag{A.27}
