The choice between n or n^2 parallelism will follow the same rationale as used in the choice of iterative methods. We would expect to use n parallelism on computers such as the CRAY X-MP and n^2 parallelism on computers such as the ICL DAP. Given, however, that both levels of parallelism are equally suited to the hardware of the computers, as would be the case for the CDC CYBER 205, we may still ask which algorithm is the best. The PARAFT_par algorithm will have the higher performance if:

$t_{MULTFT} > t_{PARAFT_{par}}$ (5.137a)

whence

$\frac{n_{1/2}}{n} > \frac{6n}{10n - 16}$ (5.137b)

The regions of the (n_1/2/n, n) plane which favour the use of the two algorithms, using equation (5.137b), are shown in figure 5.24. We see that, for vectors of any reasonable length (say n > 10), the PARAFT_par method is favoured if (n_1/2/n) >= 0.5. That is to say, not surprisingly, that if the computer 'looks' parallel when measured on the scale of the vector (n_1/2 >= n/2), then an algorithm that is designed to maximise the extent of parallel operation is favoured.

![](bbox=[0.25, 0.53, 0.75, 0.83])

FIGURE 5.24 Regions of the (n_1/2/n, n) plane favoured for the implementation of the MFT method by either the MULTFT algorithm or the PARAFT_par algorithm. From equation (5.137b).