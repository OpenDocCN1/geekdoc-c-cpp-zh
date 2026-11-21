```
if (associated (loc_non_saved_ptr) then
  print *, "loc_non_saved_ptr is ", &
  loc_non_saved_ptr
else
  print *, "loc_non_saved_ptr is not associated"
end if
```

```
! this reference to associated will cause a
! problem in the first call to Target.arg
! because it is not initialized in its
! declaration.
```

```
! variable non_saved.int_ptr does not possess
! the save attribute, but it is a module
! variable.
! Subsequent calls to associated will cause
! a problem if it becomes undefined, by,
! for example, going out of scope, or if
! the actual argument in the most recent
! call did not possess the target
! attribute.
```

```
if (associated (non_saved.int_ptr) then
  print *, "non_saved.int_ptr is ", loc_saved_ptr
else
  print *, "non_saved.int_ptr is not associated"
end if
```

```
saved.int_ptr => i_targ
non_saved.int_ptr => i_targ

i_targ = 98

loc_saved_ptr => i_targ
loc_non_saved_ptr => i_targ
end subroutine Target_arg
end module Proc_mod
```

57. Consistently place subprogram arguments in the following order: the pass argument, intent (in out) arguments, intent (in) arguments, intent (out) arguments, optional arguments.
By default, the first argument of both procedure pointer components and type-bound procedures is an object of a class. The actual argument passed must be one of the types of the class, either the base type or one extended from it (see Rule 149). It makes sense, therefore, that such an argument be made the first one whenever possible (see Rule 152). Here is part of a module for a structural beam: