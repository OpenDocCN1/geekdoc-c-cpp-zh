![](bbox=[0.3, 0.05, 0.82, 0.34])

![](bbox=[0.3, 0.38, 0.82, 0.67])

In addition, it is also instructive to generate a state-space plot, that is, a plot of the dependent variables versus each other by

```
>> plot(y(:,1),y(:,2))
```

which yields Fig. 27.10.

MATLAB also has a range of functions designed for stiff systems. These include ODE15S and ODE23S. As in the following example, they succeed where the standard functions fail.