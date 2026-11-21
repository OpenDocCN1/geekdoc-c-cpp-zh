associated with the target of the actual pointer argument if it has one. If the dummy pointer becomes associated with a different target during execution, the actual target will be associated with it when control is returned to the invoking routine. Care must be taken, however, if the dummy argument is associated with a local target that ceases to exist on exit. In that case, the actual argument is undefined when execution returns to the calling routine.

The following program demonstrates how this works. It contains a module with a subroutine that has two pointer arguments with intent (in out). In it, one of the arguments, i_arg.a, is associated with a module variable that has the save attribute. Argument int_arg.b, the second dummy argument, is associated with a variable local to the subroutine that does not have this attribute. The code in the main program that follows shows a call to subroutine Point_arg. Comments embedded in the code point out the program behavior.

# Listing 6.3: Program Point_intent.in_out

```
module Proc.mod
implicit none
private
public :: Point_arg

integer , target , save :: module_saved.int
contains
subroutine Point_arg ( i_arg.a , int_arg.b )
integer , intent ( in out ), pointer :: i_arg.a
integer , intent ( in out ), pointer :: int_arg.b

integer , target :: local_non_saved.int

module_saved.int = 50
local_non_saved.int = 60
i_arg.a => module_saved.int
int_arg.b => local_non_saved.int
end subroutine Point_arg
end module Proc.mod

program Point_intent.in_out
use Proc.mod, only : Point_arg
implicit none

integer , target :: int_a , int_b
integer , pointer :: int_point.a , int_point.b

int.a = 5
int.b = 8
```