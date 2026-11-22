```
>> [v,d]=eig(a)
```

```
v =

0.7370   0.5910   0.3280
0.5910  -0.3280  -0.7370
0.3280  -0.7370   0.5910
```

```
d =

0.1981         0         0
        0   1.5550         0
        0         0   3.2470
```

The matrix v consists of the system's three eigenvectors (arranged as columns), and d is a matrix with the corresponding eigenvalues on the diagonal. Thus, the package computes that the eigenvalues are λ = 0.1981, 1.555, and 3.247. These values in turn can be substituted into Eq. (28.13) to solve for the natural circular frequencies of the system

```
ω = {
0.4450
√LC
1.2470
√LC
1.8019
√LC
}
```

Aside from providing the natural frequencies, the eigenvalues can be substituted into Eq. (28.12) to gain further insight into the circuit's physical behavior. For example, substituting λ = 0.1981 yields

```
[ 0.8019  -1    0 ] [ i1 ]   {0}
[ -1   1.8019  -1 ] [ i2 ] = {0}
[ 0    -1   1.8019 ] [ i3 ]
```

Although this system does not have a unique solution, it will be satisfied if the currents are in fixed ratios, as in

```
0.8019i1 = i2 = 1.8019i3 (28.14)
```

Thus, as depicted in Fig. 28.15a, they oscillate in the same direction with different magnitudes. Observe that if we assume that i1 = 0.737, we can use Eq. (28.14) to compute the other currents with the result

```
{i} = {
0.737
0.591
0.328
}
```

which is the first column of the v matrix calculated with MATLAB.