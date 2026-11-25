```
for (index j = 0; j<n-1; ++j) {
    const double pivot = A(j,j);
    if (pivot == 0) throw Elim_failure(j);

    // fill zeros into each element under the diagonal of the ith row:
    for (index i = j+1; i<n; ++i) {
        const double mult = A(i,j) / pivot;
        A[i].slice(j) = scale_and_add(A[j].slice(j), -mult, A[i].slice(j));
        b(i) -= mult*b(j);        // make the corresponding change to b
    }
}
}
```

The “pivot” is the element that lies on the diagonal of the row we are currently dealing with. It must be nonzero because we need to divide by it; if it is zero we give up by throwing an exception:

```
Vector back_substitution(const Matrix& A, const Vector& b)
{
    const Index n = A.dim1();
    Vector x(n);

    for (Index i = n-1; i>= 0; --i) {
        double s = b(i)-dot_product(A[i].slice(i+1),x.slice(i+1));

        if (double m = A(i,i))
            x(i) = s/m;
        else
            throw Back_subst_failure(i);
    }

    return x;
}
```

# 24.6.2 Pivoting

We can avoid the divide-by-zero problem and also achieve a more robust solution by sorting the rows to get zeros and small values away from the diagonal. By “more robust” we mean less sensitive to rounding errors. However, the values change as we go along placing zeros under the diagonal, so we have to also