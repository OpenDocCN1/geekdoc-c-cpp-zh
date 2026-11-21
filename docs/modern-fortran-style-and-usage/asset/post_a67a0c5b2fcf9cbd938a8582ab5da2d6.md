
The second situation where the use of the conversion function with the optional kind argument clarifies the code is with all the intrinsic functions that return information about the size of an array or an index to an array element as a default integer. These functions include size, ubound, maxloc, and so on. If the size of the array exceeds the value that can be stored in a default integer, use of these functions can result in an incorrect value being returned. This is especially the case with large multi-dimensional arrays. So, if the size of the following array my_array exceeds the largest number that can be stored in a default integer, the first line of the following code produces an incorrect result; the second line at least points out the potential problem.

```
i_def.int = size ( my_array )
i_def.int = int ( size ( my_array ), kind ( i_def.int ) )
```

The final situation involves the numeric intrinsic functions real, which converts numbers to a real type, and cmplx, which converts one or two real numbers to a complex one. The problem here is that these functions always return a number of default kind, regardless of the kinds of the input arguments. This can result in a silent loss of precision or a floating-point exception. To override this behavior, you must specify the kind of the result as shown in the second assignment in the following code:

```
! WORK_PREC is not default real.
integer, parameter :: WORK_PREC = &
selected_real_kind (14, 300)
complex (kind=WORK_PREC) :: c_complex
real (kind=WORK_PREC) :: x, y
...
c_complex = cmplx (x, y)
...
c_complex = cmplx (x, y, kind=WORK_PREC)
```

### 92. Use the Fortran intrinsic functions lbound and ubound to determine both the lower and upper limits of iterations performed using the do construct and both the lower and upper limits of array assignments accomplished using the forall and where statements and the forall and where constructs.

If this rule is followed, changes to both the dimensions and the bounds of arrays require only minor modifications to the code. It also helps avoid inadvertently referencing out-of-bound array elements and makes the loop more self-contained. In cases where the lower bound is known to be 1, the size intrinsic function may also be used for the upper bound.

In the first example next, a loop is performed over a three-dimensional array of volume elements, one of whose components (not all are shown) is the fluid flow velocity vector at the center of the element. The program calls a function that computes the Reynold's number of an element, and the section then is highlighted if its value exceeds a certain limit. The second example shows an assignment that employs a `forall` statement:

```
type, public :: vo_element_t
  real :: velocity(3)
  ...
    other components
contains
  procedure :: Comp_rey_no
  procedure :: Highlight_section
end type vo_element_t

integer :: jstrm, jxstrm, jdepth

! loop surface to bottom, left bank to right bank,
! upstream to downstream
do jdepth = lbound(vols, dim=3), ubound(vols, dim=3)
  do jxstrm = lbound(vols, dim=2), ubound(vols, dim=2)
    do jstrm = lbound(vols, dim=1), ubound(vols, dim=1)
      if (vols(jstrm, jxstrm, jdepth)%Comp_rey_no() &
        >= turb_lim) call vols(jstrm, jxstrm, &
        jdepth)%Highlight_section()
    end do
  end do
end do

forall (i = lbound(amps, dim=1): ubound(amps, dim=1), &
  j = lbound(amps, dim=2): ubound(amps, dim=2), &
  amps(i, j) /= 0.0) &
  y(i, j) = 1.0 / amps(i, j)
```

### 93. Use the intrinsic functions shape and reshape when initializing arrays of rank 2 or larger.

The following example illustrates assigning a 2-by-2 array from a vector:

```
real :: bounds(2, 2)
bounds = reshape ([10.0, -10.0, 20.0, -20.0], &
  shape (bounds))
```

### 94. When specifying the kind of both subprogram dummy arguments and function results, take advantage of the fact that Fortran knows the kind of a data type.

The `kind` function permits you to determine the kind of data types. You can exploit this when declaring the kinds of dummy arguments and function results. This is especially useful when writing accessor subprograms that set and retrieve the values of components. You do not need to make any modification to the following two subprograms if you need to change the kind of the real_a to a real number with a different precision.

```
module Mod_a
  implicit none
  private
  type, public :: typea_t
    real (selected_real_kind (15, 307)), private :: &
      real_a
  contains
    procedure :: Get_real_a
    procedure :: Set_real_a
  end type typea_t
  contains
  function Get_real_a (this, result (return_value))
    class (typea_t), intent (in) :: this
    real (kind (this%real_a)) :: return_value
    return_value = this%real_a
  end function Get_real_a
  subroutine Set_real_a (this, set_value)
    class (typea_t), intent (in out) :: this
    real (kind (this%real_a)), intent (in) :: set_value
    this%real_a = set_value
  end subroutine Set_real_a
end module Mod_a
```

## 7.4 Control Flow

### 95. Always include the stat = option in all allocate and deallocate statements; always check its value.

The standard specifies that a program will stop if it encounters a problem allocating memory for a pointer or an allocatable data entity using the allocate statement, or deallocating memory using the deallocate statement if the stat = option is not included in the statements. From the point of view of the user, this is the same as the program crashing. Use the stat = option to fail gracefully. Starting with Fortran 2003, you can also use the errmsg = option with both of these statements to obtain an explanatory message when an error occurs.

```
use iso_fortran_env, only : ERROR_UNIT
integer, parameter :: ERR_MSG_LEN = 200
character(*), parameter :: PROC_NAME = "Calc_temp: "
integer, allocatable :: int_ary(:)
character (ERR_MSG_LEN) :: alloc_err_msg
integer :: alloc_stat, ary_size
...
ary_size = 10
if (.not. allocated(int_ary)) then
   allocate (integer :: int_ary(ary_size), &
   stat=alloc_stat, errmsg=alloc_err_msg)
if (alloc_stat /= 0) then
   write (ERROR_UNIT, "(A)") PROC_NAME // &
   trim (alloc_err_msg)
   ... code handling the failed allocation
end if
end if
```

Handling error situations and returning control back to the caller with an indication of the error status also assists when writing unit tests, so that both normal and erroneous situations can be tested.

### 96. Check the status of allocatable entities using the allocated intrinsic function before allocating or deallocating them.

It is an error to allocate an allocatable entity that is already allocated or to deallocate an entity that is not allocated. Use of the allocated function permits you to avoid this error by testing the allocation status of the variable (see also Rules 79, 80, and 95).

```
integer, allocatable :: flow_grid(:, :)
integer :: alloc_stat
...
if (allocated(flow_grid)) then
   deallocate(flow_grid, stat=alloc_stat)
...
end if
```

### 97. Write all loops that index arrays of rank 2 or greater such that the innermost (first) rank varies first, then the next most inner loop, and so on.

To perform calculations, data is transferred between a computer's main memory and its central processing unit (CPU). The speed the processor works is far faster than the data transfer rate between memory and the CPU, by as much as two orders of magnitude or more. To mitigate this problem, cache memory units are placed in the data pipeline between the CPU and main memory. The data transfer rate between them and the CPU is faster than from main memory; if data can be kept in cache memory, the overall computing speed increases. One way to achieve this is to transfer data that is contiguous, meaning data that occupies consecutive memory addresses (see Rule 98). Fortran stores arrays in memory such that the first subscript runs through all its possible values, then the second, the third, and so on. This is the
