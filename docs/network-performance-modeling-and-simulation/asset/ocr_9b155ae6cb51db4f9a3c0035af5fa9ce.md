that of high traffic variability (squared coefficient of variation (s.c.v.) larger than one), while another frequent definition is the ratio of the peak (or short-term) arrival rate over the mean arrival rate (where bursty are the sources with ratios significantly larger than one). It is worthwhile to note that the above definitions are insufficient in capturing particular autocorrelation structures present in the measured traffic. Thus, it is left up to the particular source model to introduce its own inherent autocorrelation which in many circumstances is accepted as a reasonable modeling compromise. The benefit of the compromise is that it opens the possibilities to use a number of available approximate analytical results especially with respect to voice traffic sources. However, such a compromise is hard to defend in the context of video and data traffic where recent studies1,2 have indicated the strong importance of correctly capturing autocorrelation.

An alternative way to describe the variability, i.e., burstiness, of the traffic is to introduce two functions. Namely, the Index of Dispersion for Intervals (IDI) and the Index of Dispersion for Counts (IDC)3. Their purpose is to provide information as to whether the variability of the observed traffic reaches a fixed value in the long run or not. The IDI and the IDC are functions of a lag and a time interval, respectively. In particular, if the observed process is at least weakly stationary, i.e., with time invariant first and second moments, and if the autocovariance depends only on the lag k, then the IDI for a sequence of interarrival times Xi with an s.c.v. of C_J^2, and whose autocorrelation at lag k is rho_k, is given by:

```
J_n = \frac{\text{var}(X_{t+1} + \cdots + X_{t+n})}{n E^2(X)} = C_J^2 \left[ 1 + 2 \sum_{k=1}^{n-1} \left( 1 - \frac{k}{n} \right) \rho_k \right] \tag{5.1}
```

while the IDC for a sequence of counts of arrivals ci, within an interval of length tau, with the assumption that the process is weakly stationary, and whose autocorrelation at lag k is xi_k, is given by:

```
I_\tau = \frac{\text{var}(\sum_{i=1}^n c_i)}{E(\sum_{i=1}^n c_i)} = \frac{\text{var}(c_\tau)}{E(c_\tau)} \left[ 1 + 2 \sum_{k=1}^{n-1} \left( 1 - \frac{k}{n} \right) \xi_k \right] \tag{5.2}
```

Note that although the left side equations for Jn and It hold in any case, the right side equations hold only under the assumption that the observed process is weakly stationary. Moreover, for a Poisson process, Jn = 1 regardless of n and It = 1 regardless of t.