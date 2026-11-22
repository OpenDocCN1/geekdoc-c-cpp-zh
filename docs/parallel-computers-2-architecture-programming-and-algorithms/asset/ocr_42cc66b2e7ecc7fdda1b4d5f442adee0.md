an effectiveness of less than 50% as unacceptable, then by definition the grain (or segment) size, s, must exceed \(s_{1/2}\). If, on the other hand, we ask for the break even grain size, \(s_o\), above which it is faster to suffer the synchronisation overhead and split the job between p processors than to avoid synchronisation altogether by using a single processor, we obtain, equating (1.14) and (1.16):

```
\(s_0 = s_{1/2}((p - E_p^{-1}))\) (1.18)
```

For perfect scheduling (\(E_p = 1\)) this result is exactly analogous to the vector break even length, \(n_o\), calculated in equation (1.10) and plotted in figure 1.18, with the number of processors, p, taking the place of the ratio of vector to scalar processing rates \(R_\infty\).

Like \(n_{1/2}\), the synchronisation parameter, \(s_{1/2}\), should be considered as an experimental quantity to be measured on any MIMD system, and such measurements are reported for the two-cpu CRAY X-MP and IBM /CAP in Chapter 2 (Hockney 1985a, 1987d), and the Denelcor HEP in Chapter 3 (Hockney and Snelling 1984, Hockney 1985c). The programs used differ in detail according to the synchronisation and multi-tasking software provided by the system. However, the principle is as follows. As with the measurement of \(n_{1/2}\) in program (1.5) an element-by-element vector multiply is chosen as the task to be subdivided amongst the instruction streams. When the vector length is a multiple of the number of instruction streams (or processors) the work can be perfectly scheduled, and for these vector lengths we measure the time, t, as a function of the amount of arithmetic, s, and fit the results to

```
\(t = r_\infty^{-1}(s + s_{1/2})\) (1.19a)
```

and the average performance is given by the pipeline function

```
\(r = r_\infty \text{pipe}(s/s_{1/2})\) (1.19b)
```

The same subroutine is given to each instruction stream which consists of the DO 10 loop of program (1.5) with parameters specifying the starting and ending values of I. These are set by the master control program to different values in each instruction stream, to ensure that each stream performs a different section of the original vector multiply operation.

Different cases can be distinguished for the synchronisation measurement according to the different synchronisation primitives that are provided, and in a network system according to whether the required data is in the processors or must be transferred across the network. In the latter case one is also including the cost of communication in the measurement. To study synchronisation alone one would assume the data was available in the local memory of each processor. A study of the worst and best values for \(r_\infty\) and \(s_{1/2}\) gives a span of values between which those applicable in actual problems can be expected to lie. In a tightly coupled system which has fast communication between the processors, the range between best and worst cases should be