![](bbox=[0.206, 0.083, 0.735, 0.363])

Each of these lines cuts through the abscissa at 29.9336, which corresponds to the Log_e of the constant A-factor, as it should:

```
Log[A]/N
```

```
Exp[%]
```

```
29.9336
```

```
1. x 10^13
```

We can find the ratio of two rate constant values that have the same activation energy at different temperatures as follows:

```
ratio[T1_ , T2_ , Ea_ ]:= Exp [ - Ea/R (1/T2 - 1/T1) ]
```

At an activation energy of 55 kJ per mole, we see the ratio is just at a value of two between 300 and 310K:

```
R = 8.314;
```

```
ratio [300, 310, 55 * 10^3]
```

```
2.03669
```

We can also see that as the magnitude of the temperatures rises, then for the same ten degree difference, the ratio is diminished for the same activation energy: