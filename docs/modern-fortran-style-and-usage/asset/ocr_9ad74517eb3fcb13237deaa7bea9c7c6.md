```
! Purpose: To test if a number is near 0.
use Kinds_mod
implicit none
real (DP), intent (in) :: test_number
real (DP), intent (in), optional :: epsilon
logical :: return_value
real (kind (epsilon) ) :: local_epsilon
local_epsilon = TINY_FACTOR * TINY_DP
if ( present (epsilon) ) then
if ( abs (epsilon) >= TINY(DP) &
& local_epsilon = abs (epsilon) )
end if
return_value = abs (test_number) < local_epsilon
end function Near0_dp
```

Another example of a situation where you trap a particular condition in your code is the use of a sentinel. Never use floating-point quantities as sentinel values. For example, when reading floating-point values from a file, you might think to signal the end of a set of data in the file by the number -999.999. You would then write a test like the following to exit the read operation. Use integer, character, or logical values for sentinel values.

```
integer , parameter :: NUMBER_PER_RECORD = 3
real , parameter :: STOP_SENTINEL = -999.999
... :: data_row (NUMBER_PER_RECORD)
do
read (UNIT.NUMBER, data.frmt) data_row
! BAD, Do not use floating-point numbers as a sentinel.
if ( any (data_row == STOP_SENTINEL) ) exit
! ... normal processing
end do
```

# 172. Write code that performs floating-point operations in a manner that reduces rounding errors.

Every time your program performs a floating-point calculation, and the result does not produce a floating-point exception, it is more than likely that the result will not represent the exact correct answer; it will be the nearest number representable for the particular type parameter being used. As a series of computations is performed, this error can accumulate and become significant; code should be written to maintain the error as small as possible.