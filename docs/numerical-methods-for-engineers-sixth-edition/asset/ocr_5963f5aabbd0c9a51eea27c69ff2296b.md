As in the previous example, Milne's method usually yields results of high accuracy. However, there are certain cases where it performs poorly (see Ralston and Rabinowitz, 1978). Before elaborating on these cases, we will describe another higher-order multistep approach--the fourth-order Adams method.

# Fourth-Order Adams Method.

A popular multistep method based on the Adams integration formulas uses the fourth-order Adams-Bashforth formula (Table 26.1) as the predictor:

```
y_{i+1}^p = y_i^m + h \left( \frac{55}{24} f_i^m - \frac{59}{24} f_{i-1}^m + \frac{37}{24} f_{i-2}^m - \frac{9}{24} f_{i-3}^m \right) \quad (26.44)
```

and the fourth-order Adams-Moulton formula (Table 26.2) as the corrector:

```
y_{i+1}^c = y_i^m + h \left( \frac{9}{24} f_{i+1}^{i+1} + \frac{19}{24} f_i^m - \frac{5}{24} f_{i-1}^m + \frac{1}{24} f_{i-2}^m \right) \quad (26.45)
```

The predictor and the corrector modifiers for the fourth-order Adams method can be developed from the formulas in Box 26.1 and the error coefficients in Tables 26.1 and 26.2 as

```
E_p = \frac{251}{270} (y_i^m - y_i^0) \quad (26.46)
```

```
E_c = -\frac{19}{270} (y_{i+1}^m - y_{i+1}^0) \quad (26.47)
```

# EXAMPLE 26.6 Fourth-Order Adams Method

# Problem Statement.

Use the fourth-order Adams method to solve the same problem as in Example 26.5.

# Solution.

The predictor [Eq. (26.44)] is used to compute a value at x = 1.

```
y_1^0 = 2 + 1 \left( \frac{55}{24} 3 - \frac{59}{24} 1.993814 + \frac{37}{24} 1.960667 - \frac{9}{24} 2.6365228 \right) = 6.007539
```

```
\varepsilon_t = 3.1\%
```

which is comparable to but somewhat less accurate than the result using the Milne method.

The corrector [Eq. (26.45)] is then employed to calculate

```
y_1^1 = 2 + 1 \left( \frac{9}{24} 5.898394 + \frac{19}{24} 3 - \frac{5}{24} 1.993814 + \frac{1}{24} 1.960666 \right) = 6.253214
```

```
\varepsilon_t = -0.96\%
```

which again is comparable to but less accurate than the result using Milne's method. This result can be substituted back into Eq. (26.45) to iteratively correct the estimate. The process converges to a final corrected value of 6.214424 (\(\varepsilon_t = 0.32\%\)), which is an accurate result but again somewhat inferior to that obtained with the Milne method.