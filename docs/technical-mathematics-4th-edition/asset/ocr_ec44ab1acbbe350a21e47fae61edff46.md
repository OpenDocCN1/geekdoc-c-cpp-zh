# **EXAMPLE 20.23**

Find the sum of the first 14 terms of the arithmetic sequence 9, 3, −3, …

**SOLUTION** In this sequence, $d = -6$, $a_1 = 9$, and $n = 14$. From Section 20.2, we know that

```
$a_{14} = a_1 + (14 - 1)d$  
$= 9 + 13(-6)$  
$= -69$
```

We can now find the sum of the first 14 terms.

```
$S_{14} = \frac{14(a_1 + a_{14})}{2}$  
$= \frac{14(9 - 69)}{2}$  
$= -420$
```

The sum of the first 14 terms of this sequence is $-420$.

# GEOMETRIC SERIES

Now let’s see if we can develop a similar formula for the first $n$ terms of a geometric series. The sum of the first $n$ terms of a geometric sequence is

```
$S_n = a_1 + a_1r + a_1r^2 + a_1r^3 + \dots + a_1r^{n-1}$  (3)
```

Multiplying both sides of equation (3) by $r$, we get

```
$rS_n = a_1r + a_1r^2 + a_1r^3 + a_1r^4 + \dots + a_1r^{n-1} + a_1r^n$  (4)
```

If we subtract equation (4) from equation (3), we get

```
$S_n - rS_n = a_1 - a_1r^n$
```

Factoring each side $S_n(1 - r) = a_1(1 - r^n)$ and solving for $S_n$, we have the following formula for the first $n$ terms of a geometric sequence.

![](bbox=[0.35, 0.76, 0.45, 0.81])

# **SUM OF FIRST N TERMS OF A GEOMETRIC SEQUENCE**

The sum $S_n$ of the first $n$ terms of a geometric sequence is

```
$S_n = a_1 \frac{1 - r^n}{1 - r}$
```

where $a_1$ is the first term and $r$ is the common ratio.

# **EXAMPLE 20.24**

Find the sum of the first 10 terms of the geometric sequence 4, −8, 16, −32, ….

**SOLUTION** In this sequence, $a_1 = 4$, $r = -2$, and $n = 10$.

```
$S_{10} = 4 \frac{1 - (-2)^{10}}{1 - (-2)}$
```