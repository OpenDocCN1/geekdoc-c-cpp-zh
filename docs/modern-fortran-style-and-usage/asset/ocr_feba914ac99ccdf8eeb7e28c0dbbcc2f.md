```
! use:
bits = transfer (real_value , mold=bits)
```

As a further aid to avoid these problems, Fortran 2008 has many additional versions of the intrinsic functions. They still only accept integers, so transfer is still needed to perform bitwise moves between the various data types.