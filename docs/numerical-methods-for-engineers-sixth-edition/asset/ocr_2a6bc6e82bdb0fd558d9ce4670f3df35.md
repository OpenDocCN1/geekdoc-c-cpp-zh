```
SUB Regress(x, y, n, a1, a0, syx, r2)
sumx = 0: sumxy = 0: st = 0
sumy = 0: sumx2 = 0: sr = 0
DOFOR i = 1, n
    sumx = sumx + xi
    sumy = sumy + yi
    sumxy = sumxy + xi*yi
    sumx2 = sumx2 + xi^2
END DO
ym = sumy/n
a1 = (n*sumxy - sumx*sumy)/(n*sumx2 - sumx*sumx)
a0 = ym - a1*xm
DOFOR i = 1, n
    st = st + (yi - ym)^2
    sr = sr + (yi - a1*xi - a0)^2
END DO
syx = (sr/(n - 2))^0.5
r2 = (st - sr)/st
END Regress
```

# FIGURE 17.6 Algorithm for linear regression.

# EXAMPLE 17.3 Linear Regression Using the Computer

Problem Statement. We can use software based on Fig. 17.6 to solve a hypothesis-testing problem associated with the falling parachutist discussed in Chap. 1. A theoretical mathematical model for the velocity of the parachutist was given as the following [Eq. (1.10)]:

```
v(t) = gm/c (1 - e^(-(c/m)t))
```

where v = velocity (m/s), g = gravitational constant (9.8 m/s²), m = mass of the parachutist equal to 68.1 kg, and c = drag coefficient of 12.5 kg/s. The model predicts the velocity of the parachutist as a function of time, as described in Example 1.1.

An alternative empirical model for the velocity of the parachutist is given by

```
v(t) = gm/c (t / (3.75 + t)) (E17.3.1)
```

Suppose that you would like to test and compare the adequacy of these two mathematical models. This might be accomplished by measuring the actual velocity of the parachutist