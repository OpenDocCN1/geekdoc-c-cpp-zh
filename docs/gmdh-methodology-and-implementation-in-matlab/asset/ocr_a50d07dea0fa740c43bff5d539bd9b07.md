sought after kth iteration in the form

$$c^{(k+1)} = c^{(k)} + \Delta c^{(k)}.$$ (3.11)

Let residual r(c) be smooth functions, and then it holds:

$$r^{(k+1)} = r^{(k)} + \frac{\partial r^{(k)}}{\partial c^{(k)}} \Delta c^{(k)} + \cdots.$$ (3.12)

After some manipulations, the equation for the solution increment takes the form

$$A^{(k)} \Delta c^{(k)} - J^{(k)T} r^{(k+1)} = -v^{(k)}.$$ (3.13)

The values of \(\lambda^{k+1}\) are varying in dependence on behavior of iteration process. For slow stable convergence of iterations, the new value \(\lambda^{(k+1)} = \lambda^{(k)}/v\) is set, which accelerates the process. Should a sign of divergence be observed, the value is changed into \(\lambda^{(k+1)} = \lambda^{(k)}v\). The usual value of v is between 2 and 10. Fletcher improved Marquardt strategy of \(\lambda\) adaptation significantly. More to it, he introduced new quotient R which expresses how forecasted sum of squares agrees with the real one in the current iteration step. If R falls between preset limits (\(R_{lo}, R_{hi}\)), parameters of iteration do not change, otherwise changes of \(\lambda\) and v follow. The value of \(\lambda\) is halved if R > \(R_{hi}\). Provided \(\lambda\) becomes lower than a critical value \(\lambda_c\), it is cleared which causes the next iteration proceeds like in the Newton method. If R < \(R_{lo}\), parameter v is set so that it holds \(2 \le v \le 10\), and if \(\lambda\)were zero, a modification of \(\lambda_c\) and \(\lambda\) follows. The complete reconstruction of the function named LMF solve appeared in the appendix.

The “LM training process” can be demonstrated in the pseudo-codes:

+   (1) Initialize the weights and parameters, use the outcome of the SVD method as an initial guess (w) and \(\mu\) (\(\mu = \|F\|\) is appropriate).
+   (2) Calculate the sum of the squared errors over all inputs F(w).
+   (3) Solve (2) to create the increase of weights \(\Delta w\).
+   (4) Recalculated the sum of squared errors F(w).

Replacing \(w + \Delta w\) as the trial w, and judge
IF trial F(w) < F(w) in step 2 THEN