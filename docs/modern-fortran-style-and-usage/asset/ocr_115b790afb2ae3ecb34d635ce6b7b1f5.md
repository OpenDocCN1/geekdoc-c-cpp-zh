```
print *, 'pid is:', getpid ()
end program Pid_printer
```

# Mapping External Names – Invoking Fortran from C

In a similar manner, Fortran code is made interoperable with C. Here is a subroutine, Fortran.FFT, that is called by C, the prototype that needs to be provided to the C program, and the C program itself:

# Listing 14.2: Subroutine Fortran.FFT

```
subroutine Fortran.FFT ( data_array , array_size , &
                             direction ) bind ( C, name='Fortran.FFT ' )
   use iso_c_binding , only : C_DOUBLE_COMPLEX, C_INT, &
                                  C_CHAR
   implicit none
   ! assumed size array (0:*) whose lower bound is 0
   ! must be used with C.
   complex (kind=C_DOUBLE_COMPLEX), intent (in out), :: &
      data_array (0:*)
   integer (kind=C_INT), intent (in) :: array_size
   character (kind=C_CHAR), intent (in) :: direction
   ! ... compute FFT
   print *, "first element: ", data_array(1)
end subroutine Fortran.FFT
```

```
#if !defined (FORTRAN_FFT_H)
#define FORTRAN_FFT_H

void Fortran.FFT ( double _Complex *data_array ,
                       int *array_size , char *direction);

#endif
```

```
#include "Fortran.FFT.h"
#include <complex.h>

#define N 1024

int main () {
   double _Complex my_data[N];
   integer array_size = N;
   char forward = 'f';
```