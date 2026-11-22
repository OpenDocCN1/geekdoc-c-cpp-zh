where \( R = r_s/r_v, t_s=t_v=t_s, R_{\infty}\eta \) is the actual vector to scalar speed ratio for the problem concerned, and is a function of vector length through the efficiency \( \eta \). Figure 1.19 shows \( g \) as a function of \( v \) for a variety of values of \( R \) from 2 to 1000. It is clear that for large \( R \) a very high proportion of the arithmetic must be vectorised if a worthwhile gain in performance is to be realised. Obtaining such levels of vectorisation may not be as difficult as it appears, because the introduction of one vector instruction of length \( n \) vectorises \( n \) elemental operations, where \( n \) may be very large. As a measure of the amount of vectorisation required, we define \( v_{1/2} \) as the fraction of arithmetic that must be vectorised in order to obtain one-half of the maximum realisable gain. From equation (1.11b) we obtain

```
\( v_{1/2} = (R-2)/(R-1) \) (1.12a)
```

which in the limit of large \( R \) becomes

```
\( v_{1/2} = 1 - R^{-1} \simeq \text{pipe}(R) \) (1.12b)
```

The relationship (1.12a) is plotted in figure 1.20.

In the limit of an infinitely fast vector unit (\( R \to \infty \)) we find from equation (1.11b).

```
\( r = r_{\infty}/(1-v) \). (1.12c)
```

![](bbox=[0.3, 0.52, 0.7, 0.8])

FIGURE 1.19 The influence of the fraction of arithmetic vectorised \( v \) on the fraction of the maximum gain that is realised \( g \). \( R \) is the vector to scalar speed ratio, \( v_{1/2} \) is the value of \( v \) required to realise half the maximum gain.