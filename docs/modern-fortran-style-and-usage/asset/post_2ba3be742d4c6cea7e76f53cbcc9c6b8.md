
```
end do one_pass
end subroutine Deallocate_ptr
subroutine Nullify_ptr (ptrn_to_targ)
   integer (kind=kind (glob_targ)), intent (in out), &
      pointer :: ptrn_to_targ (:)
   nullify (ptrn_to_targ)
   i_ref_cnt = i_ref_cnt - 1
end subroutine Nullify_ptr
function Pnt_at_glob_targ () result (ptrn_to_targ)
   integer (kind=kind (glob_targ)), pointer :: &
      ptrn_to_targ (:)
   i_ref_cnt = i_ref_cnt + 1
   ptrn_to_targ => glob_targ
end function Pnt_at_glob_targ
end module Global_target_mod
```

## 90. Use procedure pointers to invoke different subprograms possessing identical interfaces.

Beginning with Fortran 2003, programmers can use procedure pointers. You use them to choose between two or more subprograms that have identical interfaces. In this rule, we discuss general procedure pointers and reserve that for derived-type procedure pointer components to Rule 144.

The language has long possessed a restrictive and unchecked method for accomplishing this task: You could pass the name of subprogram as an actual argument and then invoke the dummy argument in the called procedure. In the following snippet of code, written in FORTRAN 77 style, SUB1 and SUB2 are two different subroutines with the same interface, a single REAL dummy argument. The name of the subroutine passed as an argument to subroutine CALPRC depends of the value of an integer variable ICALL. Subroutine CALPRC invokes the subroutine whose name was passed to it in dummy argument SUBARG.

```
SUBROUTINE TOPPRC (ICALL)
   IMPLICIT NONE
   INTEGER ICALL
   EXTERNAL SUB1, SUB2
   IF (ICALL .LT. 0) THEN
      CALL CALPRC (SUB1)
   ELSE
      CALL CALPRC (SUB2)
   ENDIF
END
```

```
SUBROUTINE CALPRC (SUBARG)
    IMPLICIT NONE
    EXTERNAL SUBARG

    REAL A
    ...
    CALL SUBARG(A)
    ...
END
```

In the following code, procedure pointers are used to choose between two possible versions of a subprogram based on the value of a state variable debug_on. The standard permits the use of optional arguments in the interface; hence, the calls can be different even though the interfaces must be identical, and this is demonstrated.

### Listing 7.3: Program Proc_point_test

```
module Calc_mod
implicit none
private
public :: Calc_debug , Calc_normal , Calc_proc

! set up an interface to be used by the procedure
! statement that declares the procedure pointers.
interface
    function Calc_proc (real_arg , opt_format) &
        result (ret_val)
        real , intent (in) :: real_arg
        character (*) , intent (in) , optional :: opt_format
        real :: ret_val
    end function Calc_proc
end interface

contains

! two functions whose interfaces conform to the
! interface to Calc_proc.
function Calc_debug (arg1 , opt_format) &
    result (ret_val)
    real , intent (in) :: arg1
    character (*) , intent (in) , optional :: opt_format
    real :: ret_val
    ret_val = 0.0
    print * , "with debug"
    ...
end function Calc_debug
```

```
function Calc_normal (arg1, opt_format) &
result (ret_val)
real, intent (in) :: arg1

! not used, but must be present.
character (*), intent (in), optional :: opt_format
real :: ret_val
ret_val = 0.0
print *, "normal"
...
end function Calc_normal
end module Calc_mod
```

```
program Proc_point_test
use Calc_mod, only : Calc_debug, Calc_normal, &
Calc_proc
implicit none

! declare procedure pointer that points to
! procedures whose interface conforms to the
! interface of Calc_proc.
procedure (Calc_proc), pointer :: &
calc_func_ptr => null ()
real :: func_value = 0.0, real_arg = 0.0
integer :: i_two_pass
logical :: debug_on = .false.

do i_two_pass = 1, 2
if (debug_on) then
calc_func_ptr => Calc_debug
else
calc_func_ptr => Calc_normal
end if
select case (i_two_pass)
case (1)
func_value = calc_func_ptr (real_arg)
debug_on = .not. debug_on
case (2)
func_value = calc_func_ptr (real_arg, "(G15.8)")
end select
end do
end program Proc_point_test
```

The program output is:

normal
with debug

## 7.3 Dynamic Data Attributes

### 91. Where possible and appropriate, use the intrinsic function kind in conjunction with the intrinsic conversion functions int , real , and cmplx when converting types.

Several situations exist where it may be useful to use the kind intrinsic function in conjunction with intrinsic functions such as int , real , and cmplx . This can help clarify potential portability, scalability, or accuracy problems inherent in the default type conversion rules.

In arithmetic expressions involving mixed data types, the basic rule is that less precise types, meaning those with less precision or those requiring fewer storage units, are converted to the more precise type; they are “promoted.” The following code assumes that both the default integer kind and default real kind occupy four bytes of memory. The code defines two named constants using the intrinsic functions selected_int_kind and selected_real_kind . The integer kind corresponds to a single-byte integer; the real kind to double precision, requiring eight bytes of storage. The declaration of four variables, two integers, and two reals follow.

```
! establish named constants for two non-default integers
! and one non-default real.

integer , parameter :: BYTE_1INT = selected_int_kind (2)
integer , parameter :: D_PREC = &
selected_real_kind (15, 307)

real :: x_def_real
real (D_PREC) :: y_doub
integer :: i_def_int
integer (BYTE_1INT) :: j_byte_int
```

The next section of code presents four mixed arithmetic expressions, with comments describing the promotions.

```
! Promote i_def_int to default real
x_def_real + i_def_int

! Promote j_byte_int to default integer
j_byte_int * i_def_int

! Two expressions, each in parentheses,
! Promote result of the second to default real.
(x_def_real + i_def_int) * (i_def_int - j_byte_int)

! Promote result from default real to D_PREC.
y_doub = x_def_real + i_def_int
```

When kind type parameters were introduced in Fortran 90, an optional kind argument was introduced to the intrinsic functions that convert data types. It is possible to think of the conversions the program is performing in the previous expressions as implicit use of these conversion functions. Using them, the last expression would be:

```
y_doub = real (x_def_real +
&    real (i_def_int , kind=kind (x_def_real) ), &
&    kind=kind (y_doub))
```

You can override the default conversion behavior by using these conversion functions; when you do, use the kind function. Here, for example, the requirement is to add the truncated value of a real number to whole number m_int.

```
! No change required if kind of m_int is changed.
i_def_int = m_int + int (x_def_real , kind (m_int) )
```

There exists one type of conversion where you do not use the kind function. You may need to convert the type or the kind of an actual subprogram argument. In the following two lines, the real kinds WORK_PREC and SING_PREC are not the same:

```
real (WORK_PREC) :: temperature
...
call Sub_1 ( real (temperature , kind=SING_PREC ) )
```

Another opportunity for using the kind function occurs in the case construct. Here is an example where the execution branches based on the type of line being processed.

```
subroutine Process_line (this)
...
type (line_t), intent (in) :: this
...
select case (this%line_type)
case (SOLID)
...
case (DASHED)
...
case default
...
end select
...
end subroutine Process_line
```

Here, line_type is an integer component of type line_t, and SOLID and DASHED are named constants. The standard requires that all the case-selector entities, such as SOLID, be of the same type and kind as the case-expression, this%line_type. To ensure this, the case construct may be written:

```
select case (this%line_type , kind=kind (SOLID))
   case (int (SOLID))
   ...
   case (int (DASHED))
   ...
   case default
end select
```

which allows for subsequent changes in the kind of the component line_type without requiring modification to the statements of the construct.

There are several situations where explicitly using the conversion functions, even though they are not required, are worthwhile because they mark potential problem spots.

The first occurs when the program converts from a higher precision number to a lower precision one, that is, the data is “narrowed.” With floating-point numbers, the danger is, at best, a loss of precision; at worst, the generation of a floating-point overflow exception. Using the variables x_def_real and y_doub that were declared in the previous code, the following code will generate such an exception (see Section 13.3):

```
real (D_PREC), parameter :: HUGE_DP = huge &
   (1.0_D_PREC)
y_doub = HUGE_DP
x_def_real = y_doub
```

It is best to signal to the reader that the program is executing a mixed-precision operation requiring converting a floating-point number, with the danger of raising an exception or losing precision, and to explicitly use the conversion function with the kind argument.

```
x_def_real = real (y_doub , kind (x_def_real) )
```

A more egregious problem can occur when converting integer values. Using the variable j_byte_int that uses one byte of storage, the following code will not work, meaning the expected assignment will not be correct because the number on the right-hand side is too large to be expressed by a single-byte integer.

```
i_def_int = 20000
...
j_byte_int = i_def_int
```

Making the problem worse, Fortran is silent with integers; no warning will be issued or exception raised, but the number will not be correct. To point out the potential problem, write this using the conversion function using the kind argument.

```
j_byte_int = int (i_def_int , kind (j_byte_int) )
```
