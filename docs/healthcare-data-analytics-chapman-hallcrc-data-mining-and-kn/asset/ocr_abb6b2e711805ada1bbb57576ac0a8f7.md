![](bbox=[0.19, 0.06, 0.81, 0.24])

FIGURE 5.7: (a) An illustration of an ECG signal corrupted with slow varying respiration movement. The saturation of the ECG signal shows poor or open electrode contact with the skin, and (b) an ECG signal corrupted with motion artifact.

reasons for electrode motion apart from the one described in the previous paragraphs, such as ambulatory settings, vibrations, movement of the subject during the stress test or Holter recording. The baseline disturbance caused because of motion artifacts can be considered as a biphasic signal that resembles one cycle of a sine wave. The amplitudes of signals affected by motion artifacts can be as high as 500 percent of the peak-to-peak amplitude of the ECG signal, and could last as long as 100 to 500 ms [40].

# 5.3.2.1 The Least-Mean Squares (LMS) Algorithm

Adaptive filtering technique has been shown in the previous sections to be useful for removing the power line interference. One of the variants in the above-described method is the use of a reference signal representing power line interference tapped from some part of the body (not the region where ECG is recorded) and using the same to cancel the power line interference from the ECG signal. In case of motion artifact or to minimize the effect of electrode motion, the basic adaptive framework shown in Figure 5.8 can be employed.

In this framework, there are two ways by which the noise could be minimized. Figure 5.8(a) shows a filter implementation in which the main signal is the noise corrupted ECG signal (x1 + n1), where n1 is the additive noise, and n2 is the reference signal, which in this particular case is a noise generated from some source. The requirement is that the noise n2 is correlated in some way to noise n1. In Figure 5.8(a), the desired signal x1 is obtained by minimizing the objective function using the following formulation:

```
ε_r^2 = (x1 + n1)^2 - 2y(x1 + n1) + y^2 = (n1 - y)^2 + x1^2 + 2x1n1 - 2yn1   (5.16)
```

where, ε_r is the error signal. Since the signal and noise are assumed to be uncorrelated, the mean-squared error ε_r^2 in Equation 5.16 simplifies to

```
E[ε_r^2] = E(n1 - y)^2 + E[x1^2]   (5.17)
```

Minimizing the mean squared error (MSE) in Equation 5.17 results in a filter error output ε_r that is the best least-squares estimate of the signal x1. In this formulation, the adaptive filter is able to extract the signal from noise by iteratively minimizing the mean squared error between the input signal (x1 + n1) and the reference noisy signal n2.

There exists another scenario in which the ECG signal is recorded at several leads. One of the electrodes is considered as a reference electrode and also noise free. Thus, x1 + n1 is the primary