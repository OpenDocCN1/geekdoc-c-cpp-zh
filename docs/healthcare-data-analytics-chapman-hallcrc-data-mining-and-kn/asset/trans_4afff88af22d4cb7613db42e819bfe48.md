

![](img/50a51346ec471db6f667fc996890a01c_165_0.png)

![](img/50a51346ec471db6f667fc996890a01c_165_1.png)

![](img/50a51346ec471db6f667fc996890a01c_165_2.png)

图 5.6：(a) 受 60-Hz 电源线噪声损坏的 ECG 信号，(b) 通过从使用 EMD 分离的信号中移除 IMF1 来重建处理后的信号，以及 (c) 噪声 ECG 信号的 EMD 分解。

During measurement, the electrode contact either can be permanent or can be intermittent, resulting in switching-like behavior. This switching action to the measurement system input causes large artifacts because the ECG signal is capacitively coupled to the system. Electrode contact noise manifests as a randomly occurring rapid baseline transition or step, which decays exponentially to the baseline value and has 60-Hz power line interference. The amplitude of the ECG signal during such a source of noise could be as large as the saturation level of the recorder. Most of the devices raise an alarm or indicate the condition of saturation so that an operator could intervene and ensure that such a source of noise is mitigated.

Unlike the electrode contact noise that shows a steep response, the motion artifact noise though transient in nature does not show a step-like behavior. Motion artifacts are baseline transitory behavior caused by changes in electrode–skin impedance with electrode motion. There can be several reasons for electrode motion apart from the one described in the previous paragraphs, such as ambulatory settings, vibrations, movement of the subject during the stress test or Holter recording. The baseline disturbance caused because of motion artifacts can be considered as a biphasic signal that resembles one cycle of a sine wave. The amplitudes of signals affected by motion artifacts can be as high as 500 percent of the peak-to-peak amplitude of the ECG signal, and could last as long as 100 to 500 ms [40].

![](img/50a51346ec471db6f667fc996890a01c_166_0.png)

FIGURE 5.7: (a) An illustration of an ECG signal corrupted with slow varying respiration movement. The saturation of the ECG signal shows poor or open electrode contact with the skin, and (b) an ECG signal corrupted with motion artifact.

## 5.3.2.1 The Least-Mean Squares (LMS) Algorithm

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

There exists another scenario in which the ECG signal is recorded at several leads. One of the electrodes is considered as a reference electrode and also noise free. Thus, x1 + n1 is the primary input signal and x2 is the signal from the reference electrode, as shown in Figure 5.8(b). The objective now is to extract x1 from these two signals. This is accomplished by minimizing the MSE between the primary input signal and the reference signal. Using the formulations mentioned in Equation 5.17, we can show that

![](img/50a51346ec471db6f667fc996890a01c_167_0.png)

FIGURE 5.8: Basic adaptive filter structures. In (a), the reference input is noise n2, which is correlated with noise n1, the desired signal appears at Er, in (b), the reference input is signal x2 correlated with signal x1. In this case, the desired signal appears at xf.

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

![](img/50a51346ec471db6f667fc996890a01c_168_0.png)

FIGURE 5.9: (a) Original ECG signal with baseline wander (b) filtered ECG signal using adaptive filter.

shown in Figure 5.8(b) is applied in which the reference input signal is derived from other lead so that the noise in the original signal can be minimized.

## 5.3.2.2 The Adaptive Recurrent Filter (ARF)

The other variants of adaptive filtering employed for ECG signal processing is the ARF technique [117], in which the objective is to adapt the filter coefficients or weights so that the impulse response of the desired signal is obtained. The ARF structure is shown in Figure 5.10. From the ECG signal, select the P-QRS-T signal that spans k = 0 ··· (J − 1) samples. The transversal filter will require J coefficients. Thus, the ARF is implemented by first identifying a reference impulse train that is coincident with the QRS complexes. The reference impulse is implemented in such a way that the filter coefficients span the entire QRS-T complexes. The practical implementation for the QRS detection can be done through hardware or in software. The detection of the QRS complex will be discussed in the next section. The impulse is placed at the very beginning of the QRS complex. Thus, the reference signal is an impulse coincident in time with the first samples of the signal complex. Each recurrence of the ECG signal i = 1, 2, ··· results in a new reference impulse and the new update for the filter coefficients. The desired impulse response is obtained by minimizing the MSE between the noise-inflicted ECG signal and the reference inputs. For the ARF, the reference input vector is, Xk = [0, 0, 1, ··· 0]T . Therefore, at each time step only one weight is adapted, and can be written as, wk+1(i) = wk + 2µek. All the filter weights are adapted once at each recurring cycle of P-QRS-T complex i.

## 5.3.3 QRS Detection Algorithm

The QRS complex is the most prominent part in the ECG because of its high amplitude compared to the P and T waves. The QRS complex represents the depolarization of the ventricles of the heart and its presence or detection is most important for the calculation of heart rate. The design of QRS detector is critical because poor detection or no detection at all may severely limit the performance of the system as the error can propagate to the subsequent processing steps. One of the challenges while designing the QRS detector is its ability to not only detect a large number of different QRS morphologies, which are clinically relevant, but also to follow the sudden or gradual changes of the prevailing QRS morphology. The other difficulties associated with QRS detection is sometimes negative QRS polarities (because of extrasystoles, especially the ventricular extrasystole leading to a sudden polarity change), low SNR, nonstationarity, low QRS amplitudes,

