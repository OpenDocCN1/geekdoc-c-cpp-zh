# 3.2 Basic model

# 3.2.1 State variables

The state variable captures the information we have at time \( n \) that we need, along with the policy and the exogenous information, to compute the state at time \( n+1 \). For our search procedure in Equation (3.3), our state variable is given by

```
\( S^n = (x^n). \)
```

# 3.2.2 Decision variables

The trick with this problem is recognizing the decision variable. It is tempting to think that \( x^n \) is the decision, but in the context of this algorithm, the real decision is the stepsize \( \alpha_n \). As with all of our sequential decision problems, the decision (that is, the stepsize) is determined by what is typically referred to as a stepsize rule, but is sometimes called a stepsize policy that we denote by \( \alpha^\pi(S^n) \).

Normally we introduce policies later, but to help with the understanding the model, we are going to start with a basic stepsize policy called a harmonic stepsize rule given by

```
\( \alpha^{harmonic}(S^n|\theta^{step}) = \frac{\theta^{step}}{\theta^{step} + n - 1}. \)
```

This is a simple deterministic stepsize rule, which means that we know in advance the stepsize \( \alpha_n \) once we know \( n \). Below we introduce a more interesting stochastic stepsize policy that requires a richer state variable.

We are also going to let \( X^\pi(S^n) \) be the value of \( x^n \) determined by stepsize policy \( \alpha^\pi(S^n) \).

# 3.2.3 Exogenous information

The exogenous information is the random demand \( W^{n+1} \) for the resource (product, time or money) that we are trying to meet with our supply of product \( x^n \). We may assume that we observe \( W^{n+1} \) directly, or we may just observe whether \( x^n \le W^{n+1} \), or \( x^n > W^{n+1} \).