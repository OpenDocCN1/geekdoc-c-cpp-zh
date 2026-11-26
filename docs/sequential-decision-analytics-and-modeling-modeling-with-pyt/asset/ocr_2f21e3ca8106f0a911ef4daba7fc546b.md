We emphasize that we write expectations simply as a way of indicating that we have to average over random information. We address the problem of computing these expectations next.

# 7.4.3 Policy evaluation

The objective functions for cumulative reward (given in (7.20)) and final reward (given in (7.22)) were both written using expectations, which is our way of saying that we are averaging over whatever is random. This is nice to write mathematically, but these are virtually never computable.

Whenever we have to take an expectation, it helps to assume that we are going to estimate the expectation through sampling. We first illustrate how to do this for the cumulative reward objective as given in (7.20). Here, we might have an uncertain quantity in the initial state $S_0$, such as uncertainty in how a market responds to price, the production of methane by an oil well, or how a patient might respond to a drug. Then, we have the exogenous information $W_1, \dots, W_T$, which could be observations of sales, the change in atmospheric temperatures, or how a patient responds to medication.

Let $\omega$ be a sample realization of all of these uncertain quantities. Assume that we generate a set of samples of all of these uncertain quantities and store them in a set $\Omega = \{\omega^1, \dots, \omega^K\}$. So, anytime we write $W_t(\omega)$, this is a sample realization of what we observe at time $t$. If we are using a policy $X^\pi(S_t|\theta)$, then we would follow the sample path of states $S_t(\omega)$, actions $x_t(\omega) = X^\pi(S_t(\omega)|\theta)$ and exogenous information $W_{t+1}(\omega)$ governed by our transition function

```
$S_{t+1}(\omega) = S^t(M_t(S_t(\omega), x_t(\omega), W_{t+1}(\omega))).$
```

Using our set of sample observations $\Omega$, we can approximate our expectation $\overline{F}^\pi(\theta)$ using

```
$\overline{F}^\pi(\theta) = \frac{1}{K} \sum_{k=1}^K \sum_{t=0}^T C(S_t(\omega^k), X^\pi(S_t(\omega^k)|\theta)). \quad (7.23)$
```

If we are using a final reward objective, we need to first estimate $x^{\pi,N}(\theta)$. If we follow sample path $\omega$, then we would write our final