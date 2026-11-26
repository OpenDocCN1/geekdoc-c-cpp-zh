(L), temperature (T), wind (W), market prices (p), and grid prices (G) using:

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

# 9.2.2 Decision variables

The decision variables for our system are now

\( x^{wr}_t = \text{the amount of power moved from the wind farm to the battery at time } t, \)
\( x^{w\ell}_t = \text{the amount of power moved from the wind farm to the load (the building) at time } t, \)