
![](img/4c0f1bad8f5d44e1057ed6e494f9120f_136_0.png)

Figure 6.1: Illustration of simulating a direct lookahead policy, using a deterministic model of the future.

most widely used methods for making decisions in sequential decision problems under uncertainty.

In Figure 6.1 we illustrate a rolling lookahead process. At times t, t + 1, t + 2, ... we create and solve a lookahead model using estimates of costs as we know them. We then solve our shortest path problem, which is represented in the directions \(\tilde{x}_{tt'}(j)\) for all nodes j, but then we only implement the decision \(\tilde{x}_{tt}(i)\) for the node i where we are located at time t.

When we hold a dynamically changing variable constant in a lookahead model, we refer to this variable as a latent variable in the lookahead model. This is one of a number of different types of approximations that can be made in a lookahead model. The most obvious approximation we are making is that we use a deterministic future which means that the estimates of link costs are being held constant within the lookahead model, even while they are changing in the base model.

The lookahead model, then, is its own model with its own characteristics, which is the reason why we use variables with tilde's - this is how we make the distinction between our base model, which uses variables such as \(S_t\) and \(x_t\), and the lookahead model, where we use variables such as \(\tilde{S}_{tt'}\) and \(\tilde{x}_{tt'}\).

Next, we are going to propose a minor tweak to make this approach work better under uncertainty.

### 6.4.2 A parameterized deterministic lookahead policy

A simple strategy for handling uncertainty in our dynamic path problem would be to replace our point estimate \(\bar{c}_{tk\ell} = \bar{c}_{tk\ell}\) for the cost of traversing link \((k, \ell)\) at time \(t\) with, say, the \(\theta\)-percentile of the costs, suggesting that we write the costs as \(\tilde{c}_{tk\ell}(\theta) = \tilde{c}_{ti\ell}(\theta)\). This logic could, for example, avoid a path through an area that sometimes becomes very congested, where the cost *might* be quite high.

This policy still produces a deterministic shortest path problem which is as easy to solve as when we used the point estimates \(\bar{c}_{tk}\). We simply modify Equations (6.5) - (6.6) above by using the \(\theta\)-percentile link costs. We then designate the value functions \(\tilde{V}_{tt'}(i|\theta)\) to indicate the dependence on the parameter \(\theta\), which is computed using

```
\(\tilde{V}_{tt'}(i|\theta) = \min_{j \in \mathcal{N}_i^+} (\tilde{c}_{tt',ij}(\theta) + \tilde{V}_{t',t'+1}(j|\theta)). \quad (6.7)\)
```

Our lookahead policy is then given by

```
\(\tilde{X}_{tt'}^\pi(\tilde{S}_{tt'} = i|\theta) = \arg\min_{j \in \mathcal{N}_i^+} (\tilde{c}_{tt',ij}(\theta) + \tilde{V}_{tt'}(\tilde{S}_{t,t'+1} = j)). \quad (6.8)\)
```

We then write our parameterized policy for the base model (which gives the decisions that are actually implemented) using

```
\(X_t^\pi(S_t = i|\theta) = \tilde{X}_{tt}(S_t = i|\theta).\)
```

This is equivalent to our original deterministic lookahead model, with one major exception: we need to tune \(\theta\) by optimizing

```
\(\min_\theta \mathbb{E} \left\{ \sum_{t=0}^T C(S_t, X^\pi(S_t|\theta)) \big| S_0 \right\}. \quad (6.9)\)
```

where \(S_{t+1} = S^M(S_t, X^\pi(S_t|\theta), W_{t+1})\) (see Equations (6.2)-(6.3)) using some method for generating random realizations of \(W_1, \dots, W_T\).

The optimization problem in (6.9) is itself a challenging problem, but it is helped because \(\theta\) is a scalar between 0 and 1. Practical algorithms for optimizing the objective function in (6.9) typically involve running simulations to get noisy observations of the function.

An obvious question is whether the use of a percentile different than \(\theta = 0.5\) would improve the results. Our experience is that this is true when there is a penalty for late arrivals (for example, we want to arrive for an appointment at 9am).

## 6.5 What did we learn?

- We showed how to model a dynamic network problem, where the estimates of costs evolve over time. This time, the state of the system is the location of the traveler along with the estimates of costs on every link in the network.
- We introduced the idea of an approximate lookahead model, in this case a deterministic lookahead, which can be solved as a shortest path problem. Although this is an optimal solution, solving an approximate lookahead model, even optimally, is not an optimal policy.
- We describe latent variables, which are dynamic variables (the costs on the links) that are held constant in the lookahead model (which is why they are no longer in the state variable).
- We show how we can modify our deterministic lookahead into a parameterized deterministic lookahead. Instead of using the expected cost on each link, we might use the \(\theta\)-percentile so that we consider how bad a link might be. The parameter \(\theta\) has to be tuned, making this a hybrid of a deterministic lookahead approximation (a DLA policy) that is parameterized, which makes it a form of CFA policy, giving us a hybrid DLA/CFA policy.

## 6.6 Exercises

### Review questions

- 6.1 — Why couldn't we use the approximate dynamic programming methods of Chapter 5 to solve our dynamic problem?
- 6.2 — How are we modeling the exogenous process \( W_t \), in the lookahead model?
- 6.3 — Describe in words what we mean by a lookahead policy.

### Problem solving questions

- 6.4 — We solve a deterministic lookahead model as our policy. This solves the deterministic problem optimally. Why isn't this an optimal policy?
- 6.5 — We solve our deterministic lookahead model (possibly with modified costs \( \tilde{c}_{ij}(\theta) \)) as a deterministic dynamic program using Bellman's equation. Why wouldn't we then say that we are solving our base model using dynamic programming?
- 6.6 — Imagine that we want to leave as late as possible from the origin node, but there is a high penalty for arriving late at the destination. If we optimize over the \( \theta \)-percentile of the costs \( \tilde{c}_{ij}(\theta) \), how might this logic help us avoid late arrivals?
- 6.7 — Given the insights from Exercise 6.6, how do you think using the \( \theta \)-percentile costs would help for a problem where we are simply trying to minimize total travel time without regard to the possibility of arriving late?
- 6.8 — Provide the full model (state variables, decision variables, ...) for the setting where costs \( \tilde{c}_{ij} \) on links out of node \( i \) are revealed when the traveler arrives at node \( i \) and before she makes a decision which link to traverse. Remember that you are minimizing cumulative costs over the path. You do not have to design a policy; follow our standard practice of introducing a policy \( X^\pi(S_t) \) without specifying the policy.
- 6.9 — Imagine that we want to solve our shortest path problem where we want to depart as late as possible from the origin, but we need to arrive to the destination by 9am. We assess a penalty \( \eta \) for each minute we arrive after 9am. Describe a base model and parameterized lookahead policy for solving this problem. What is the state variable for the base model? What is the state variable for the lookahead model?

### Programming questions

These exercises use the Python module StochasticShortestPath_Dynamic. 1

- 6.10 — We are going to use a deterministic lookahead model as was done in the notes, but instead of using the expected cost on each link, we are going to use a percentile that we designate by \(\theta^{cost}\). For example, if \(\theta^{cost} = 0.8\), then we would use the 80th percentile of the cost (think of this as using an estimate of how large the cost it might be). Let \(\bar{c}_{tij}(\theta^{cost})\) be the \(\theta^{cost}\)-percentile cost of link \((i, j)\) given what we know at time \(t\).
  - a) Write out the lookahead model, which would be a deterministic shortest path using costs \(\bar{c}_{tij}(\theta^{cost})\) (as is done in the last model). Use this model to formally define a lookahead policy \(X^{DLA}(S_{ij}|\theta^{cost})\).
  - b) What is the state variable for the dynamic problem? Remember that the state variable includes all dynamically varying information used to make a decision (which includes computing costs and constraints), as well as computing the transition from \(t\) to \(t+1\).
  - c) Write out the objective function used to evaluate our lookahead policy.
  - d) We now have a policy \(X^{DLA}(S_{ij}|\theta^{cost})\) parameterized by \(\theta^{cost}\). Using the python module StochasticShortestPath_Dynamic, simulate the policy for \(\theta^{cost} = (0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0)\). Simulate each version of the policy 100 times and take an average of the total actual cost (not the \(\theta^{cost}\)-percentile). Also consider the risk of being “late”, i.e., the total actual cost being greater than a given threshold. Plot the results and compare them.
