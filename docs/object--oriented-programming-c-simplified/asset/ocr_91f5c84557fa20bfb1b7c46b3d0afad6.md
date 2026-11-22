EXPLANATION : For findings limits of integral data types we have predefined constants stored in the header file limits.h. In the program we have used these constants and displayed the range of integral data types. SHRT stand for short, UCHAR for unsigned char, SCHAR for signed char and so.

```
```cpp
/* PROG 2.12 FINDING RANGES OF FLOATING POINT DATA */
#include <iostream.h>
#include <float.h>

void main()
{
    cout << "<FLT_MIN : = < <FLT_MIN < endl;
    cout << "<FLT_MAX : = < <FLT_MAX < endl;
    cout << "<DBL_MIN : = < <DBL_MIN < endl;
    cout << "<DBL_MAX : = < <DBL_MAX < endl;
    cout << "<LDBL_MIN : = < <LDBL_MIN < endl;
    cout << "<LDBL_MAX : = < <LDBL_MAX < endl;
}
```
```

OUTPUT :
FLT_MIN :- 1.17549e-038
FLT_MAX :- 3.40282e+038
DBL_MIN :- 2.22507e-308
DBL_MAX :- 1.79769e+308
LDBL_MIN :- 2.22507e-308
LDBL_MAX :- 1.79769e+308

![](bbox=[0.265, 0.613, 0.735, 0.773])

Figure 2.21. Output screen of program 2.12.

EXPLANATION : For finding range of floating point data types we have pre defined constant stored in header file float.h. In windows double and long double are treated same.