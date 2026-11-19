```
h_reactor = 25ft;
m_dot_in = 1000lb / h;
d = 5ft;
rho_b = 63.2lb / ft^3 ;
h_diff[t_] := h_reactor - \frac{m_dot_in}{\frac{1}{4}(\pi d^2)rho_b}
(* The expression is function *)
Plot[h_diff[t h], {t, 0.1, 31}]
```

![](bbox=[0.21, 0.34, 0.82, 0.65])

Interestingly, there is no output. We can go back and do a Table of this function to see if it is working:

```
Table[h_diff[t h], {t, 0.1, 31}]
[24.9194ft, 24.1136ft, 23.3077ft, 22.5019ft, 21.696ft, 20.8902ft, 20.0843ft, 19.2785ft, 18.4726ft, 17.6668ft, 16.8609ft, 16.0551ft, 15.2492ft, 14.4434ft, 13.6375ft, 12.8317ft, 12.0259ft, 11.222ft, 10.4142ft, 9.60831ft, 8.80246ft, 7.99661ft, 7.19076ft, 6.38492ft, 5.57907ft, 4.77322ft, 3.96737ft, 3.16152ft, 2.35568ft, 1.54983ft, 0.743981ft]
```