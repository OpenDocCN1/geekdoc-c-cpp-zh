by altering their value. You can ensure this will not occur by declaring all dummy arguments intent (in). Use a subroutine instead of a function if an argument needs to be modified. The standard mandates that you declare all dummy arguments of a pure function to be intent (in). Otherwise, a standard-conforming compiler will not compile it (see Section 6.6 and Rule 52). Here is an example of a routine written counter to this rule. It calls a function that returns a value in one of its arguments. Following it is code that calls the function:

```
module Calc_mod
implicit none
private
public :: Calc.result , CALL_FOO.1, CALL_FOO.2, &
CALL_FUNC.1, CALL_FUNC.2, TERMINATE

integer , parameter :: CALL_FOO.1 = 1, &
CALL_FOO.2 = -1, CALL_FUNC.1 = 1, &
CALL_FUNC.2 = -1, TERMINATE = 0

contains
function Calc_result (i_state , a) &
result (return_value)
integer , intent (in out) :: i_state
real , intent (in) :: a
real :: return_value
real :: old_a
real , parameter :: EPS = 5.0 * tiny (1.0)

old_a = a
if (i_state == CALL_FOO.1) then
return_value = Foo.1 (a)
else if (i_state == CALL_FOO.2) then
return_value = Foo.2 (a)
end if

if (abs (old_a - return_value) < eps) then
i_ret = TERMINATE
else if ( (return_value > 0.0 .and. old_a > 0.0) &
.or. (return_value < 0.0 .and. old_a < 0.0))
then
i_state = CALL_FUNC.2
else
i_state = CALL_FUNC.1
end if
end function Calc.result
end module Calc.mod
...
```