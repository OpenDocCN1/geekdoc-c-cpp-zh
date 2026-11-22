```
SUB Gauss (a, b, n, x, tol, er)
DIMENSION s(n)
er = 0
DOFOR i = 1, n
  s(i) = ABS(a(i,i))
  DOFOR j = 2, n
    IF ABS(a(i,j)) > s(i) THEN s(i) = ABS(a(i,j))
  END DO
END DO
CALL Eliminate(a, s, n, b, tol, er)
IF er = -1 THEN
  CALL Substitute(a, n, b, x)
END IF
END Gauss
```

```
SUB Pivot (a, b, s, n, k)
  p = k
  big = ABS(a(k,k)/s(k))
  DOFOR ii = k + 1, n
    dummy = ABS(a(ii,k)/s(ii))
    IF dummy > big THEN
      big = dummy
      p = ii
    END IF
  END DO
  IF p <> k THEN
    DOFOR jj = k, n
      dummy = a(k,jj)
      a(k,jj) = a(p,jj)
      a(p,jj) = dummy
    END DO
    dummy = b_p
    b_p = b_k
    b_k = dummy
    dummy = s_p
    s_p = s_k
    s_k = dummy
  END IF
END pivot
```

```
SUB Eliminate (a, s, n, b, tol, er)
  DOFOR k = 1, n - 1
    CALL Pivot (a, b, s, n, k)
    IF ABS (a(k,k)/s(k)) < tol THEN
      er = -1
      EXIT DO
    END IF
    DOFOR i = k + 1, n
      factor = a(i,k)/a(k,k)
      DOFOR j = k + 1, n
        a(i,j) = a(i,j) - factor*a(k,j)
      END DO
      b(i) = b(i) - factor * b_k
    END DO
  END DO
  IF ABS(a(n,n)/s(n)) < tol THEN er = -1
END Eliminate
```

```
SUB Substitute (a, n, b, x)
  x_n = b_n/a_n,n
  DOFOR i = n - 1, 1, -1
    sum = 0
    DOFOR j = i + 1, n
      sum = sum + a(i,j) * x_j
    END DO
    x_i = (b_i - sum) / a_n,n
  END DO
END Substitute
```

**FIGURE 9.6**
Pseudocode to implement Gauss elimination with partial pivoting.