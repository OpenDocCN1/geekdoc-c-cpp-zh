![](bbox=[0.265, 0.065, 0.835, 0.335])

**FIGURE 26.3** Graphical depiction of the fundamental difference between (a) one-step and (b) multistep methods for solving ODEs.

and the trapezoidal rule as a corrector [Eq. (25.16)]:

$$y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y_{i+1}^0)}{2}h$$ (26.11)

Thus, the predictor and the corrector have local truncation errors of \(O(h^2)\) and \(O(h^3)\), respectively. This suggests that the predictor is the weak link in the method because it has the greatest error. This weakness is significant because the efficiency of the iterative corrector step depends on the accuracy of the initial prediction. Consequently, one way to improve Heun's method is to develop a predictor that has a local error of \(O(h^3)\). This can be accomplished by using Euler's method and the slope at \(y_i\), and extra information from a previous point \(y_{i-1}\), as in

$$y_{i+1}^0 = y_{i-1} + f(x_i, y_i)2h$$ (26.12)

Notice that Eq. (26.12) attains \(O(h^2)\) at the expense of employing a larger step size, \(2h\). In addition, note that Eq. (26.12) is not self-starting because it involves a previous value of the dependent variable \(y_{i-1}\). Such a value would not be available in a typical initial-value problem. Because of this fact, Eqs. (26.11) and (26.12) are called the *non-starting Heun method*.

As depicted in Fig. 26.4, the derivative estimate in Eq. (26.12) is now located at the midpoint rather than at the beginning of the interval over which the prediction is made. As demonstrated subsequently, this centering improves the error of the predictor to \(O(h^3)\). However, before proceeding to a formal derivation of the non-starting Heun, we will summarize the method and express it using a slightly modified nomenclature:

Predictor: \(y_{i+1}^0 = y_i^m + f(x_i, y_i^m) 2h\) (26.13)

Corrector: \(y_{i+1}^j = y_i^m + \frac{f(x_i, y_i^m) + f(x_{i+h}, y_{i+1}^{j-1})}{2} h\) (26.14)

(for \(j = 1, 2, ..., m\))