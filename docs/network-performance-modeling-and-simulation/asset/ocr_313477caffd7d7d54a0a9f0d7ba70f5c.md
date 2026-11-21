are given respectively by:

```
E(\lambda) = M\lambda_q p \quad C_s(0) = M\lambda_q^2 p(1-p) \quad (5.12)
```

where M is fixed to a value that results in sufficient accuracy and \( p = \frac{\alpha}{\alpha+\beta} \). In fact, it is generally preferable to treat \(\lambda_q\) as an unknown parameter as well and introduce one more equation, namely \(\omega = \alpha + \beta\), where \(\omega\) is the rate of exponential decay of the model autocorrelation and it is matched to the decay rate of the measured autocorrelation. Note that p can be perceived as the probability that an ON/OFF source is in the ON. This observation can then be used to describe the resulting model as the superposition of M ON/OFF mini-sources where each mini-process generates arrivals with intensity \(\lambda_q\) when ON. Hence, the statistical multiplexer performance can be treated using the UAS approximation\(^{14}\), thus providing the survivor function for the multiplexer queue length distribution\(^{22}\).

The structure of the transition rates in the quantized MC, does not allow the direct transition from a state representing low arrival rate (i.e., low scene activity) to one with very high arrival rate (i.e., high scene activity). An improvement to this model is to consider an alternative, 2-dimensional, MC\(^{31}\) where transitions on one dimension follow “small steps” and transitions along the other dimension follow “large steps”. However, the same drawback as in the case of 1-dimensional MC remains is that, the fast exponentially decaying autocorrelation. Moreover, it must be noted that the state transitions of the continuous time MC are not driven by any particular events in the video source stream (such as frame epochs etc.) but are simply picked to be exponentially distributed to facilitate in the analytical derivation of the statistical multiplexer performance.

Another alternative of rate quantization and a different construction of an underlying Markov process, is the Discrete AR (DAR) model\(^{23}\). The model is able to capture a Negative Binomial (the discrete time equivalent of a Gamma) marginal distribution and also the lag-1 autocorrelation of the frame bit-rates. Thus, the probability of k cell arrivals within a frame period is given by:

```
f_k = \binom{k+r-1}{k} p^r (1-p)^k \quad (5.13)
```

where p and r can be directly derived by matching the mean and variance of the Negative