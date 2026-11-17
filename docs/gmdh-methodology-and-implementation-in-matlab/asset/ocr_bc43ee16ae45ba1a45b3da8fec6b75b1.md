# Algorithm 5.16 fitn2 function (part 3)

Precondition: from Algorithm 5.15.

```
function fitn2()(continued from Algorithm 5.15)
if metofcal = 3 then
   a = PINV(AT · A) · AT · (yT)   ▷ compute the pseudo
   inverse of A^T . A multiplied by A^T · y^T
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
   xnew(w,p) = \left( \begin{array}{ c } a(1,1) + a(1,2) \cdot xin(w,u) + a(1,3) \cdot xin(w,v) + \cdots + a(1,4) \cdot xin(w,u)^\wedge 2 \\ + a(1,5) \cdot xin(w,v)^\wedge 2 + a(1,6) \cdot xin(w,u) \cdot xin(w,v) \end{array} \right)
p = p + 1
len(i) = len(i)/2
xin = xnew
continued...
```

inverse of the error given as fit = 1/err. The function returns the polynomial matrices (yout), population (xpop), fitness (fit), sorted fitness (sortfit), and average fitness (averfit) back to the calling function as given in Algorithm 5.17.