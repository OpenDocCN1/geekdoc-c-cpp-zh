
sanity checks for bad inputs. It then calls the private function Factorial_worker to apply the rules to solve the problem.

```
module Math_function_mod
implicit none
private
public :: Factorial
contains
function Factorial (n) result (res)
integer, intent(in) :: n
integer :: res
! Initial sanity check.
if (n <= 0) then
res = 0
return
else
res = Factorial_worker (n)
end if
end function Factorial
```

In the worker routine, a test is made to determine whether it is time to terminate the recursion and unwind the instances of it, or to apply the rule and call itself again.

```
recursive function Factorial_worker (n) result (res)
! Worker function implements the recursive
! algorithm
integer, intent(in) :: n
integer :: res
! Define the processing step for this case,
! also identify case that ends the recursion.
if (n == 1) then
res = 1
else
res = n * Factorial_worker (n-1)
end if
end function Factorial_worker
end module Math_function_mod
```

## 66. Use recursion to simplify locally scoped data.

Each invocation of a recursive procedure provides a fresh set of automatic data objects. This allows the processing step to be simplified because storage management can be automated to a great degree. Where code might have needed to declare and allocate arrays or perform other data management tasks, with recursion much of this work can be automatically performed as part of the procedure call mechanism.

One example is reading in a file with an unknown amount of data in it. The program described here uses recursion to create a linked list to hold the data.

```
type data_list_t
   character(len=:), allocatable :: data_string
   type (data_list_t), pointer :: next => null()
end type data_list_t
...
contains
subroutine Read_file_list (this, unit_num)
   type(data_list_t), intent(in out) :: this
   integer, intent(in) :: unit_num
   logical :: is_opened
   logical :: i_am_last
   inquire (unit_num, opened=is_opened)
   if (.not. is_opened) then
      this%next => null()
      return
   else
      call Read_worker (this, unit_num, i_am_last)
   end if
end subroutine Read_file_list
recursive subroutine Read_worker (this, unit_num, &
   i_am_last)
   type (data_list_t), intent (in out) :: this
   integer, intent (in) :: unit_num
   logical, intent (out) :: i_am_last
   integer, parameter :: MAX_DATA_LENGTH = 80
   integer :: alloc_stat, iorerr, i_one_pass
   character(MAX_DATA_LENGTH), save :: data_string
   ! (F2008 Alternative: use routine : block statement)
   routine: do i_one_pass = 1, 1
      i_am_last = false.
      read (unit_num, '(a)', iostat=iorerr) data_string
      if (iorerr /= 0) then
         i_am_last = true.
         exit routine
      else
         this%data_string = data_string
      end if
      allocate (data_list_t :: this%next, &
         stat=alloc_stat)
      if (alloc_stat /= 0) then
         i_am_last = true.
         exit routine
      end if
      call Read_worker (this%next, unit_num, i_am_last)
      if (i_am_last) then
         deallocate (this%next, stat=alloc_stat)
         this%next => null()
      end if
      ! (F2008 Alternative : end block routine statement)
   end do routine
end subroutine Read_worker
```

You do not need a separate copy for each instance of data_string: Once it is assigned to this%data_string, it is no longer needed. Only the copy current to a particular call in the chain of recursive calls is required, and this is accomplished by giving it the save attribute. Also, a flag is passed from the final instance of the procedure to the next previous invocation to allow deallocation of the node with no data attached to it. Note that the stat = option is used in all references to the allocate and deallocate statements. In the first two instances, the program performs an allocation problem as if the read statement had returned a nonzero reply in the iostat = option, thereby terminating the recursion. In the last case, the recursion has terminated; the stat = option is included, but not processed, so the program will not abnormally terminate if there is a problem with deallocation (see Rule 95).

## 67. Take advantage of tail recursion when possible.

