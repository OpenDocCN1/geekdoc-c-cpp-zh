```
## par par2 real res2
## BSolve 1.0000 1.00e+00 0.00000001 -0.00000001
## same 1.0000 1.00e+00 0.00000000 0.00000000
## dfsae 1.0000 1.00e+00 0.00000000 0.00000000
## nleqslv 1.0000 1.00e+00 0.00000000 0.00000000
## nleqslvJV 1.0000 1.00e+00 0.00000000 0.00000000
## nleqslvJVB 1.0000 1.00e+00 0.00000000 0.00000000
## nls.lm 1.4851 2.06e-06 2.054770 -0.3756872
## nls.lm-noJ 1.4851 4.57e-05 2.054591 -0.3756979
## nlfb 1.0000 1.00e+00 0.00000000 0.00000000
## nlfb-noJ 1.0000 1.00e+00 0.00000000 0.00000000
```

The timing for the different methods – mean and standard deviation in milliseconds – over the default 100 times each method is run by microbenchmark is as follows.

```
## mean(t) sd(t)
## BSolve 2343 300
## same 1573 274
## dfsae 974 47
## nleqslv 1076 1925
## nleqslvJV 454 25
## nleqslvJVB 502 42
## nls.lm 733 32
## nls.lm-noJ 777 35
## nlfb 5934 573
## nlfb-noJ 6252 344
```

This timing data largely reflects the nature and implementation of the methods. nlfb and nls.lm are very similar methods, but the latter is implemented in Fortran and the former is implemented in R and designed to aggressively seek solutions. Both methods for nonlinear least squares. nleqslv is intended to solve NLEs and it is implemented in Fortran. If there are no surprises, it is that

+   - the standard deviations of times are quite large, suggesting that it is difficult to time methods accurately in a general-purpose computer,
+   - none of the approaches takes very much time. These are fairly inexpensive tasks.

The count and status data are

```
## fevals jevals niter ncode
## BSolve 68 NA 6 0
## same 33 NA 16 0
## dfsae 17 NA 16 0
## nleqslv 12 1 10 1
## nleqslvJV 6 5 5 1
## nleqslvJVB 12 1 10 1
## nls.lm NA NA 11 NA
## nls.lm-noJ NA NA 12 NA
## nlfb 11 7 NA NA
## nlfb-noJ 11 7 NA NA
```