Sample.mod becomes undefined because the variable int_1, the actual dummy argument, is not a target.

```
```fortran
Sample.mod
implicit none
public
public :: Sub.a

integer, pointer, save :: data_ptr:

contains

subroutine Sub.a (i_targ)
integer, intent (in out), target :: i_targ:
...
data.ptr => i_targ

call Sub.b ()
call Sub.c ()
end subroutine Sub.a

subroutine Sub.b ()
! code that accesses data_ptr
end subroutine Sub.b

subroutine Sub.c ()
! code that accesses data_ptr
end subroutine Sub.c
end module Sample.mod
```
```

Here is code showing a call to Sub.a:

```
```fortran
...
use Sample.mod
implicit none
integer :: i
integer, parameter :: ARR.SIZE = 1000
...
integer :: int_1(ARR.SIZE)
int_1 = [(i, i=1, size(int_1))]
call Sub.a (i=1)
```
```

actual argument: target With respect to pointers associated with the actual argument and those associated with the dummy argument, the situation where both arguments possess the target attribute present the programmer with the most difficulties. Here are the possibilities:

+   dummy argument is a scalar or assumed-shape array

When a procedure is invoked, pointers associated with the target actual argument become associated with the target dummy argument. When control returns to the calling procedure, any pointers that become associated