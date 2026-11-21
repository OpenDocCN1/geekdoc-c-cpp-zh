which provides a system of time-dependent differential equations of the form:

```
\frac{d\mathbf{F}(x,t)}{dt} + \mathbf{D}\frac{d\mathbf{F}(x,t)}{dx} = \mathbf{M}\mathbf{F}(x,t) \quad (5.7)
```

where $\mathbf{F}(x,t)$ represents the joint distribution that the queue length is $x$ at time $t$. Notably, equation (5.5) is nothing more but equation (5.7) taken to its limit as $t \to \infty$, thus representing the steady-state behavior of the multiplexer. The procedure of determining the queue length process is more complicated than in the case of UAS, because it involves the solution of eigenvalue/eigenvector problems but in the LST domain. It nevertheless agrees with UAS in the eventual decomposition of the queue length process to its spectral components and it also provides the transient solution which can find application in the context of call admission.

# 5.6. EQUIVALENT BANDWIDTH

One of the major contributions of the fluid flow models, such as the UAS model, is the additional insight that they provide to the asymptotic behavior of the queue length distribution. It can be shown that, asymptotically, the tail of the queue length distribution, $G(x)$, starting from a queue occupancy level $x$ is given by:

```
$G(x) \sim Ae^{-zx} \text{ as } x \to \infty \quad (5.8)$
```

where $z$ is the dominant eigenvalue of the system $(\mathbf{D}, \mathbf{M})$ and $A$ the shorthand of a related constant factor. The exponential tail behavior of the queue length distribution is not a unique feature of the fluid flow models, but it is important in that it reveals the quantitative relationship between the model parameters (through the dominant eigenvalue) and the shape of the tail of the queue length distribution. In addition there exist efficient means to calculate the dominant eigenvalue.

The constant factor $A$, as well as $z$, are defined in terms of the link capacity, $C$, and the source model parameters. Thus, it is possible to invert the asymptotic relationship of the queue length distribution with respect to the link capacity $C$ leading to an expression for $C$ in terms of (a) the source model parameters, (b) a prescribed mass, $\epsilon$, at the tail of the queue length distribution (c) a given buffer size (interpreted as the beginning of the tail of the queue length distribution), $x$. Such