
![](img/704c4163085b3594b6cf3b05535f948a_16_0.png)

Figure 1.1 Total Cost as a Function of Service Rate

Let C(μ) denote the expected steady-state total cost per unit time, when service rate μ is chosen. Then

```
C(μ) = c · μ + h · L(μ) ,
```

where L(μ) is the expected steady-state number in system. For a FIFO M/M/1 queue, it is well known (see, e.g., Gross and Harris [79]) that

```
L(μ) = λW(μ) = λ / (μ - λ) , (1.1)
```

where W(μ) is the expected steady-state waiting time in system.* Thus our optimization problem takes the form:

```
min C(μ) = c · μ + h · ( λ / (μ - λ) ) . (1.2)
```

Note that

```
C''(μ) = 2hλ / (μ - λ)^3 > 0 , for all μ > λ ,
```

so that C(μ) is convex in μ ∈ (λ, ∞). Moreover, C(μ) → ∞ as μ ↓ λ and as μ ↑ ∞. (See Figure 1.1.) Hence we can solve this problem by differentiating C(μ) and setting the derivative equal to zero:

```
C'(μ) = c - hλ / (μ - λ)^2 = 0 . (1.3)
```

* The expression (1.1) holds more generally for any work-conserving queue discipline that does not use information about customer service times. See, e.g., El-Taha and Stidham [60].

This yields the following expression for the unique optimal value of the service rate, denoted by \(\mu^*\):

\(\mu^* = \lambda + \sqrt{\frac{\lambda h}{c}}.\) (1.4)

The optimal value of the objective function is thus given by

\(C(\mu^*) = c \left( \lambda + \sqrt{\lambda h/c} \right) + \lambda h / \sqrt{\lambda h/c} = c\lambda + \sqrt{\lambda hc} + \sqrt{\lambda hc}.\)

This expression has the following interpretation. The term \(c \cdot \lambda\) represents the fixed cost of providing the minimum possible level of service, namely, \(\mu = \lambda\). The next two terms – both equal to \(\sqrt{\lambda hc}\) – represent, respectively, the service cost and the waiting cost associated with the optimal “surplus” service level, \(\mu^* - \lambda\). Note that an optimal solution divides the *variable cost* equally between service cost and waiting cost.

More explicitly, if one reformulates the problem in equivalent form with the *surplus service rate*, \(\tilde{\mu} := \mu - \lambda\), as the decision variable and removes the fixed cost term, \(c\lambda\), from the objective function, then the new objective function, denoted by \(\tilde{C}(\tilde{\mu})\), takes the form

\(\tilde{C}(\tilde{\mu}) = c\tilde{\mu} + h\lambda/\tilde{\mu}.\) (1.5)

The optimal value of \(\tilde{\mu}\) is given by

\(\tilde{\mu}^* = \sqrt{\frac{\lambda h}{c}},\)

and the optimal value of the objective function by

\(\tilde{C}(\tilde{\mu}^*) = c\sqrt{\lambda h/c} + \lambda h/\sqrt{\lambda h/c} = \sqrt{\lambda hc} + \sqrt{\lambda hc}.\)

It is the particular structure of the objective function (1.5) – the sum of a term proportional to the decision variable and a term proportional to its reciprocal – that leads to the property that an optimal solution equates the two terms, a property that of course does not hold in general when one is minimizing the sum of two cost terms. The general condition for optimality (cf. equation (1.3)) is that the *marginal increase* in the first term should equal the *marginal decrease* in the second term, not that the terms themselves should be equal. It just happens in this case that the latter property holds when the former does.

Readers familiar with inventory theory will note the structural equivalence of the objective function (1.5) to the objective function in the classical economic-lot-size problem and the resulting similarity between the formula for \(\tilde{\mu}^*\) and the economic-lot-size formula.

## 1.1.2 Extensions and Exercises

- 1. Constraints on the Service Rate. Suppose the service rate is constrained to lie in an interval, \(\mu \in [\underline{\mu}, \bar{\mu}]\). Characterize the optimal service rate, \(\mu^*\), in this case. Do the same for the case where the feasible values of \(\mu\) are discrete: \(\mu \in \{\mu_1, \mu_2, \dots, \mu_m\}\).

- 2. Nonlinear Waiting Costs. Suppose in the above model that the customer's waiting cost is a nonlinear function of the time spent by that customer in the system: \(h \cdot t^a\), if the time in system equals \(t\), where \(a > 0\). (Note that for \(a < 1\) the waiting cost \(h \cdot t^a\) is concave in \(t\), whereas for \(a > 1\) it is convex in \(t\).) Set up and solve the problem of choosing \(\mu\) to minimize the expected steady-state total cost per unit time, \(C(\mu)\). For what values of \(a\) is \(C(\mu)\) convex in \(\mu\)?

