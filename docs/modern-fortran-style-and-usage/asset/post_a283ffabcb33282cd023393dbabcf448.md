
```
program Intent_exp_imp
  use Mod.a_mod, only: Set_all_good_calls
  use Mod.b_mod, only: Get_probe_reading , Get_good_calls
  implicit none
  ! for demonstration , set a fixed number of calls
  integer, parameter :: NUMBER_OF_CALLS = 5
  integer :: i_tot_cnt
  real :: probe_reading

  call Get_probe_reading (probe_reading , .true.)
  do i_tot_cnt = 2, NUMBER_OF_CALLS
    call Get_probe_reading (probe_reading , .false.)
  end do
  ! *Cmt=2
  ! actual argument is undefinable
  call Set_all_good_calls (Get_good_calls () )
  write (*, "(2(A, I0))" "Good calls: ", &
    Get_good_calls () , " total calls: ", i_tot_cnt - 1)
end program Intent_exp_imp
```

A good compiler will spot these differences. As an example, version 5.3 of the Numerical Algorithm Group’s (NAG) compiler generates the following error message when the intent is explicitly specified:

```
Error: intent_exp_imp.f90, line 68: Argument Calls (no. 1)
of SET_ALL_GOOD_CALLS is INTENT(OUT) or INTENT(INOUT) but
is not a variable
```

When the intent is not explicitly specified, the compiler builds the program, without issuing any error messages, but it generates the following runtime error message when executed:

```
Runtime Error: intent_exp_imp.f90, line 18: Dummy argument
CALLS is associated with an expression – cannot assign Program
terminated by fatal error
```

Another point arises in the following instance, one connected to definable objects: When you enclose parentheses around a simple variable, constant value, or named constant, you are creating an expression; as such, it’s not definable. In its simplest form, you can place just a single variable inside parentheses. Here are two calls to a subroutine. In the first, the argument is a variable called int.arg; in the second, the argument is an expression.

```
call Sub.c ( int.arg )
...
call Sub.c ( ( int.arg ) )
```

The first call to Sub.c is correct. If the interface to procedure Sub.c is available, and the intent assigned to the dummy argument is intent (in out), a good compiler will flag the second call as an error, which it is according to the standard. If the interface does not specify an intent, the standard states the call to Sub.c is correct. However, if the procedure attempts to redefine the argument, an error at runtime is likely to occur.

Be aware that Fortran 2003, unlike Fortran 90 and Fortran 95, allows the intent attribute to be specified for dummy arguments that are pointers (see Rule 55). The intent refers to the association status of the pointer, not to its target. A final point on intent is that if the argument is a derived type with pointer components, the intent applies to the type object itself, not the targets of the pointers. That is, if, for example, intent (in) is used, the data area that the pointer is targeted at can be modified:

```
module Mytype.mod
implicit none
type mytype.t
   integer , pointer :: int_p(:)
   contains
   procedure :: Sub => Mytype_sub
end type mytype.t
contains
subroutine Mytype_sub (this)
   class (mytype.t), intent(in) :: this
   ! Legal assignment to pointer target , even though
   ! intent(in) was specified .
   this%int_p = 42
end subroutine Mytype_sub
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

## 51. In functions, specify the intent of all dummy arguments as intent (in).

The purpose of Fortran functions is to return a value based on the value of its arguments (if there are any). The function should not cause side effects by altering their value. You can ensure this will not occur by declaring all dummy arguments intent (in). Use a subroutine instead of a function if an argument needs to be modified. The standard mandates that you declare all dummy arguments of a pure function to be intent (in). Otherwise, a standard-conforming compiler will not compile it (see Section 6.6 and Rule 52). Here is an example of a routine written counter to this rule. It calls a function that returns a value in one of its arguments. Following it is code that calls the function:

```
module Calc_mod
implicit none
private
public :: Calc_result , CALL_FOO1, CALL_FOO2, &
CALL_FUNC1, CALL_FUNC2, TERMINATE

integer , parameter :: CALL_FOO1 = 1, &
CALL_FOO2 = -1, CALL_FUNC1 = 1, &
CALL_FUNC2 = -1, TERMINATE = 0

