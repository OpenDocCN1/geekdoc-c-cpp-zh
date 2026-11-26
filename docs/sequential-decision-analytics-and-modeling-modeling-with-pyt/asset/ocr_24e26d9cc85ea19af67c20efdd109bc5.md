future demands, while the other just uses an order-up-to policy. While a forecast certainly seems relevant, if we are using an order-up-to policy, we are not using the forecast, and as a result it would not be in the state variable.

It helps to do a tour through our applications up to now and review the state variables for each one. For each application, we are going to summarize the state variable, which we might write as \(S_t\) or \(S^n\) depending on the setting, and we are going to classify the elements as physical state variables \(R_t\), informational variables \(I_t\), and belief state variables \(B_t\).

Chapter 1 - This chapter introduced two inventory problems were also designed to bring out different flavors of state variables. The simple inventory problem in Section 1.3.1 was characterized by a state variable \(S_t\) that consists of just the inventory \(R_t^{inv}\) at time \(t\). This problem is one of the most widely used applications for illustrating dynamic programming.

The more complex inventory problem in Section 1.3.2 required a state variable

\(S_t = (R_t^{inv}, c_t, \underbrace{f_{t,t+1}^D, \sigma_t^D, \sigma_t^f}_{B_t}).\)

This state variable illustrates all three classes of information in state variables: the physical state variables \(R_t = R_t^{inv}\), other information \(I_t = c_t\), and belief state variables \(B_t = (f_{t,t+1}^D, \sigma_t^D, \sigma_t^f)\) where \((f_{t,t+1}^D, \sigma_t^D, \sigma_t^f)\) captures the forecasted mean and standard deviation of the error of the future demand \(\hat{D}_{t+1}\), and the standard deviation in the change of forecasts from time \(t\) to \(t+1\) (we assume that the change in forecasts have mean zero).

Chapter 2 - This chapter introduced a simple asset selling problem with state variable

\(S_t = (R_t^{asset}, p_t).\)

where the physical state variable \(R_t\) captures whether we are still holding the asset or not (it could have also held how many shares