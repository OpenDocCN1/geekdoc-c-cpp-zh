```
void classical_elimination(Mat2d& A, Vec& b)
{
const size_t n = A.dim1();
// traverse from 1st column to the next-to-last, filling zeros into all elements under the diagonal: for (siz e_t j = 0; j!=n-1; ++j) {
const double pivot = A(j, j);
if (pivot==0) throw Elim_failure(j);
// fill zeros into each element under the diagonal of the ith row: for (siz e_t i = j+1; i!=n; ++i) {
const double mult = A(i,j) / pivot;
A[i][slice(j)] = scale_and_add(A[i][slice(j)), -mult,A[i][slice(j)));
b(i) -= mult*b(j); // make the corresponding change to b
}
}
}
```

The pivot is the element that lies on the diagonal of the row we are currently dealing with. It must be nonzero because we need to divide by it; if it is zero, we give up by throwing an exception: Vec back_substitution(const Mat2d& A, const Vec& b)

```
{
const size_t n = A.dim1();
Vec x(n);
```