standard. If the interface does not specify an intent, the standard states the call to Sub.c is correct. However, if the procedure attempts to redefine the argument, an error at runtime is likely to occur.

Be aware that Fortran 2003, unlike Fortran 90 and Fortran 95, allows the intent attribute to be specified for dummy arguments that are pointers (see Rule 55). The intent refers to the association status of the pointer, not to its target. A final point on intent is that if the argument is a derived type with pointer components, the intent applies to the type object itself, not the targets of the pointers. That is, if, for example, intent (in) is used, the data area that the pointer is targeted at can be modified:

```
module Mytype.mod
implicit none
type mytype.t
   integer , pointer :: int_p ()
   contains
   procedure :: Sub => Mytype.sub
end type mytype.t
contains
subroutine Mytype.sub (this)
   class (mytype.t), intent(in) :: this
   ! Legal assignment to pointer target , even though
   ! intent(in) was specified .
   this%int_p = 42
end subroutine Mytype.sub
end module Mytype.mod
```

```
program Mytype
   use Mytype.mod
   implicit none
type(mytype.t) :: my_mytype
integer :: a_stat
allocate (integer :: my_mytype%int_p (100) , &
   stat=a_stat)
call my_mytype%Sub ()
end program Mytype
```

Even though not required, in a case such as the previous example, it is better to state intent (in out) to indicate to the reader that modification of data is taking place.

# 51. In functions, specify the intent of all dummy arguments as intent (in).

The purpose of Fortran functions is to return a value based on the value of its arguments (if there are any). The function should not cause side effects