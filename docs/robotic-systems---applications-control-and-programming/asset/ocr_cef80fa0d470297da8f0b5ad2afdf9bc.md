The restoring torque arising in a hysteretic spring is subdivided into an elastic (irreversible) part related to each other by a weighting factor. When using the polynomials \(k_1, ... k_i\) for describing the characteristic stiffness curve the total restoring torque can be expressed as a superposition

```
\(\Gamma(\delta, \dot{x}) = \sum_i (\mu k_i \text{sgn}(\delta) |\delta|^i + (1-\mu) k_i \text{sgn}(x) |x|^i) .\) (16)
```

At this, the weighting coefficient \(0 < \mu < 1\) provides a relationship between the purely elastic (\(\mu = 1\)) and purely hysteretic, further also as plastic, (\(\mu = 0\) deflection. The dynamic state variable \(x\) which captures the elasto-plastic deflection, therefore responsible for arising hysteresis, is described by

```
\(\dot{x} = A \delta - \beta |\dot{x}| |x|^{n-1} x - \gamma \dot{x} |x|^n .\) (17)
```

The amplitude and shape of hysteresis are determined by the parameters \(A, \beta\), and \(\gamma\). The factor \(n \ge 1\) provides the smoothness of transition between an elastic and plastic response. For an interested reader a more extensive parameter analysis of Bouc-Wen-like differential

![](bbox=[0.255, 0.402, 0.745, 0.542])

Fig. 9. Hysteretic restoring torque for purely elastic (a), elasto-plastic (b), and plastic (c) torsional deflection

hysteresis models can be found by Ma et al. (2004). In Fig. 9, an example of the restoring torque on a closed load-release cycle is shown dependent on the factor \(\mu\). At this, the residual model parameters have been held by the same values. It is evident that no hysteresis losses occur for \(\mu=1\), and the case represented in Fig. 9 (a) provides a simple nonlinear characteristic stiffness curve with hardening properties. Though the larger plastic contribution to the overall restoring torque is the larger is the hysteresis area in Fig. 9 (b) and (c), and the larger is the corresponding structural damping acting in the joint transmission. With respect to the joint structure derived in Section 3.1 the overall transmitted joint torque is given by

```
\(T = \Gamma(\delta) + D \dot{\delta} .\) (18)
```

Note that the transmitted joint torque already includes the nominal gear ratio \(N\) captured by \(\delta\). When replacing the nonlinear function \(\Gamma(\cdot)\) by a linear spring described by \(K\delta\) a simple joint transmission model with linear stiffness and damping can be achieved again. However, when accounting for hysteresis motion losses the use of a hysteresis stiffness map becomes indispensable and has to be included in the overall joint dynamics.