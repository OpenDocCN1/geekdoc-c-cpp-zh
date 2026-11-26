functions. Think of this as a dictionary of the information we will need.

We start with the initial state \( S_0 \) which consists of constant parameters, and initial values of quantities and parameters that change over time. These are:

+   - Price - We assume that we sell our sausage at a fixed price \( p \).
+   - Initial inventory - We start with an initial inventory \( R_0 \).
+   - Initial purchase cost - \( c_0 \).
+   - Initial forecast - We assume that our first forecast \( f_{0,1}^D \) is given, where \( f_{0,1}^D \) is the forecast known at time 0 for the demand at time 1.
+   - Initial estimate of the standard deviation of the demand - \( \sigma_0^D \).
+   - Initial estimate of the standard deviation of the forecast - \( \sigma_0^f \).

This means our initial state variable is

```
\( S_0 = (p, R_0, c_0, f_{0,1}^D, \sigma_0^D, \sigma_0^f) \).
```

We then have the information that evolves over time which makes up our dynamic state variable \( S_t \) :

+   - Current inventory \( R_t^{inv} \). The inventory for the beginning of time interval \( (t, t+1) \).
+   - Purchase cost \( c_t \) - This is the cost of sausage purchased at time \( t \) which is given to us at time \( t \).
+   - Demand forecast \( f_{t,t+1}^D \) - This is the forecast of \( \hat{D}_{t+1} \) given what we know at time \( t \).
+   - Current estimate of the standard deviation of the demand - \( \hat{\sigma}_t^D \).
+   - Current estimate of the standard deviation of the forecast - \( \sigma_t^f \).

Our dynamic state variable is then given by

```
\( S_t = (R_t^{inv}, c_t, f_{t,t+1}^D, \bar{\sigma}_t^D, \bar{\sigma}_t^f) \).
```