As recursion depth increases, the memory used by the active instances can add up to a significant amount. Also, the procedure call mechanism is costlier in time than the branching in a simple do loop. Some compilers can recognize an optimization called “tail recursion,” which allows the generation of an iterative loop, rather than a recursive one.

A tail recursive procedure is one where the only call to itself is the final statement in the procedure. Since no local storage is being modified after the call, it is safe to compile the code as if it has a simple branch to the top of the routine. Each instance reuses the memory allocated by the very first instance.

Here is a tail recursive version of the factorial function. A second argument, current_product is added to keep track of the accumulated product:

```
recursive function Factorial_worker &
(n, current_product) result (ret_value)
integer, intent(in) :: n, current_product
integer :: ret_value
if (n == 1) then
    ret_value = 1
    return
end if
ret_value = Factorial_worker (n-1, n*current_product)
end function Factorial_worker
```

## 6.6 State, Side Effects, and Thread Safety

One of the characteristics of a procedure is whether or not it maintains visible internal "state." Given a set of inputs, does the procedure return the exact same results each time or can the results vary from call to call? A simple example of a stateless procedure is the intrinsic trigonometric function sin. It may be invoked many times with many different argument values. Yet the results will always be consistent and identical given identical input values.

A common example of a routine that maintains visible state is a pseudo-random number generator, such as the random_number intrinsic subroutine. Every time the routine returns a value, it updates its internal state so that the next call will return a different value.

## 68. Write code that avoids side effects.

Side effects may occur when a procedure modifies global variables, such as those at module scope (or in common blocks in older code), when variables have the save attribute, and, in the case of functions, when a function modifies its arguments.

Consider the first line of the following code, where multiple function calls and usages of an actual argument exist within single expression. There are no parenthesis being used to control the order of evaluation, and Fortran does not prescribe strict left to right evaluation of the expression. The order of operations are limited to operator precedence; for example, the multiplications will be performed before the additions. It is known that the function is visibly stateless (for example, pure) and that it has no other side effects, a compiler might optimize this code to either of these two statements that follow it:

```
return_value = My_func (arg) * My_func (arg) + arg + 2
! two possible optimizations:
return_value = (My_func (arg) ** 2) + (arg + 2)
return_value = (arg + 2) + (My_func (arg) ** 2)
```

Semantically, the compiler generates only a single call to the function. And because it knows that arg is not changed by the call, the program can compute arg + 2 before or after the call. Optimizations such as this are often performed as a result of inlining, which eliminates the call altogether, and subsequent common subexpression elimination optimization.

According to the Fortran standard, if an actual argument in a call to a function is modified by the function and it is also used elsewhere within the same expression, the result is undefined. This would be the case if function My_func alters the value of the dummy argument corresponding to the actual argument arg. Therefore, it is an error to write such code.

The use of procedures possessing the pure attribute is a good way to ensure there will be no side effects. Pure procedures are written with a specific set of restrictions that guarantee this (see Rule 52).

## 69. Separate initialization from computation to maintain computational purity.

Some procedures require initialization and need to keep track of whether they have been initialized or not. For example, the procedure may need to read in some data from a file and populate a lookup table. It only needs to be done once, after which the data is available for the remainder of the run. However, this is enough to render a procedure as not pure. Such is the case in the following code, where the save attribute precludes assigning the function the pure attribute.

```
module Trig_function_mod
implicit none
private
public :: Trig_compute
contains
...
function Trig_compute (arg) result (ret_values)
real, intent(in) :: arg(:)
real :: ret_values(size(arg))
...
real, allocatable, save :: data_table(:)
logical :: initialized = .false.
if (.not. initialized) then
! Initialize data_table here
initialized = .true.
end if
! Calculate function here
end function Trig_compute
...
end module Trig_function_mod
```

To avoid this problem, you can either use a separate initialization call, combined with a module-scope state variable; or you can carry the state in a derived-type object.

The first technique, using a separate call for initialization, is made possible by the fact that pure procedures are allowed to access module-scope data; they
