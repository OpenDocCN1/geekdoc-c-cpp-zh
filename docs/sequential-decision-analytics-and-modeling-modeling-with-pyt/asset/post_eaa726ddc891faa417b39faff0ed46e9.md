
b) Next convert your uniformly distributed random variables \( U_t \) into normally distributed random variables with mean 0 and variance 1 using \( Z_t = \Phi^{-1}(U_t) \) where \( \Phi(z) \) is the cumulative distribution of the standard normal distribution, and \( \Phi^{-1}(U_t) \) is the inverse of this distribution. This is captured by the norm.s.inv(p) function in Excel, which returns the Z value corresponding to a probability \( p \) (which is given by the variable \( U_t \)).

c) We now have to refit \( \beta \) in the mean reversion equation 8.111. This time, instead of using the price \( p_t \), we use the normalized quantity \( Z_t \); otherwise everything is the same (so you can just follow the process when you fit \( \beta \) for the raw prices).

d) Now use your model from (c) (with the new value for \( \beta \)) to create a sample path of \( Z_t \) values. Then, use \( U_t = norm.s.dist(Z_t, 1) \) to get the probability that \( Z_t \le z \) (which is uniformly distributed between 0 and 1). Finally, map the \( U_t \) value back to a price using the cumulative distribution you found in Exercise 8.11. Plot one sample path (this is not too hard if you are proficient in Excel - otherwise the painful part is this last step).

e) Compare the behavior of the resulting sample path to the historical distribution. Note that the distribution of prices should be perfect, but the series of prices may still not look like a good fit. What mistakes might we still be making?

## Energy Storage II

### 9.1 Narrative

We are now going to solve a somewhat more complex energy storage problem depicted in Figure 9.1. In contrast with our previous storage system that just bought and sold energy from the grid, we now face the problem of meeting a time-dependent load for a building using energy from a wind farm and the grid, with a single energy storage device to help smooth the different processes.

This problem is also going to exhibit another distinctive property, which is that all the exogenous processes (wind, prices, loads and temperature) are going to come from a dynamic process that varies with different types of predictability:

- Loads - The load (which is the demand for energy) follows a fairly predictable pattern that depends on time of day (a building needs to be at a particular temperature by 8am when people start showing up) as well as temperature.

- Temperature - The temperature is a reasonably predictable process that depends on time of day and season, but also reflects local weather conditions that can be forecasted with some accuracy.

- Wind - There are vendors who perform forecasting services for wind, although the forecasts are not very accurate and evolve fairly quickly even over the course of the day (see Figure 9.2).

- Prices - Prices are correlated with temperature which can be forecasted, but they require their own forecast model.

![](img/4c0f1bad8f5d44e1057ed6e494f9120f_206_0.png)

Figure 9.1: Energy system to serve a load (building) from a wind farm (with variable wind speeds) the grid (with variable prices), and a battery storage device.

![](img/4c0f1bad8f5d44e1057ed6e494f9120f_206_1.png)

Figure 9.2: Evolution of forecasts of wind power over the course of a 24-hour period, updated each hour. The black line is the actual.

Each of these processes can be forecasted with varying degrees of accuracy. Forecasting wind power is the least accurate, and while wind can be stronger at night, highs and lows can occur at any time of the day or night. Loads are highly correlated with hour of day, largely because of human activity but also because of temperature. Note that hot afternoons can create peaks in the middle of a summer day from air conditioning, while it can actually reduce the heating load (which may be served by electrical heating) during the winter. Temperature also has a strong hour-of-day component due to the rising and setting of the sun, but there can be variations as weather fronts move through.

Our problem involves deciding how much to buy from the grid (or sell back to the grid) and how much to store at each point in time (these decisions might be made in 5-minute increments for some grid operators). We need to meet the demand for energy, but otherwise we would like to maximize the revenue we make from selling energy minus the cost of buying the energy from the grid or wind farm.

### 9.2 Basic model

#### 9.2.1 State variables

We start by modeling the snapshot of the system at time \( t \) which includes

- \( R_t = \) the amount of energy (in MWh) stored in the battery at time \( t \),
- \( L_t = \) the load (demand) for energy at time \( t \) (in MW),
- \( \tau_t = \) the temperature at time \( t \),
- \( w_t = \) the energy from wind at time \( t \) (in MW),
- \( p_t^{load} = \) the amount we are paid per MWh to satisfy the load to the building at time \( t \),
- \( c_t^{grid} = \) the cost of purchasing power from the grid (this is the price we are paid if we sell back to the grid).

