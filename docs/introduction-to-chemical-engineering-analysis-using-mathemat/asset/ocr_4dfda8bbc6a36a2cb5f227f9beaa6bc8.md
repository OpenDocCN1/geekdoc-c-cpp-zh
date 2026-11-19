2.97884Cos[7.16734r] - 0.789547Cos[8.19125r] + 3.41542Sin[1.02391r] +
1.16644Sin[2.04781r] + 0.1662Sin[3.07172r] - 0.34132Sin[4.09562r] -
0.852824Sin[5.11953r] + 0.117358Sin[6.14344r] - 0.74963Sin[7.16734r] -
0.0954014Sin[8.19125r]

![](bbox=[0.22, 0.18, 0.8, 0.47])

Again, we achieved the same results. One of the many other changes that we can make is to change the method used to find the minimum. In this case let's specify "QuasiNewton".

```
(* Set the number of terms in the Fourier Series *)
trms = 8;
(* Clear the value of the first constant *)
a0=.
k=.
Clear[a, b, e]
```

```
(* Create the Fourier Series *)
model4 = a0 + Sum[b[i] * Cos[i * t * k], {i, 1, trms}]+Sum[e[i] * Sin[i * t * k], {i, 1, trms}];
```

```
(* Create the parameter table *)
params4 =
Flatten[Join[{a0}, Table[b[i], {i, 1, trms}],Table[e[i], {i, 1, trms}], {k}]]
```

```
(* Call the NonLinearFit function and create m[r] *)
```