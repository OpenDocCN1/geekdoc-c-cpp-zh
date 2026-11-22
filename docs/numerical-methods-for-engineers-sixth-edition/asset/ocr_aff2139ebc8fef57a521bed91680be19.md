1.16 Cancer cells grow exponentially with a doubling time of 20 h when they have an unlimited nutrient supply. However, as the cells start to form a solid spherical tumor without a blood supply, growth at the center of the tumor becomes limited, and eventually cells start to die.

+   (a) Exponential growth of cell number \( N \) can be expressed as shown, where \( \mu \) is the growth rate of the cells. For cancer cells, find the value of \( \mu \).

```
\(\frac{dN}{dt} = \mu N\)
```

+   (b) Write an equation that will describe the rate of change of tumor volume during exponential growth given that the diameter of an individual cell is 20 microns.

+   (c) After a particular type of tumor exceeds 500 microns in diameter, the cells at the center of the tumor die (but continue to take up space in the tumor). Determine how long it will take for the tumor to exceed this critical size.

1.17 A fluid is pumped into the network shown in Fig. P1.17. If \( Q_2 = 0.7, Q_3 = 0.5, Q_7 = 0.1, \text{and } Q_8 = 0.3 \, \text{m}^3/\text{s} \), determine the other flows.

![](bbox=[0.05, 0.415, 0.49, 0.64])

Figure P1.17

1.18 The following information is available for a bank account:

| Date | Deposits | Withdrawals | Interest | Balance |
| :--- | :--- | :--- | :--- | :--- |
| 5/1 | | | | 1512.33 |
| 6/1 | 220.13 | 327.26 | | |
| 7/1 | 216.80 | 378.61 | | |
| 8/1 | 450.25 | 106.80 | | |
| 9/1 | 127.31 | 350.61 | | |

Note that the money earns interest which is computed as Interest = \( iB_i \) where \( i = \) the interest rate expressed as a fraction per month, and \( B_i \) the initial balance at the beginning of the month.

+   (a) Use the conservation of cash to compute the balance on 6/1, 7/1, 8/1, and 9/1 if the interest rate is 1% per month \( i = 0.01/\text{month} \). Show each step in the computation.

+   (b) Write a differential equation for the cash balance in the form \(\frac{dB}{dt} = f(D(t), W(t), i)\)

where \( t = \) time (months), \( D(t) = \) deposits as a function of time ($/month), \( W(t) = \) withdrawals as a function of time ($/month). For this case, assume that interest is compounded continuously; that is, interest = \( iB \).

+   (c) Use Euler's method with a time step of 0.5 month to simulate the balance. Assume that the deposits and withdrawals are applied uniformly over the month.

+   (d) Develop a plot of balance versus time for (a) and (c).

1.19 The velocity is equal to the rate of change of distance \( x \) (m), \(\frac{dx}{dt} = v(t)\)

+   (a) Substitute Eq. (1.10) and develop an analytical solution for distance as a function of time. Assume that \( x(0) = 0 \).

+   (b) Use Euler's method to numerically integrate Eqs. (P1.19) and (1.9) in order to determine both the velocity and distance fallen as a function of time for the first 10 s of free fall using the same parameters as in Example 1.2.

+   (c) Develop a plot of your numerical results together with the analytical solutions.