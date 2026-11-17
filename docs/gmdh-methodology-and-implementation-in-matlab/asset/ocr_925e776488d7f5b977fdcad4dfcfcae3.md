# Algorithm 5.19 multip function (part 2)

Precondition: from Algorithm 5.18.

```
1 function MULTIP()(continued from Algorithm 5.18)
2 for \( f \leftarrow 1 \) to \( size(neuron(s)) \) do
3 counter p = 1 \(\triangleright\) set counter to 1
4 for \( g \leftarrow 1 \) to \( len(i) \) do
5 if f = 1 then
6 u = neuron(s)(f,g)
7 v = neuron(s)(f,g+1)
8 else
9 u = g
10 v = g+1
11 if neuron(s)(f,g) = neuron(s)(f,g+1) then
12 xnew(p) = xin(u)
13 else
14 for \( w \leftarrow 1 \) to qwe do
15 A(w) = \(\{1, xin(w,u), xin(w,v), xin(w,u)^2, 2xin(w,v)^2, xin(w,u) \cdot xin(w,v)\}\) \(\triangleright\) compute A as a sequence of weighted values of input
16 if metofcal = 1 then
17 a = PINV(A^T \cdot A) \cdot A^T \cdot (y^T) \(\triangleright\) compute the pseudo inverse of A^T \cdot A multiplied by A^T \cdot y^T
18 a = a^T \(\triangleright\) obtain the transpose of a
19 else metofcal = 2
20 [U,S,V] = SVDS(A) \(\triangleright\) compute the singular values of A where U and V are orthonormal and S is diagonal.
21 for \( r \leftarrow 1 \) to size(S) do
22 if S(r,r) > 1e-3 then
23 S(r,r) = 1 / S(r,r)
24 else
25 S(r,r) = 0
26 a = V \cdot S \cdot U^T \cdot (y^T) \(\triangleright\) obtain the matrix products
27 a = a^T \(\triangleright\) obtain the transpose of a
28 continued...
```