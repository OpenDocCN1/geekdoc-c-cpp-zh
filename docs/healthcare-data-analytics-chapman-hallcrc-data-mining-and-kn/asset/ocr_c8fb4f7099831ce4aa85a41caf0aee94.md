![](bbox=[0.172, 0.082, 0.826, 0.228])

FIGURE 5.8: Basic adaptive filter structures. In (a), the reference input is noise n2, which is correlated with noise n1, the desired signal appears at Er, in (b), the reference input is signal x2 correlated with signal x1. In this case, the desired signal appears at xf.

input signal and x2 is the signal from the reference electrode, as shown in Figure 5.8(b). The objective now is to extract x1 from these two signals. This is accomplished by minimizing the MSE between the primary input signal and the reference signal. Using the formulations mentioned in Equation 5.17, we can show that

```
E[e_r^2] = E(x_1 - y)^2 + E[n_1^2] (5.18)
```

The next step involves estimating the filter coefficients so that the signal of interest could be extracted from the noise. For this different cost functions as a function of filter coefficients are possible. Let us consider a case shown in Figure 5.8(a) and obtain the filter coefficients using one of the MSE criterions. The following cost function can be written:

```
J = E{e_r^2[t]} = (x_1[t] + n[t] - y[t])^2 -> min (5.19)
```

Considering a filter with order N, this results in a quadratic cost function that has a global minimum. There are several methods to solve the minimization problem and due to the simplicity of implementation, the least-mean squares (LMS) algorithm will be explained here. The LMS algorithm [125] is an iterative algorithm, which minimizes the MSE between the primary and the reference signals, and results in filter coefficients or weights. The LMS algorithm can be written as:

```
W_{k+1} = W_k + 2\mu e_k X_k (5.20)
```

where, W_k = [w_{1k} w_{2k} ... w_{Nk}]^T is a set of filter weights and X_k = [x_{1k} x_{2k} ... x_{Nk}]^T is the input vector at time k of the reference signal sample. The parameter e_k is the difference between the input ECG and the filtered output y_k. Recall that the reference samples in this particular formulation is the noise signal. The parameter \mu is empirically selected to produce a convergence at a desired rate. The larger its value, the faster is the convergence.

The time constant for the convergence is 1/(4\mu\alpha), where \alpha is the largest eigenvalue of the auto-correlation matrix of the reference signal [117]. The LMS algorithm does not converge to the exact solution but to a sufficiently good approximation. Therefore, the selection of \alpha becomes critical as a very large amplitude results in instability. The bound on \alpha to ensure stability is 1/\alpha > \mu > 0. Figure 5.9(b) shows the application of the LMS algorithm for the denoising signal. The ECG signal is corrupted with respiration artifacts, which manifests as a slow-moving component in the measured signal. The parameter \mu = 1 is selected. The filter starts adapting to the original signal after a few initial oscillations as could be seen from the denoised signal in Figure 5.9(b). The formulation