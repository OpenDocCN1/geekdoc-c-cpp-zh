![](bbox=[0.335, 0.065, 0.865, 0.355])

FIGURE 28.13
Results of Euler integration versus exact solution. Note that only every tenth output point is plotted.

![](bbox=[0.455, 0.465, 0.745, 0.545])

FIGURE 28.14
An LC network.

of ODEs:

```
-L_1 \frac{di_1}{dt} - \frac{1}{C_1} \int_{-\infty}^{t} (i_1 - i_2) dt = 0
-L_2 \frac{di_2}{dt} - \frac{1}{C_2} \int_{-\infty}^{t} (i_2 - i_3) dt + \frac{1}{C_1} \int_{-\infty}^{t} (i_1 - i_2) dt = 0
-L_3 \frac{di_3}{dt} - \frac{1}{C_3} \int_{-\infty}^{t} i_3 dt + \frac{1}{C_3} \int_{-\infty}^{t} (i_2 - i_3) dt = 0
```

Notice that we have represented the voltage drop across the capacitor as

```
V_C = \frac{1}{C} \int_{-\infty}^{t} i \, dt
```

This is an alternative and equivalent expression to the relationship used in Eq. (28.9) and introduced in Sec. 8.3.