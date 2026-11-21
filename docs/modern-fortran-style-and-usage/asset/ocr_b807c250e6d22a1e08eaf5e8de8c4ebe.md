# Transformational Intrinsic Procedures

The transformational intrinsic functions either process their input arrays in a nonelemental fashion, or create a result where the shape may differ from the input array. We have previously discussed reasons why column-wise access of array elements is faster than row-wise access (see Rule 97). The compiler is generally given the responsibility to arrange the data motion in an optimal fashion.

The cshift and eoshift intrinsic functions shift data through their neighbors in either a circular, or an “end off” manner. On distributed memory SIMD memory machines of the past, these intrinsic functions directly mapped into communications instructions between the nodes in order to place the array elements into more optimal locations. The following example moves a two-dimensional array section to the origin of the matrix. It uses eoshift so that the data motion can be clearly seen:

# Listing 12.1: Program Shift.demo

```
program Shift.demo
implicit none

integer :: a(4, 4) = reshape ( source = [ &
11, 12, 13, 14, &
21, 22, 23, 24, &
31, 32, 33, 34, &
41, 42, 43, 44 &
], shape = shape ( a), order = [2, 1])

call Print_matrix (a, 'initial configuration')

a = eoshift (array=a, shift=2, dim=1)
call Print_matrix (a, 'after dimension 1 shift ')

a = eoshift (array = a, shift = 2, dim=2)
call Print_matrix (a, 'after dimension 2 shift ')

contains
subroutine Print_matrix (matrix, text)
integer, intent(in) :: matrix(:,:)
character(*), intent(in) :: text

integer :: i
logical :: first_time = .true.

if (.not. first_time) &
print *
first_time = .false.
```