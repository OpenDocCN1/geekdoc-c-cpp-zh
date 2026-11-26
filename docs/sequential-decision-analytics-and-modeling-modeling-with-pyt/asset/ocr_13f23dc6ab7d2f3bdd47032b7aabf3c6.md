# Problem solving questions

14.7 — In Section 14.4, we wrote the full direct lookahead policy as

```
\(X^*(S_t) = \arg \max_{x_t \in \mathcal{X}} \left( C(S_t, x_t) + \mathbb{E}_{W_{t+1}} \left\{ \max_{\pi} \mathbb{E}_{W_{t+2}, \dots, W_T} \left\{ \sum_{t'=t+1}^T C(S_{t'}, X_\pi^\mu(S_{t'})) | S_{t+1} \right\} \middle| S_t, x_t \right\} \right).\)

(14.15)
```

If we could actually compute this, we would have an optimal policy. We are going to explore this policy, and then apply it to our clinical trial problem.

+   a) Assume that each random variable \(W_{t+1}, \dots, W_T\) can only take outcomes 0 or 1. Next assume that the decision \(x_t, \dots, x_T\) can also take on just the values 0 or 1. The policy in Equation (14.15) can be illustrated as a decision tree. Draw the tree for the horizon \(t, t+1, t+2\).

+   b) What is the structure of the policy \(X_\pi^\mu(S_{t'})\) represented by the decision tree in part (a)? Said differently, what type of policy is \(X_\pi^\mu(S_{t'})\) when given by a decision tree?

14.8 — Since we generally cannot compute Equation (14.15), we have to replace the full lookahead model with an approximate lookahead model that we write as

```
\(X^{DLA}(S_t) = \arg \min_{x_t \in \mathcal{X}} \left( C(S_t, x_t) + \tilde{E}_{\tilde{W}_{t, t+1}} \left\{ \min_{\pi} \mathbb{E}_{\tilde{W}_{t, t+2}, \dots, \tilde{W}_{t, T}} \left\{ \sum_{t'=t+1}^T C(\tilde{S}_{t'}, \tilde{X}_t^\pi(\tilde{S}_{t'})) | \tilde{S}_{t, t+1} \right\} \middle| S_t, x_t \right\} \right).\)

(14.16)
```

where the dynamics of our approximate lookahead model are governed by

```
\(\tilde{S}_{t, t'+1} = S^M(\tilde{S}_{t, t'}, X_\pi^\pi(\tilde{S}_{t, t'}), \tilde{W}_{t, t'+1}).\)

(14.17)
```