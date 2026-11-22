![](bbox=[0.423, 0.063, 0.786, 0.574])

# FIGURE 26.9 Graphical depiction of open and closed Adams integration formulas. (a) The fourth Adams-Bashforth open formula and (b) the fourth Adams/Moulton closed formula.

which can be substituted into Eq. (26.39), and collecting terms gives

```
y_{i+1} = y_i + h \left( \frac{1}{2} f_{i+1} + \frac{1}{2} f_i \right) - \frac{1}{12} h^3 f'''_{i+1} + O(h^4)
```

This formula is called the second-order closed Adams formula or the second Adams-Moulton formula. Also, notice that it is the trapezoidal rule.

The nth-order closed Adams formula can be written generally as

```
y_{i+1} = y_i + h \sum_{k=0}^{n-1} \beta_k f_{i+1-k} + O(h^{n+1})
```

The coefficients \(\beta_k\) are listed in Table 26.2. The fourth-order method is depicted in Fig. 26.9b.