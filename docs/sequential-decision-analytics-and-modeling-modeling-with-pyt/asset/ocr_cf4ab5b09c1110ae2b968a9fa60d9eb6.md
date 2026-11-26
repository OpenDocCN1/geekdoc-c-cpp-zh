Discuss how you might approach this problem, given what we presented above.

+   3.11 — Repeat Exercise 3.10, but now assume that
+   
+   \( p^{n+1} = 0.5p^n + 0.5p^{n-1} + \varepsilon^{n+1} \).

+   3.12 — Repeat Exercise 3.10, but now the quantity \( x^n \) is chosen subject to the constraint \( 0 \le x \le R^n \) where
+   
+   \( R^{n+1} = \max\{0, R^n + x^n - W^{n+1}\} \),
+   
+   and where the price \( p = p^n \) is revealed before we make a decision. With this transition, our problem becomes a traditional inventory problem.

+   3.13 — A flexible spending account (FSA) is an accounting device that allows people to put away pre-tax money for the purpose of covering medical expenses. You have to allocate how much you want to have available in year \( t+1 \) at the end of year \( t \). The challenge is that if you put too much into the account, you lose whatever is left over.
+   
+   Let \( M_{t+1} \) be your medical expenses in year \( t+1 \), and let \( x_t \) be the amount you allocate at the end of year \( t \) to spend in year \( t+1 \). Let \( r \) be your marginal tax rate where \( 0 < r < 1 \). Your total expenditures in year \( t+1 \) is given by
+   
+   \( C(x_t, M_{t+1}) = x_t + \frac{1}{1-r} \max\{0, M_{t+1} - x_t\}. \quad (3.18) \)
+   
+   You would like to use a stochastic gradient algorithm of the form
+   
+   \( x_{t+1} = x_t + \alpha_t \bar{g}_{t+1}, \quad (3.19) \)
+   
+   where
+   
+   \( \bar{g}_{t+1} = (1-\eta)\bar{g}_t + \eta \frac{dC(x_t, M_{t+1})}{dx_t} \quad (3.20) \)
+   
+   and where \( 0 < \eta < 1 \) is a smoothing factor. For the stepsize, use
+   
+   \( \alpha_t = \frac{\theta^{step}}{\theta^{step} + K_t - 1}, \quad (3.21) \)