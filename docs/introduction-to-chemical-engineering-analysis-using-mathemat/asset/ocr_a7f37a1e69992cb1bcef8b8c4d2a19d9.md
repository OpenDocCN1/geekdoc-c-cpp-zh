```
((-rhc + Kdzfrhc + yo(theta*hc + rhc)-
Kdz(theta*hc + rhc))rsc)+
e^(theta*(2*theta*hc (1/(rhc* + Kd/rsc))
(r*hc*rsc + Kd*theta*(rhc + zfrhc)))))/
((Kd*rhc + rsc)(Kd*theta*rhc + (theta*hc + rhc)*rsc))
```

```
z[theta_]:=
( e^(-theta*(2*theta*hc (1/(rhc* + Kd/rsc)))
( e^(theta*theta*hc (1/(rhc* + Kd/rsc)) ((-1 + yo)*rhc + (-zf + zo)*rsc)
(Kd*theta*rhc + (theta*hc + rhc)*rsc)+
e^(theta*(2*theta*hc (1/(rhc* + Kd/rsc)))(Kd*rhc + rsc)
(theta*rhc + zf(theta*hc + rhc)*rsc)+
e^(theta*rhc*(Kd - yo + Kdz)*theta*rhc+
(rhc - Kdz*frhc - yo*(theta*hc + rhc)+
Kdz*theta*(theta*hc + rhc))rsc)))/
((Kd*rhc + rsc)(Kd*theta*rhc + (theta*hc + rhc)*rsc))
```

Next, we can examine the time dependent behavior of these solutions. One reason to do so, is to examine how long the model predicts for the process to reach a steady state. We choose parameter values, and in this case we let the initial concentration of product i in the aqueous phase within Unit 1 be zero, yo = 0:

+   zf = 0;
+   zo = 0;
+   yo = 0;
+   rhc = 10^-1; (* Parameters *)
+   theta*hc = 10;