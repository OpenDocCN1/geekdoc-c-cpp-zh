```
private
```

```
public :: Target.arg
```

```
! saved_int_ptr has the save attribute because
! it is initialized in its declaration;
! non_saved.int_ptr does not.
! Fortran 2008 stipulates that module variables
! have the save attribute.
integer, pointer :: saved_int_ptr => null ()
integer, pointer :: non_saved.int_ptr
contains
subroutine Target.arg (i_targ)
integer, intent (in out), target :: i_targ
! loc_saved.ptr has the save attribute because
! it is initialized in its declaration;
! loc_non.saved.ptr does not.
integer, pointer :: loc_saved.ptr => null ()
integer, pointer :: loc_non.saved.ptr
! In the first call to Target.arg, these
! references to the intrinsic function
! associated will work because both
! loc_saved.ptr and saved.int_ptr are
! initialized in the declarations as nullified.
! On subsequent calls, the references will not
! work if the actual argument of the most recent
! call did not have the target attribute.
if (associated (loc_saved.ptr)) then
print *, "loc_saved.ptr is ", loc_saved.ptr
else
print *, "loc_saved.ptr is not associated"
end if
if (associated (saved.int.ptr)) then
print *, "saved.int.ptr is ", loc_saved._ptr
else
print *, "saved.int.ptr is not associated"
end if
! this call to intrinsic function associated
! will always cause a problem. The variable
! loc_non.saved.ptr has a processor-dependent
! state on entry and, therefore , its use is
! unreliable.
```