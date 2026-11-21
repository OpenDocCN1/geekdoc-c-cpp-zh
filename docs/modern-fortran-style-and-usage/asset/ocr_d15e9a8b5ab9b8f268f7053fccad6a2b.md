they may be efficient in terms of storage for applications that have large logical arrays.

# 170. Based on application numerical requirements, and using Fortran intrinsic functions such as selected.int_kind and selected.real.kind , establish a set of integer named constants that correspond to the kind type parameters needed. Place them all in a single module, and use these constants in the definition of program data objects.

Every application has its particular requirements for both the accuracy and the range of magnitude of floating-point numbers. It will also possess requirements for the range of magnitude of integer values. You should use these requirements to specify the particular real and integer kinds used to define program data objects.

Beginning with Fortran 90, the language has provided the programmer with intrinsic functions that return the kind type parameter value that corresponds to a required range for integers and a required range and precision for reals. The values returned by these functions can be used to set the value of integer named constants, and these constants, in turn, can be used in the declaration of program data objects.

You should use the Fortran intrinsic functions selected.real.kind and selected.int.kind to define named constants for use in your program as kind type parameters. Then place them in one module. The Fortran processor will use the kind with the least precision and the smallest range that satisfies the requested values.

For example, suppose the required floating-point accuracy is 15 decimal digits of accuracy and a range between 10⁻³⁰⁸ to 10³⁰⁸ . This is commonly double precision accuracy. Additionally, say that is a requirement for a set of integers whose range varies between 0 and 64,000, that is, a value up to 10⁵ . Furthermore, there is also a requirement for integers whose values can range from −10² to 10² . The program will also have an array numbering fewer than 100 elements.

```
module App_kinds_mod
implicit none

integer , parameter :: WORKING.PREC = &
                         selected_real_kind (15 , 307)
integer , parameter :: COLOR.INT  = selected_int_kind (5)
integer , parameter :: PIXEL_INT  = selected_int_kind (9)
integer , parameter :: INT_100    = selected_int_kind (2)
end module App_kinds_mod
```

Here these constants are used to define program data objects: