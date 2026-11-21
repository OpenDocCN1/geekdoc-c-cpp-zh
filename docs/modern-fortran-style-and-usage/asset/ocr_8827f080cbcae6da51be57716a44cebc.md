```
integer , parameter :: UPPER_A = iachar ('A'), &
UPPER_Z = iachar ('Z')
integer , parameter :: DELTA_LOWER_UPPER = &
iachar ('a') - iachar ('A')

integer :: c
integer :: i

do , i=1 , len (string)
c = iachar (string(i:i))
if (c >= UPPER_A .and. c <= UPPER_Z) &
c = c + DELTA_LOWER_UPPER
return_string(i:i) = achar (c)
end do
end function to_lower
```

It should be noted that while most computers at the time of this writing use the ASCII character set, newer encodings, such as Unicode, are being developed. Fortran allows for non-default character kinds. As with numeric kinds, the support for non-default kinds varies from compiler to compiler.

```
character(kind=UNICODE_K, len=:), allocatable :: &
unicode_string
```