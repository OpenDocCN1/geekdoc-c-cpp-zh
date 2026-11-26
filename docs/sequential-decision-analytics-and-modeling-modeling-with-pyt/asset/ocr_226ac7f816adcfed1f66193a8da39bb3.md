we are trying to solve, from the *lookahead model* which we solve as a form of policy for solving the base model.

Recall that the canonical formulation of our base model is

```
\max_{\pi} \mathbb{E} \left\{ \sum_{t=0}^T C(S_t, X^\pi(S_t)) | S_0 \right\},
```

where \(S_{t+1} = S^M(S_t, X^\pi(S_t), W_{t+1})\), and where we have an exogenous information process \((S_0, W_1, W_2, \dots, W_T)\). Note that the variables \(W_t\) may depend on the state \(S_t\) and/or decision \(x_t\); if this is the case, then the variable \(W_{t+1}\) has to be generated on the fly after we know \(S_t\) and \(x_t\).

We are going to create a policy by formulating a deterministic lookahead model, where all the variables are labeled with tilde's, and indexed both by the time \(t\) at which we are making our decision, and time \(t'\) which is the time variable within the lookahead model. So we would define

+   - \(\tilde{x}_{tt'} = \text{the decision at time } t' \text{ in the lookahead model being generated at time } t,\)
+   - \(\tilde{c}_{tt'} = \text{the cost coefficient for } \tilde{x}_{tt'},\)
+   - \(\tilde{R}_{tt'} = \text{the energy in the battery at time } t' \text{ in the lookahead model generated at time } t.\)

Note that \(x_t = \tilde{x}_{tt}, c_t = \tilde{c}_{tt}\) and so on.

We create our deterministic lookahead policy \(X_t^{DLA}(S_t)\) as the following linear program:

```
\(X_t^{DLA}(S_t) = \arg \max_{x_t, (\tilde{x}_{tt'}, t'=t+1, \dots, t+H)} C(S_t, x_t) + \sum_{t'=t+1}^{t+H} C(\tilde{S}_{tt'}, \tilde{x}_{tt'}), \text{(9.12)}\)
```

where

```
\(C(S_t, x_t) = (x_t^{ud} + x_t^{ch} + \eta x_t^{rt}) P_t^{load} - (x_t^{dg} + x_t^{gr}) c_t^{grid}, \text{(9.13)}\)
```

```
\(C(\tilde{S}_{tt'}, \tilde{x}_{tt'}) = (\tilde{x}_{tt'}^{uf} + \tilde{x}_{tt'}^{ch} + \eta \tilde{x}_{tt'}^{rt}) P_{tt'}^{load} - (\tilde{x}_{tt'}^{dg} + \tilde{x}_{tt'}^{gr}) \tilde{c}_{tt'}^{grid}. \text{(9.14)}\)
```