- 3. General Service-Time Distribution. Consider an M/GI/1 model, in which the generic service time \(S\) has mean \(E[S] = 1/\mu\) and second moment \(E[S^2] = 2\beta/\mu^2\), where \(\beta \ge 1/2\) is a given constant and \(\mu\) is the decision variable. (Thus the coefficient of variation of service time is given by \(\sqrt{var(S)}/E[S] = \sqrt{2\beta - 1}\), which is fixed.) In this case the Pollaczek-Khintchine formula yields

\(W(\mu) = \frac{1}{\mu} + \frac{\lambda\beta}{\mu(\mu - \lambda)}.\)

Set up the problem of determining the optimal service rate \(\mu^*\), with linear waiting cost rates. For what values of \(\beta\) is \(C(\mu)\) convex? If possible, find a closed-form expression for \(\mu^*\) in terms of the parameters \(\lambda, c, h,\) and \(\beta\). (The easy cases are when \(\beta = 1\) (e.g., exponentially distributed service time) and \(\beta = 1/2\) (constant service time, \(S \equiv 1/\mu\)).)

## 1.2 Optimal Arrival Rate

Now consider a FIFO M/M/1 queue in which the service rate \(\mu\) is fixed and the arrival rate \(\lambda\) is a decision variable.

### Examples

- 1. A machine center: at what rate \(\lambda\) should incoming parts (or subassemblies) be admitted into the work-in-process buffer?

- 2. A communication system: at what rate \(\lambda\) should messages (or packets) be admitted into the buffer before a communication channel?

### Performance Measures and Trade-offs

As \(\lambda\) increases, the throughput (number of jobs served per unit time) increases. (For \(\lambda < \mu\), the throughput equals \(\lambda\); for \(\lambda \ge \mu\), the throughput equals \(\mu\).) This is clearly a “good thing.” On the other hand, the congestion also increases as \(\lambda\) increases, and this is just as clearly a “bad thing.” Again a simple linear model offers one way of capturing the trade-off between the two performance measures.

### 1.2.1 A Simple Model with Deterministic Reward and Linear Waiting Costs

Suppose there is a deterministic reward \( r \) per entering customer and (as in the previous model) a waiting cost per customer which is linear at rate \( h \) per unit time in the system. Let \( B(\lambda) \) denote the expected steady-state net benefit per unit time. Then

```
\( B(\lambda) = \lambda \cdot r - h \cdot L(\lambda) , \quad (1.6) \)
```

where \( L(\lambda) \) is the steady-state expected number of customers in the system, expressed as a function of the arrival rate \( \lambda \). As in the previous section, we have \( L(\lambda) = \lambda W(\lambda) \), where \( W(\lambda) \) is the steady-state expected waiting time in the system, and (assuming a first-in, first-out (FIFO) queue discipline) \( W(\lambda) \) is given by

```
\( W(\lambda) = \frac{1}{\mu - \lambda} , \quad 0 \le \lambda < \mu , \)
```

with \( W(\lambda) = \infty \) for \( \lambda \ge \mu \). Again it follows from standard results in descriptive queueing theory that the long-run average cost equals the expected steady-state cost, if steady state exists (which is true if and only if \( \lambda < \mu \)). Otherwise the long-run average cost equals \( \infty \). Therefore, without loss of generality we assume \( \lambda < \mu \).

For the \( M/M/1 \) model, the problem thus takes the form:

```
\( \max_{\{\lambda \in [0, \mu)\} } r \cdot \lambda - h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) . \quad (1.7) \)
```

The presence of the constraint, \( \lambda \ge 0 \), makes this problem more complicated than the example of the previous section. Since \( B(\lambda) \to -\infty \) as \( \lambda \uparrow \mu \), we do not need to concern ourselves about the upper limit of the feasible region. But we must take into account the possibility that the maximum occurs at the lower limit, \( \lambda = 0 \).

Let \( \lambda^* \) denote the optimal arrival rate. Note that

```
\( B''(\lambda) = \frac{-2h\mu}{(\mu - \lambda)^3} < 0 , \quad \text{for all } \lambda < \mu , \)
```

so that \( B(\lambda) \) is strictly concave and differentiable in \( 0 \le \lambda < \mu \). Therefore its maximum occurs either at \( \lambda = 0 \) (if \( B'(0) \le 0 \)) or at the unique value of \( \lambda > 0 \) at which \( B'(\lambda) = 0 \) (if \( B'(0) > 0 \)).

It then follows from (1.6) that \( \lambda^* \) is the unique solution in \( [0, \mu) \) to the following conditions:

- - (Case 1) \( \lambda = 0 , \quad \text{if } r \le hL'(0) ; \quad (1.8) \)
- - (Case 2) \( r = hL'(\lambda) , \quad \text{if } r > hL'(0) . \quad (1.9) \)

Now for the \( M/M/1 \) queue,

```
\( L'(\lambda) = \frac{\mu}{(\mu - \lambda)^2} , \)
```

so that \( B'(0) \le 0 \) if \( r \le h/\mu \) and \( B'(0) > 0 \) if \( r > h/\mu \). Therefore

```
(Case 1) \( \quad \lambda^* = 0 , \quad \text{if } r \le h/\mu ; \)
```
