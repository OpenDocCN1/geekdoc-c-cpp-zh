up for the extra complexity of the program. Oates' method turns out to be a special case of a class of algorithms for the so called 'parallel prefix calculation' that have been described by Ladner and Fisher (1980). In the following section we will analyse the performance of the original method, and leave it as an exercise for the reader to calculate the effect of using the Oates' variation.

# 5.2.3 Relative performance

The performance of the cascade and sequential sum methods will now be compared using the n1/2 method for analysis (§5.1.6). This model of computation assumes that there is an infinite memory, and that there are no memory bank conflicts. Although possibly violated in practice, the above assumptions give a good first basis for the choice of algorithm. A programmer responsible for evaluating sums on a real computer must, of course, give careful consideration to the properties of its memory.

We consider first the problem of finding only the total sum, and compare the sequential method with the cascade total sum method. Both these have the same amount of arithmetic, (n - 1) floating-point operations. However the cascade has fewer vector instructions (log2n) than the sequential (n - 1). It is obvious, therefore, that if both algorithms are executed in the vector unit of a computer, then the cascade method will always be the best, because these are fewer vector start-ups. However, one may ask the question whether it might be better to execute the sequential method in the scalar unit, and thereby avoid suffering the vector start-up overhead altogether. The scalar unit has a slower asymptotic rate, and therefore there will be a break-even problem size, above which it will be better to use the cascade method in the vector unit and gain the benefit of its higher asymptotic performance, and below which it is better to avoid the vector start-up overhead by using the scalar unit, even though its asymptotic performance is lower. This comparison can be quantified by using equation (5.7), with s(n) = (n - 1), s(v) = (n - 1), q(v) = log2n, whence the equation for the equal performance line is

n_{1/2} = [R_{\infty}(n - 1) - (n - 1)]/\log_2 n (5.15a)

or

n_{1/2}/n = (R_{\infty} - 1)(1 - n^{-1})/\log_2 n. (5.15b)

The algorithmic phase diagram corresponding to equation (5.15b) is given in figure 5.3(a) for a ratio of vector-to-scalar asymptotic speeds of R_{\infty} = 2, 5, 10, 50, 100. The diagram is interpreted as follows. Lines of constant n_{1/2} lie at 45° to the axis, and the line for n_{1/2} = 20 corresponding to the CRAY-1 is shown. This computer has R_{\infty} \approx 10, and the intercept between