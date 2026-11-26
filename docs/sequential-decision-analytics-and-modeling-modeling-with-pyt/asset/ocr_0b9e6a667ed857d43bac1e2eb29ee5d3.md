the square of the delay. What is the state of the traveler who has followed path 1-2-6-9 up to now?

+   c) What is the state if the traveler who has followed path 1-2-6-9 and wants to minimize the second highest cost on any of the links along her path?

![](bbox=[0.25, 0.25, 0.75, 0.4])

Figure 7.2: A deterministic graph.

7.7 — Real story: a finance technology company ("fintech") has an algorithmic trading system for high-frequency trading. At time \( t \), when an asset is trading at price \( p_t \), they estimate whether the price is going up or down using a series of forecasts of how the price might change over a rolling horizon within the day. Here, time is measured in 15-minute increments. Let \( f_{t'} \) be the estimated price of the asset at time \( t' \) made given the information at time \( t \). Now create an estimated price using

```
\(\bar{f}_t(\theta) = \sum_{t'=t+1}^{t+H} \theta_{t'-t} f_{t'},\)
```

where \(\theta = (\theta_1, \theta_2, \dots, \theta_H)\) is the vector of weights for each 15-minute increment for six hours into the future (24 increments). Let \( x_t = 1 \) indicate a decision to sell at time \( t \), \( x_t = -1 \) is a decision to buy, and \( x_t = 0 \) is to hold, where the policy is

```
\(X^\pi(S_t|\theta) = \begin{cases} +1 & \text{if } \bar{f}_t(\theta) \ge p_t + 1.0, \\ 0 & \text{if } p_t - 1.0 < \bar{f}_t(\theta) < p_t + 1.0, \\ -1 & \text{if } \bar{f}_t(\theta) \le p_t - 1.0. \end{cases} \quad (7.34)\)
```

The challenge is to optimize the weight vector \(\theta\).