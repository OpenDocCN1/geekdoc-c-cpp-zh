![](bbox=[0.22, 0.08, 0.82, 0.38])

This is a model of how the system should behave and it is simply a linear function of time. We can go one step further and make this plot over with mass on the x-axis. This is handy, because if the filling process needs to be stopped at some point to pack the bed more tightly, it is easy to know exactly where the process left off.

```
h_reactor = 25 ft;
\dot{m}_{in} = 1000 lb / h;
d = 5 ft;
\rho_b = 63.2 lb / ft^3 ;
h_diff[t_] := h_reactor - \frac{\dot{m}_{in} t}{\frac{1}{4} (\pi d^2) \rho_b}
(* The expression is a function *)
m_catalyst[t_] := \dot{m}_{in} t
Grid [Table [{m_catalyst[t h], h_diff[t h]}, {t, 0.1, 31}]]
```