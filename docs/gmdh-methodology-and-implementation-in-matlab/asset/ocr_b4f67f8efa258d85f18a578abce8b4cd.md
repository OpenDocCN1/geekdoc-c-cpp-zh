are indexed xin for u and v, the fourth and fifth columns are the squared values of second and third columns and the final column is the product of the second and third columns.

If the metofcal is selected as 1 in the input file, then resultant matrix a is computed as the transpose of a = PINV(A^T.A).A^T.(y^T), where the pseudo-inverse of the product of matrix A and its transpose A^T is multiplied by the product of the transpose A^T and input y^T.

If the metofcal is selected as 2 in the input file, then the singular values of the coefficients vector A is computed as [U,S,V] = SVDS(A), where U and V are orthonormal and S is diagonal matrix. Iterating though the diagonal matrix S, each subsequent entry is checked against a minimum value and adjusted. Thereafter, the resultant matrix a can computed as the transpose of a = V . S . U^T . (y^T), which is the product of V, S, U^T and y^T as given in Algorithm 5.15.

Likewise if metofcal is 3, then the same procedure for metofcal = 1 is used to generate a. The external function run_lm() and LMFnlsqman() is called to generate a. Similar approach is also used when metofcal is 4, apart from the initial allocation of a, instead the transpose of the global IG is used. As we have only used metofcal of 1 and 2 in our experimentations, the detailed description of the functions run_lm() and LMFnlsqman() is omitted.

Once the layers have been generated, the coefficients vector is computed as:

```
xnew(w, p) = ( a(1,1) + a(1,2) . xin(w,u) + a(1,3) . xin(w,v)
+ ... + a(1,4) . xin(w,u)^2 + a(1,5)
. xin(w,v)^2 + a(1,6) . xin(w,u) . xin(w,v)
)
```

where w is the iterator for the qwe1 and u, v are indexes. Subsequently, value in array len is then halved and xin is updated from xnew. The outline of this can be seen in Algorithm 5.16.

If the value of len is 32 in any position, a similar procedure to Algorithms 5.15 and 5.16 is applied with the exception being that u = 1 and v = 2.

The error is computed as err(i) = err(i) + (xin(l) - y(l))^2, where i is the population counter and l is the iterator for wqe. The average error is given as a factor of err = err/qwe whereas fitness is the