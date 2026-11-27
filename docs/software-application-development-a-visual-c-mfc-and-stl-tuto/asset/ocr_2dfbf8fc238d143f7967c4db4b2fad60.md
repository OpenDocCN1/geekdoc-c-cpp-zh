```
for(u=0; u<n; u++)
{
    A[iocol[u] * = pivinv;
}
```

```
for(u=0; u<m; u++)
{
    B[iocol[u] * = pivinv;
}
```

```
// Now the rows are reduced, except for the pivot one.
for(v=0; v<n; v++)
{
    if(v != iocol)
    {
        dum = A[v][iocol];
        A[v][iocol] = 0.0;

        for(u=0; u<n; u++)
        {
            A[v][u] -= A[iocol][u]*dum;
        }

        for(u=0; u<m; u++)
        {
            B[v][u] -= B[iocol][u]*dum;
        }
    }
}// end for i
// The end of the main loop over columns of the reduction.
```

```
// Realign the soln given the column interchanges. This is done by
// interchanging pairs of columns in the
// reverse order to that in which the the permutation was built.
for(u=(n-1); u>=0; u--)
{
    if(index_r[u] != index_c[u])
    {
        for(k=0; k<n; k++)
        {
            Swap(A[k] [index_r[u]] , A[k] [index_c[u] ]);
        }
    }
}
```

```
// MEMORY DELETE
delete [] index_c;
delete [] index_r;
delete [] ipiv;

return valid;
}
```