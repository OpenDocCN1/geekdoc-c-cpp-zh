
## Algorithm 5.15 fitn2 function (part 2)

Precondition: from Algorithm 5.14.

```
1 function fitn2()(continued from Algorithm 5.14)
2     for f <- 1 to size(neuron(s)) do
3         counter p = 1     ▷ set counter to 1
4         for g <- 1 to len(i) do
5             if f = 1 then
6                 u = neuron(s)(f,g)
7                 v = neuron(s)(f,g+1)
8             else
9                 u = g
10                v = g+1
11            if neuron(s)(f,g) = neuron(s)(f,g+1) then
12                xnew(p) = xin(u)
13            else
14                for w <- 1 to qwe do
15                    A(w) = {1, xin(w, u), xin(w, v), xin(w, u)^2, xin(w, v)^2, xin(w, u) · xin(w, v)}     ▷ compute A as a sequence of weighted values of input
16                    if metofcal = 1 then
17                        a = PINV(A^T · A) · A^T · (y^T)     ▷ compute the pseudo inverse of A^T · A multiplied by A^T · y^T
18                        a = a^T     ▷ obtain the transpose of a
19                    else metofcal = 2
20                        [U, S, V] = SVD(A)     ▷ compute the singular values of A where U and V are orthonormal and S is diagonal.
21                        for r <- 1 to size(S) do
22                            if S(r,r) > 1e-3 then
23                                S(r,r) = 1 / S(r,r)
24                            else
25                                S(r,r) = 0
26                        a = V · S · U^T · (y^T)     ▷ obtain the matrix products
27                        a = a^T     ▷ obtain the transpose of a
28                    continued...
```

## Algorithm 5.16 fitn2 function (part 3)

Precondition: from Algorithm 5.15.

```
function fitn2()(continued from Algorithm 5.15)
if metofcal = 3 then
   a = PINV(A^T · A) · A^T · (y^T)   ▷ compute the pseudo
   inverse of A^T · A multiplied by A^T · y^T
   a = a^T   ▷ obtain the transpose of a
   [x] = f(xin,qwe,A,u,v,a)   ▷ call function run_lm() to
   generate x
   a = x   ▷ assign x to a
else metofcal = 4
   a = [IG]^T   ▷ obtain the transpose of IG
   [x] = f(xin,qwe,A,u,v,a)   ▷ call function run_lm() to
   generate x
   a = x   ▷ assign x to a
for w <- 1 to qwe1 do
   xnew(w,p) = (
       a(1,1) + a(1,2) · xin(w,u) + a(1,3) · xin(w,v) + ⋯ + a(1,4) · xin(w,u)^2
       + a(1,5) · xin(w,v)^2 + a(1,6) · xin(w,u) · xin(w,v)
   )
p = p + 1
len(i) = len(i)/2
xin = xnew
continued...
```

inverse of the error given as fit = 1/err. The function returns the polynomial matrices (yout), population (xpop), fitness (fit), sorted fitness (sortfit), and average fitness (averfit) back to the calling function as given in Algorithm 5.17.

## Algorithm 5.17 fitn2 function (part 4)

Precondition: from Algorithm 5.16.

```
1 function fitn2()(continued from Algorithm 5.16)
2 for l <- 1 to qwe do
3    err(i) = err(i) + (xin(l) - y(l))^2   ▷ compute error
4    yout = xin   ▷ assign yout from xin
5    err = err/qwe   ▷ cumulative error
6    fit = 1/err   ▷ fitness error
7    averfit <- mean fit   ▷ average fitness
8    sortfit <- sort fit   ▷ sorted fitness
9    return yout, xpop, fit, sortfit, averfit
```

## 5.13. Multip Function

The multip() function is the final objective evaluation function. The required parameters for this function is the input file data (xin), the problem data (y), column size of xin (xin_col), best population best_pop, the data size minus the N_Prediction value (N_trn) and the method (1, 2 or 3 of metofcal).

This function mirrors that of fitn2(), the major difference being the use of the best population in the computations. Once the function is called with the parameters, the neuron(s) counter nn is initialized. The next step involves the pairwise sorting of the best population into ascending order. If the value of the len array n is 2, then the neuron(s) layer is obtained directly from the best population, otherwise the layer is computed as layer = log(n)/log(2). If n is 32, then the layer is decremented by 1. The neuron(s) layer counter h is initialized to 1.

The neuron(s) is updated by neuron(s) (i + 1, h) = neuron(s)(i, j) · ((xin_col + 1) ^ (2 ^ (i - 1))) + neuron(s)(i, j + 1), with the counter h being incremented after each iteration. The major difference in this calculation is the use of the xin_col and not the problem dimension ninp.

