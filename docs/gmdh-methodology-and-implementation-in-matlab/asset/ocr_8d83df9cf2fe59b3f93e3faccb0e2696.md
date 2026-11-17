# Table 2.2. Observed, estimated, and error values for the checking points.

| # | Observed | Estimated | Difference | % Diff Error |
|---|---|---|---|---|
| 19 | 15.046 | 14.832 | 0.213 | 1.417 |
| 20 | 15.134 | 14.571 | 0.563 | 3.717 |
| 21 | 21.421 | 20.404 | 1.017 | 4.748 |
| 22 | 18.186 | 17.868 | 0.318 | 1.751 |
| 23 | 17.274 | 17.524 | 0.251 | 1.450 |
| 24 | 18.430 | 17.871 | 0.559 | 3.033 |
| 25 | 18.636 | 17.154 | 1.482 | 7.952 |
| 26 | 15.777 | 15.399 | 0.378 | 2.396 |

```
for i=nt+1:n
c=c+1;
u=a2 + b2*x(i,1) + c2*x(i,3) + d2*x(i,1)*x(i,1) + e2*x(i,3)*x
(i,3) + f2*x(i,1)*x(i,3);
v=a3 + b2*x(i,3) + c3*x(i,4) + d3*x(i,3)*x(i,3) + e3*x(i,4)*x
(i,4) + f3*x(i,3)*x(i,4);
yc(c)=a1 + b1*u + c1*v + d1*u*u + e1*v*v + f1*u*v;
end
```

After the first iteration, the checking error decreases while the coefficient of determination increases; the final values are 0.002 and 0.975 respectively. The GMDH algorithm converged after 2 generations. Table 2.2 shows the observed, estimated, and error values. Figure 2.2 shows the absolute difference between the measured and estimated test data while Fig. 2.3 shows the percentage difference between the measured and estimated test data

# GMDH output information:

+   d[2] = 0.006
+   d[8] = 0.007
+   d[3] = 0.008
+   d[9] = 0.008
+   d[4] = 0.008
+   d[5] = 0.009