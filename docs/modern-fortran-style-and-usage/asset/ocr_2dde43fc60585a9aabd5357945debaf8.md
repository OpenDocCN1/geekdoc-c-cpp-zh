```
for (int i=0; i<N; i++)
    my_data[i] = (float) i + I * (float) i /100.f;

Fortran_FFT (my_data, &array_size, &forward);
}
```

The output for this program is:

```
first element: (0.00000000000000,0.00000000000000)
```

**Mapping Pointers** Fortran pointers, which are data types, are mapped to C pointers, which are addresses, by first declaring the C pointer in the Fortran code to be of derived type C_PTR, which is defined in iso_c_binding. The pointers are then converted by calls to pointer conversion procedures, also defined in iso_c_binding. The C and Fortran code that follows shows an example:

```
#include <stdlib.h>
#include <c_allocate.h>
{
int *ptr, i;
ptr = (int *)malloc(n*sizeof(int));
for (i=0; i<n; i++)
    ptr[i] = i;
printf("c_allocate: n = %d\n", n);
return ptr;
}
```

# Listing 14.3: Program c_f_pointer.test

```
program c_f_pointer.test
use, intrinsic :: iso_c_binding, &
    only : c_f_pointer, C_INT, C_PTR
implicit none

interface
    function c_allocate(n) bind(C, name="c_allocate")
        import :: C_PTR, C_INT
        implicit none
        type(C_PTR) :: c_allocate
        integer(C_INT), value :: n
    end function c_allocate
end interface

integer , parameter :: ROWS=16, COLS=24
integer(C_INT), pointer , contiguous :: fort_ptr(:,:)
```