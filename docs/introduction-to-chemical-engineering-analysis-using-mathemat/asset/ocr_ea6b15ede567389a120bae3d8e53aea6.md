\left\{\begin{aligned} r[t] \to - \frac{ro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o}^{Cell} \right)^{1/4}}{\rho_{H2O}^{1/4}} \\ r[t] \to - \frac{iro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o}^{Cell} \right)^{1/4}}{\rho_{H2O}^{1/4}} \\ r[t] \to \frac{iro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o}^{Cell} \right)^{1/4}}{\rho_{H2O}^{1/4}} \\ r[t] \to \frac{ro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o}^{Cell} \right)^{1/4}}{\rho_{H2O}^{1/4}} \end{aligned} \right\},

There are four solutions to this equation, two are real and two are complex. Of the two real solutions, only the second is physical, since it is a growing function of time:

\frac{ro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o}^{Cell} \right)^{1/4}}{\rho_{H2O}^{1/4}}

```
r[t_]:= \frac{ro^{3/4} \left( ro_{H2O} - 4\pi Pmr(-1+y)C_{salt,o} \right)^{1/4}}{\rho_{H2O}^{1/4}}

ro = 10^{-4};
Pm = 10^{-3};
y = 0.9;
C_{salt,o} = 0.01;
\rho_{H2O} = 1;
tmax = 1000 \frac{3Pm}{r[0]}

(* We solve for the time when the cell explodes *)
Solve \left[ 3ro == \frac{ro^{3/4} \left( ro_{H2O} - 4\pi Pm tcr (-1+y)C_{salt,o} \right)^{1/4}}{\rho_{H2O}^{1/4}}, tcr \right]

Plot \left[ r[t] 10^4, \{t, 0, tmax\} \right],
```