Since the underlying problem is highly nonstationary, we are going to need to use forecasts, both to model the dynamics of the problem as well as to make decisions which need to anticipate what might happen in the future. We assume that we are given a rolling set of forecasts as illustrated for wind in Figure 9.2. We model the forecasts for load (L), temperature (T), wind (W), market prices (p), and grid prices (G) using:

\( f^{L}_{tt'} = \text{Forecast of the load } L_t \text{ (in MW) at time } t' > t \text{ given what we know at time } t. \)
\( f^{\tau}_{tt'} = \text{Forecast of the temperature } \tau_t \text{ at time } t' > t \text{ given what we know at time } t. \)
\( f^{w}_{tt'} = \text{Forecast of the wind power } w_t \text{ (in MW) at time } t' > t \text{ given what we know at time } t. \)
\( f^{p}_{tt'} = \text{Forecast of market prices } p_t^{load} \text{ (in $/MWh) at } t' > t \text{ given what we know at time } t. \)
\( f^{G}_{tt'} = \text{Forecast of grid prices } c_t^{grid} \text{ (in $/MWh) at } t' > t \text{ given what we know at time } t. \)

All forecasts are vectors over the horizon \( t, t+1, \dots, t+H \) where \( H \) is a specified horizon (e.g. 24 hours). We let \( f^X_t \) be the vector of forecasts for \( X \in \mathcal{X} = \{L, T, W, P, G\} \).

Our state variable is then

\( S_t = (R_t, (L_t, \tau_t, w_t, p_t^{load}, c_t^{grid}), (f^L_t, f^\tau_t, f^w_t, f^p_t, f^G_t)). \)

Here we have grouped the controllable resource \( R_t \) (our physical state variable), the snapshot of load, temperature, wind power and price (which we might group as information variables \( I_t \)), and then the forecasts (which represent a form of belief \( B_t \) about the future).

We quickly see that we have a relatively high-dimensional state variable. If we are planning in 5-minute increments, a rolling 24-hour forecast would have 288 elements. Our five forecasts alone would represent 1,440 elements (dimensions). This is hardly record-setting, but it hints at the challenge awaiting anyone who wants to estimate the value \( V_t(S_t) \) of being in state \( S_t \).

### 9.2 Basic model

The decision variables for our system are now

\( x^{wr}_t = \text{the amount of power moved from the wind farm to the battery at time } t, \)
\( x^{w\ell}_t = \text{the amount of power moved from the wind farm to the load (the building) at time } t, \)

\( x_t^{gr} = \text{the amount of power moved from the grid to the battery at time } t, \)
\( x_t^{rg} = \text{the amount of power moved from the battery to the grid at time } t, \)
\( x_t^{g\ell} = \text{the amount of power moved from the grid to the load at time } t, \)
\( x_t^{\ell g} = \text{the amount of power moved from the battery to the load at time } t, \)
\( x_t^{loss} = \text{uncovered load (known as "load shedding").} \)

These variables have to be determined subject to the constraints

```
$x_t^{wl} + x_t^{g\ell} + \eta x_t^{\ell g} + x_t^{loss} = L_t, \quad (9.1)$
$x_t^{gr} + x_t^{rg} \le R_t, \quad (9.2)$
$x_t^{wr} + x_t^{gr} \le \frac{1}{\eta}(R^{max} - R_t), \quad (9.3)$
$x_t^{wl} + x_t^{wr} \le w_t, \quad (9.4)$
$x_t^{wr} + x_t^{gr} \le u_t^{charge}, \quad (9.5)$
$x_t^{gr} + x_t^{rg} \le u_t^{discharge}, \quad (9.6)$
$x_t^{wr}, x_t^{wl}, x_t^{gr}, x_t^{rg}, x_t^{g\ell}, x_t^{\ell g} \ge 0. \quad (9.7)$
```

Equation (9.1) limits the power to serve the load (the building) to the amount of the load (we cannot overload the building). The variable $x^{loss}$ captures the amount by which we have not covered the load. The constraint captures conversion losses for energy taken from the battery (similar losses might apply to the energy from the wind farm, since this might be DC power that has to be converted to AC). Equation (9.2) says that we cannot move more power out of our battery storage than is in the battery. Equation (9.3) then limits how much we can move into the battery to the amount of available capacity, adjusted by the conversion losses. Equation (9.4) limits the amount from the wind farm to what the wind farm is generating at that point in time. Equations (9.5) - (9.6) limit the flows into and out of the battery to charge and discharge rates.

As always, we assume that decisions are made with a policy $X^\pi(S_t)$, to be determined below. For this problem, the policy has to return a five-dimensional vector.