contains
function Calc_result (i_state , a) &
result (return_value)
integer , intent (in out) :: i_state
real , intent (in) :: a
real :: return_value
real :: old_a
real , parameter :: EPS = 5.0 * tiny (1.0)

old_a = a
if (i_state == CALL_FOO1) then
return_value = Foo1 (a)
else if (i_state == CALL_FOO2) then
return_value = Foo2 (a)
end if

if (abs (old_a - return_value) < EPS) then
i_state = TERMINATE
else if ( (return_value > 0.0 .and. old_a > 0.0) &
.or. (return_value < 0.0 .and. old_a < 0.0))
then
i_state = CALL_FUNC2
else
i_state = CALL_FUNC1
end if
end function Calc_result
end module Calc_mod
...
```

```
use Calc_mod, only : Calc_result, CALL_FOO1, &
                     CALL_FOO2, CALL_FUNC1, CALL_FUNC2

integer , parameter :: NO_OF_VALS = 10
real    :: new_val, x(NO_OF_VALS)
integer :: i_flag , j_iter

x = 0.0
each_val: do j_iter = 1, NO_OF_VALS
    new_val = 0.0
    i_flag = CALL_FOO1

    make_val: do
        new_val = Calc_result (x(j_iter) , i_flag)
        select case (i_flag)
        case (CALL_FUNC1)
            x(j_iter) = Func1 (new_val)
            i_flag = CALL_FOO1
        case (CALL_FUNC2)
            x(j_iter) = Func2 (new_val)
            i_flag = CALL_FOO2
        case default
            exit each_val
        end select
    end do make_val
end do each_val
```

This should not be done. Two possible methods can be used to change this: The first is to change the function Calc_result to a subroutine. Its interface and a call would then be:

```
subroutine Calc_result (i_state , a, new_a)
    integer , intent (in out) :: i_state
    real   , intent (in)      :: a
    real   , intent (out)     :: new_a
end subroutine Calc_result
...
call Calc_result (i_state , x(j_iter) , new_val)
```

If you wish to retain the use of a function call, which is very suited to use of forall and where statements and constructs, you can define a derived data type that contains both the returned value and the flag (see Rule 59):

```
type result_t
    real    :: new_a
    integer :: i_state
end type result_t
```

The interface to the procedure Calc_result and the code in the calling procedure would be:

```
function Calc_result (a) result (return_value)
  real, intent (in) :: a
  type (result_t) :: return_value
end function Calc_result
...
type (result_t) :: new_res
new_res = Calc_result (x(j_iter))
! branch based on the value returned in
! new_res%i_state
```

## 52. Whenever possible, write procedures that can be prefixed by the pure prefix.

The Fortran 95 standard introduced the pure prefix that can be attached to subprograms (see Reference [42]). The constraints attached to a pure subprogram ensure that the subprogram will not have side effects. They do this by requiring the intent of all function dummy arguments to be intent (in) (see Rule 51); by stipulating that a pure subprogram not make any assignments to any entities whose scope is not the subprogram itself (but could be accessed by it via host or use association, either directly or via arguments that are pointers or have pointer components); and by dictating that the subprogram not perform any external input/output operations or the stop operation. Furthermore, the standard also states that local variables shall not have the save attribute (see Rule 128). (Elemental procedures are a special case of pure procedures (see Rule 128).) Here is a pure function that calculates the distance between two points:

```
type point_t
  real :: x, y
end type point_t

pure function Calc_dist (pt1, pt2) &
  result (return_value)
  type (point_t), intent (in) :: pt1, pt2
  real (kind (pt1%x)) :: return_value

  return_value = sqrt ( (pt2%y - pt1%y) ** 2 + &
                        (pt2%x - pt1%x) ** 2 )
end function Calc_dist
```

Many compilers provide optimization switches that will optimize your code or permit it to run in parallel on multiple processors and processors that have multiple processing cores. The pure attribute assists the compiler in doing this. This is especially so in forall statements and constructs. In the following code snippet, knowledge that the function Calc_dist is pure will allow the compiler to distribute the assignments to multiple processors or processor cores.

```
integer, parameter :: NO_OF_POINTS = 20
type (point_t) :: pt_array(NO_OF_POINTS), base_point
real :: dists(NO_OF_POINTS)
```
