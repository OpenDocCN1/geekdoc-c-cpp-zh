is set up to return a value in domestic currency, so the payoff must also be expressed in domestic currency:

\( X_1(T_1)[X_3(T_1) - \bar{K}]^+ = \left[ \frac{X_1(T_1)\bar{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{X_3(T_1; \overline{T}) \overline{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{B(T_1, \overline{T})}{D_{X_3}(T_1, \overline{T})} \right. \left. - \frac{X_1(T_1)\bar{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{B(T_1, \overline{T})}{\bar{B}(T_1, \overline{T})} \bar{K} \right]^+ = \frac{[Y_1(T_1)Y_2(T_1)Y_4(T_1) - Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)D_{X_3}(T_1, \overline{\mathbf{T}})\bar{K}]^+}{D_{X_3}(T_1, \overline{\mathbf{T}})} \) (8.84)

If \( T_1 = \overline{T} \), this simplifies to

\( X_1(T_1)[X_3(T_1) - \bar{K}]^+ = [Y_1(\overline{T})Y_3(\overline{T}) - Y_1(\overline{T})\bar{K}]^+ \)

For the call option on a domestic zero coupon bond, we have

\( [B(T_1, T_2) - K]^+ = [Y_6(T_1) - K]^+ \) (8.85)

and for the call option on a foreign zero coupon bond,

\( X_1(T_1)[\bar{B}(T_1, T_2) - K]^+ = [Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)Y_3(T_1) - Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)\bar{K}]^+ \) (8.86)

If \( T_1 = \overline{T} \), the latter simplifies to

\( X_1(T_1)[\bar{B}(T_1, T_2) - K]^+ = [Y_1(\overline{T})Y_7(\overline{T}) - Y_1(\overline{T})\bar{K}]^+ \)

For the quanto option, we have

\( X_0[X_3(T_1) - \bar{K}]^+ = \frac{X_0}{D_{X_3}(T_1, \overline{\mathbf{T}})}[Y_3(T_1)Y_5(T_1) - D_{X_3}(T_1, \overline{\mathbf{T}})\bar{K}]^+ \) (8.87)

If \( T_1 = \overline{T} \), this simplifies to

\( X_0[X_3(T_1) - \bar{K}]^+ = X_0[Y_3(\overline{T}) - \bar{K}]^+ \)

For the quanto caplet, consider the accrual period \( [T_1, T_1 + \delta] \). The foreign interest rate with simple compounding over this period is given by

\( \frac{1}{\delta} \left( \frac{1}{\bar{B}(T_1, T_1 + \delta)} - 1 \right) \)

The payoff at time \( T_1 + \delta \), converted to domestic currency at the fixed exchange rate \( X_0 \), is

\( X_0 \delta \left[ \frac{1}{\delta} \left( \frac{1}{\bar{B}(T_1, T_1 + \delta)} - 1 \right) - \bar{\kappa} \right]^+ \)