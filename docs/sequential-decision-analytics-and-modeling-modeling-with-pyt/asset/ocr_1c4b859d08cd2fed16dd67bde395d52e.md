approximate lookahead model (this is where we ignore changes in $\bar{R}^n$). Let $\tilde{S}^{n,n+1}$ represent our state in the lookahead model given by

$\tilde{S}^{n,n+1}(\bar{K}^{n,n+1}) = (\bar{R}^n, \tilde{p}^{n,n+1}(\bar{K}^{n,n+1})).$

Remember since $\bar{K}^{n,n+1}$ is a random variable (we are still at time $n$), $\tilde{S}^{n,n+1}(\bar{K}^{n,n+1})$ is also a random variable, which is why we write its explicit dependence on the outcome $\bar{K}^{n,n+1}$.

The way to think about this lookahead model is as if you are playing a game (such as chess) where you think about a move (for us, that would be the bid $x^n$) and then, before you make the move, think about what might happen in the future. In this problem, our future only has two outcomes (whether or not a customer clicks on the ad), which means two possible values of $\tilde{S}^{n,n+1}$, which produce two sets of updated probabilities $\tilde{p}^{n,n+1}(\bar{K}^{n,n+1})$.

Finally, this means that there will be two values of the optimal myopic bid (using our pure exploitation policy) $X^{expl}(\tilde{S}^{n,n+1})$. The expected contribution we would make in the future is then given by $\bar{C}(\tilde{S}^{n,n+1}, \tilde{x}^{n,n+1})$ where $\tilde{x}^{n,n+1}$ (this is the decision we are thinking of making in the future) is given by

$\tilde{x}^{n,n+1} = X^{expl}(\tilde{S}^{n,n+1}).$

This means there are two possible optimal decisions, which means two different values of the expected contribution $\bar{C}(\tilde{S}^{n,n+1}, X^{expl}(\tilde{S}^{n,n+1}))$. For compactness, let's call these $\bar{C}^{n,n+1}(1)$ (if $\bar{K}^{n,n+1} = 1$) and $\bar{C}^{n,n+1}(0)$ (if $\bar{K}^{n,n+1} = 0$). Think of these as the expected contributions that *might* happen in the future given what we know now. Finally we can take the expectation over $\bar{K}^{n,n+1}$ to obtain the expected contribution of placing a bid $x^n = x$ right now, which we can compute using

$\bar{C}^n(x) = \sum_{k=1}^K (p^{click}(\theta = \theta_k, x)\bar{C}^{n,n+1}(1) + (1 - p^{click}(\theta = \theta_k, x))\bar{C}^{n,n+1}(0))p_k^n.$

Our policy, then, is to pick the bid $x$ that maximizes $\bar{C}^n(x)$. Assume that we discretize our bids into a set $\mathcal{X} = \{x_1, \dots, x_M\}$. Our value of information policy would be written as

$X^{Vol}(S^n) = \arg \max_{x \in \mathcal{X}} \bar{C}^n(x).$