After each iteration of the layer, the population is sorted pairwise as shown in Algorithm 5.18.

## Algorithm 5.18 multip function (part 1)

Precondition: input file data (xin), the problem data (y), column size of xin (xin_col), best population best_pop, the data size minus the N_Prediction (N_trn) and the method (1, 2 or 3) (metofcal).

```
1 function MULTIP()(xin, y, xin_col, best_pop, N_Prediction,
N_trn, metofcal)
2 nn = 1 ▷ neuron(s) counter
3 best_pop <- pairwise sort ▷ sort each dual individual
pairwise in descending order
4 for i <- 1 to size(best_pop) do
5 n = len(i)
6 if n = 2 then
7 neuron(s)(1) = best_pop(i) ▷ copy pop into
neuron(s)
8 else
9 layer = log(n)/log(2) ▷ compute layer
10 if n = 32 then
11 layer = layer - 1; qwe ▷ set counter
12 h = 1
13 for j <- 1 to size(len) do
14 neuron(s)(i + j) = neuron(s)(i, j) · ((xin_col + 1)^(2*(i - 1))) + neuron(s)(i, j + 1) ▷ compute neuron(s) layer
h = h + 1
15 neuron(s) <- pairwise sort ▷ sort each dual
individual pairwise in descending order
16 continued...
```

Algorithms 5.19 and 5.20 are likewise similar in the application to fitn2() function. The major difference is the application of the multip matrix which is updated by the coefficients vector a after the application of metofcal routines. The second difference is the updating of the yout by the transpose of xnew.

The two error calculations, the error prediction (err_predict) and training error (err_train) are computed in Algorithm 5.21. The

## Algorithm 5.19 multip function (part 2)

Precondition: from Algorithm 5.18.

```
1 function MULTIP()(continued from Algorithm 5.18)
2 for f <- 1 to size(neuron(s)) do
3 counter p = 1 ▷ set counter to 1
4 for g <- 1 to len(i) do
5 if f = 1 then
6 u = neuron(s)(f,g)
7 v = neuron(s)(f,g+1)
8 else
9 u = g
10 v = g+1
11 if neuron(s)(f,g) = neuron(s)(f,g+1) then
12 xnew(p) = xin(u)
13 else
14 for w <- 1 to qwe do
15 A(w) = {1, xin(w,u), xin(w,v), xin(w,u)^2, xin(w,v)^2, xin(w,u) · xin(w,v)} ▷ compute A as a sequence of weighted values of input
16 if metofcal = 1 then
17 a = PINV(A^T · A) · A^T · (y^T) ▷ compute the pseudo inverse of A^T · A multiplied by A^T · y^T
18 a = a^T ▷ obtain the transpose of a
19 else metofcal = 2
20 [U,S,V] = SVD(A) ▷ compute the singular values of A where U and V are orthonormal and S is diagonal.
21 for r <- 1 to size(S) do
22 if S(r,r) > 1e-3 then
23 S(r,r) = 1 / S(r,r)
24 else
25 S(r,r) = 0
26 a = V · S · U^T · (y^T) ▷ obtain the matrix products
27 a = a^T ▷ obtain the transpose of a
28 continued...
```

## Algorithm 5.20 multip function (part 3)

Precondition: from Algorithm 5.19.

```
function MULTIP()(continued from Algorithm 5.19)
if metofcal = 3 then
    a = PINV(A^T · A) · A^T · (y^T) ▷ compute the pseudo
    inverse of A^T · A multiplied by A^T · y^T
    a = a^T ▷ obtain the transpose of a
    [x] = f(xin, qwe, A, u, v, a) ▷ call function run_lm() to
    generate x
    a = x ▷ assign x to a
else metofcal = 4
    a = [IG]^T ▷ obtain the transpose of IG
    [x] = f(xin, qwe, A, u, v, a) ▷ call function run_lm() to
    generate x
    a = x ▷ assign x to a
multip(nn) = a ▷ assign a to multip
nn = nn + 1 ▷ increment neuron(s) counter
for w <- 1 to qwe1 do
    xnew(w,p) = (
        a(1,1) + a(1,2) · xin(w,u) + a(1,3)
        · xin(w,v) + · · · + a(1,4) · xin(w,u)^2
        + a(1,5) · xin(w,v)^2 + a(1,6)
        · xin(w,u) · xin(w,v)
    )
p = p + 1
len(i) = len(i)/2 ▷ decrease len values by half
xin = xnew ▷ update xin by xnew
yout = xnew^T ▷ update yout by transpose of xnew
continued...
```

error prediction is calculated as err_predict = err_predict / (qwe1 - qwe) and the training error is given as err_train = err / qwe, where qwe1 is the total sample size and qwe is the sample size minus the N_Prediction. The function returns yout to the calling function.
