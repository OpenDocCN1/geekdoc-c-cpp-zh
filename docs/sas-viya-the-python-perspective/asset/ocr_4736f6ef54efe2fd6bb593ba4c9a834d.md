| TValue | Value of T-statistics for hypothesis testing |
|---|---|
| ProbT | p-value of the T-statistics |

Let's work on a specific set of columns. You can set the inputs parameter of the summary action to obtain the descriptive statistics for specified columns:

```
In [4]: varlist = ['DemAge', 'Purchase_12mon',
'Purchase_6mon']
...: organics.summary(inputs=varlist)
Out[4]:
[Summary]
```

# Descriptive Statistics for ORGANICS

| | Column | Min | Max | N | NMiss | \\
|---|---|---|---|---|---|---|
| 0 | DemAge | 18.00 | 79.00 | 1574340.0 | 114608.0 | \\
| 1 | purchase_12mon | 3698.92 | 4684.88 | 1688948.0 | 0.0 |
| 2 | purchase_6mon | 1668.77 | 2370.87 | 1688948.0 | 0.0 |

| | Mean | Sum | Std | StdErr |
|---|---|---|---|---|
| 0 | 53.797152 | 8.469501e+07 | 13.205734 | 0.010525 |
| 1 | 4189.994798 | 7.076683e+09 | 100.009042 | 0.076954 |
| 2 | 2049.979250 | 3.462308e+09 | 70.731010 | 0.054425 |

| | USS | CSS | CV | TValue | Prob |
|---|---|---|---|---|---|
| 0 | 4.830901e+09 | 2.745512e+08 | 24.547273 | 5111.472302 | 0. |
| 1 | 2.966816e+13 | 1.689252e+10 | 2.386854 | 54448.053001 | 0. |
| 2 | 7.106110e+12 | 8.449592e+09 | 3.450328 | 37665.847454 | 0. |

This code generates summary statistics only for columns that you have specified: DemAge, Purchase_12mon, and Purchase_6mon. In the next example, we compute the summary statistics for the columns for recent purchase amounts and save the result in a local object.

```
In [5]: varlist = ['Purchase_3mon', 'Purchase_6mon',
'Purchase_9mon',
'Purchase_12mon']
...: result = organics.summary(inputs=varlist)
```

The result is a CASResults object that contains the log, the performance data, the server information, and the output of the submitted CAS action.