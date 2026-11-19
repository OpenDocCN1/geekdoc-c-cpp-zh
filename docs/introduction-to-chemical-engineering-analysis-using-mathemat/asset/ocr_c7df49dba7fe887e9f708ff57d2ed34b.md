```
3.36584 + 1.36438i
CH+ = Evaluate [CH+/sln[[3]]]
-Log10[CH+]
-1 * 10^-12 + 1.4456 * 10^-19 i
12. - 1.36438i
```

The three concentrations contain a real part and an imaginary part. But, when we take - Log10 of the apparent concentration of the protons, we see that the imaginary part of the first solution is so small that we will ignore it and take the pH as 3.38. The other two solutions lead to pH values that have significant imaginary portions that cannot be neglected. And lastly, the CRC handbook in the table of approximate pH values, lists the pH of 0.01 Normal acetic acid as 3.4.

Following Butler (pg. 21-25) we can also ask what happens to the pH when we add in the salt of acetic acid, namely when we also add sodium acetate to the solution? Let CHA0, once again be the analytical concentration of the acid, and CNaA0 be the analytical concentration of the salt. Here is the analysis:

```
CH+ + CA- = Ka CHA
CH+ + COH- = Kw
CHA0 + CNaA0 = CA- + CHA
CNaA0 = CNa+
CH+ + CNa+ = CA- + COH-
```

We assume we know CHA0 and CNaA0 because we measured them analytically and we always know the Ka and Kw. We begin by clearing terms again:

```
CH+ CA- == Ka CHA => CHA = CH+ CA- / Ka
CHA0 + CNaA0 = CA- + CHA => CHA0 + CNaA0 = CA- + CH+ CA- / Ka
= CA- (1 + CH+ / Ka) => CA- = (CHA0 + CNaA0) / (1 + CH+ / Ka)
```