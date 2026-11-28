# Description

The above functions return density values, cumulatives, reverse cumulatives, and in one case, derivatives of the indicated probability density function. These functions mirror the Stata functions of the same name and in fact are the Stata functions.

See Probability distributions and density functions in [D] functions for function details. In the syntax diagram above, some arguments have been renamed in hope of aiding understanding, but the function arguments match one to one with the underlying Stata functions.

# Remarks

Remarks are presented under the following headings:

+   - R-conformability
+   - A note concerning ibinomial() and ibinomialtail()
+   - A note concerning ibeta()
+   - A note concerning gammap()

# R-conformability

The above functions are usually used with scalar arguments and then return a scalar result:

```
: x = chi2(10, 12)
: x
.7149434997
```

The arguments may, however, be vectors or matrices. For instance.

```
: x = chi2((10,11,12), 12)
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6363567795   .5543203586  |
+---------------------------------------------+
```

```
: x = chi2(10, (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .7470146767   .7763281832  |
+---------------------------------------------+
```

```
: x = chi2((10,11,12), (12,12.5,13))
: x
      1           2           3
+---------------------------------------------+
1 |  .7149434997   .6727441644   .6309593164  |
+---------------------------------------------+
```

In the last example, the numbers correspond to chi2(10,12), chi2(11,12.5), and chi2(12,13).