```
integer :: i

forall (i = 1: ubound (pt.array , dim(1)) &
dists(i) = Calc.dist (base.point , pt.array(i)))
```

In Fortran 2008, pure subprograms become especially useful in the **do concurrent** construct. Designed for parallel processing, this construct is similar to **forall** : It specifically permits the program to execute a loop in any order, but adds the restriction, among others, that all procedure references within the construct be to pure procedures (see Reference [43] and Rule 168).

The Fortran 2008 standard introduces impure subprograms, relaxing the restriction that they be pure. In subprograms so defined, input and output is permitted. You use the keyword **impure** in the subprogram specification.

# 53. Use caution when specifying derived-type dummy arguments with the intent (out) attribute.

If derived-type components are initialized in the type definition, and a dummy argument of that type is specified to have the **intent (out)** attribute, the non-pointer components of the derived type are initialized upon entry to the procedure. Conversely, the components of dummy arguments with the **intent (out)** attribute are not initialized if no such initialization is specified in the component definition; they become undefined on entry to the procedure. If care is not taken, both of these situations can cause problems.

Here, in very abbreviated form, are two modules and a main program that make up part of an investment portfolio program:

# Listing 6.2: Program Intent_out_test

```
module Equity.mod
implicit none
private
public :: Calculate , Get_active , Get_quote , Print
type , public :: equity_t
! active: indicate if stock is volatile .
logical :: active = .false .
real :: current_price = 1.0
integer :: no_of_shares = 0
end type equity_t
interface Calculate
module procedure Calc_equity
end interface Calculate
```