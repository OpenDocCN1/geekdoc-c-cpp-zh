resource \( R_{ta}^{n+} \) instead of \( R_{ta}^b \). We can then find the marginal values \( \hat{v}_{ta}^n \) using

\(\hat{v}_{ta}^n = \tilde{V}_{ta}^+(S_t) - \tilde{V}_t(S_t).\)

Note that we have to calculate \( \tilde{V}_{ta}^+(S_t) \) for each \( a \) (while with dual variables, we get the entire set of marginal values all at once).

We then use \( \hat{v}_{ta}^n \) to update the previous post-decision value function approximation \( \bar{v}_{t-1,a}^{x,n} \) which is done with

\(\bar{v}_{t-1,a}^{x,n}(R_{t-1,a}^{x,n,a}) = (1-\alpha)\bar{v}_{t-1,a}^{x,n-1}(R_{t-1,a}^{x,n}) + \alpha \hat{v}_{ta}^n.\)

We can show that the slopes \( \bar{v}_{t,a}^{x,n}(R_{t,a}^{x,n}) \) decrease as \( R_{t,a}^{x,n} \) increases, so it helps when we maintain this. We can do this with methods such as the CAVE or Leveling algorithms (see Powell, 2022, Section 18.3.).

Assuming we can estimate this function, the optimization problem that we have to solve (Equation (13.8)) is the fairly modest linear program shown in Figure 13.2. As with Figure 13.1, we have to consider both the assignment of different types of blood to different types of demand, and the decision to hold blood.

![](bbox=[0.15, 0.55, 0.85, 0.85])

Figure 13.2: Network model for time \( t \) with separable, piecewise linear value function approximations.