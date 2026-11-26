\(\hat{M}[X_d + K_v(\dot{X}_d - \dot{X}) + K_p(X_d - X)] + \hat{\xi} = \Xi, \quad (23)\)

where, \(\hat{M}\) and \(\hat{\xi}\) are the estimates of the system's model parameters, \(K_v\) is the derivative gain matrix and \(K_p\) is the proportional gain matrix. For HexaPOD \(K_v = diag(k_{v_1} k_{v_2} k_{v_3} k_{v_4} k_{v_5} k_{v_6})\) and \(K_p = diag(k_{p_1} k_{p_2} k_{p_3} k_{p_4} k_{p_5} k_{p_6})\). If the estimates of the model parameters are close approximation of the actual system parameter, from equations (22) and (23) it can be written,

\(\ddot{X} = \ddot{X}_d + K_v(\dot{X}_d - \dot{X}) + K_p(X_d - X) \quad (24)\)

Now, denoting the position, velocity, and acceleration errors as \(\varepsilon = X_d - X\), \(\dot{\varepsilon} = \dot{X}_d - \dot{X}\), \(\ddot{\varepsilon} = \ddot{X}_d - \ddot{X}\), we can rewrite equation (24) as

\(\ddot{\varepsilon} + K_v\dot{\varepsilon} + K_p\varepsilon = 0 \quad (25)\)

Equation (25) guarantees asymptotic reduction of the tumor tracking errors or at least keeps error in the acceptable margins. However, to reduce any steady-state errors, an integral control part was also incorporated into equation (26). Thus the final control equation becomes,

\(\ddot{\varepsilon} + K_v\dot{\varepsilon} + K_p\varepsilon + K_i \int_0^t \varepsilon dt = 0, \quad (26)\)

where, \(K_i\) is the integral gain. Thus, equation (26) ensures asymptotic decay of the transient errors as well as reduction of steady-state errors.

# 3.2.2 Prediction module

Prediction module PM is developed to predict tumor motion and to compensate errors due to delay in the system response. Prediction module algorithm uses \(X_{est}\) to calculate predicted value \(X_d\). The system output \(X_{exp}\) is used for accuracy checking and fine tuning purposes.

Normalized Least Mean Square (nLMS) algorithm is adapted for the dynamic system to predict the position in three dimensions. System delay \(t_d\) is a parameter in the developed algorithm.

The nLMS algorithm belongs to the family of Least Mean Square LMS algorithms. The LMS algorithm is an adaptive algorithm presented by Widrow and Hoff as in (Widrow & Walach, 1994) and (Chen, 1993). The LMS algorithm uses iterative procedures to make successive corrections to the weight vector towards the negative direction of the gradient vector. As a result minimal mean square vector will be minimized. The LMS algorithm can be summarized as follows:

Input vector is \(X(n) = [x(n), x(n-1), ..., x(n-t+1)]^T\), where \(n\) is the current algorithm iteration and \(t\) is the tap number. Desired vector is \(D(n) = [d(n), d(n-1), ..., d(n-t+1)]^T\). Consequently, predicted vector is \(Y(n) = [y(n), y(n-1), ..., y(n-t+1)]^T\). Error vector is \(E(n) = [e(n), e(n-1), ..., e(n-t+1)]^T\). Filter vector \(Y(n)\) is used to calculate predicted value \(y(n)\). It is of the form \(W(n) = [w(n), w(n-1), ..., w(n-t+1)]^T\). Predicted value is