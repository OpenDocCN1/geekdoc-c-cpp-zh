```
{
     big = fabs(A[j][k]) ; // update big with the
     double-type abs value of A[j][k]
     irow = j ;
     icol = k ;
     }
 } // end for k
} // end for ipiv[j]
} // end for j
++/ ipiv[icol] ;
```

```
// Now the pivot element is found, rows need to be interchanged,
// if reqd. to put the pivot element on the diag.
// The cols are not physically interchanged, only relabelled:
// index_c[i] the col of the ith pivot element is the ith col
// that is reduced.
// irow is the row in which the pivot element was originally
// located.
// if index_r[i] != index_c[i] there is an implied column
// interchange.
// With this form of pivot management, the solutions x = A^-1.b
// which overwrite B, will end up in the correct order,
// and the inverse matrix will be out of column alignment.
```

```
if(irow != icol)
{
   for(u=0; u<n; u++)
   {
      Swap(A[irow][u] , A[icol][u]) ;
   }

   for(u=0; u<m; u++)
   {
      Swap(B[irow][u] , B[icol][u]) ;
   }
}
```

```
// Pivot element indexing
index_r[i] = irow;
index_c[i] = icol;
```

```
// Warn if there is a zero on the diag. implying a singular
// (non-invertible) matrix: was "if(A[icol][icol] == 0.0)"
if((A[icol][icol] > -eps) && (A[icol][icol] < eps))
{
   AfxMessageBox("\n GaussJordanEliminationFullPivoting() :
   Singular Matrix \n", MB_OK, 0) ;
   valid = -1 ; // operational error due to singular matrix
}
```

```
// Now the pivot row can be divided by the pivot element, located
// at irow and icol.
pivinv = 1.0/A[icol][icol] ;
A[icol][icol] = 1.0;
```