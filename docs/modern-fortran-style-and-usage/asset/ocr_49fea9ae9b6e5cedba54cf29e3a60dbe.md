with the target dummy argument become associated with the actual target argument, but only if these pointers do not become undefined on completion of the subprogram called (as would be the case, for instance, of a pointer that is local to the subprogram and that does not have the save attribute).

Here is the interface to a subroutine with both a scalar and an assumed-shape target dummy argument. Any pointers in it that become associated with the dummy arguments and that do not become undefined will become associated with the actual target argument.

```
interface
  subroutine Targ.b (scalar_targ, assume_shape_targ)
    integer, intent (in out), target :: scalar_targ
    integer, intent (in out), target :: &
      assume_shape_targ (: :)
  end subroutine Targ.b
end interface
```

None of this applies if the actual argument is an array section with a vector subscript. If this is the case, the standard specifies that any pointers that become associated with a target dummy argument become undefined on subprogram exit. The following code shows an example:

```
integer :: vect.sub(3)
integer :: array-1(100, 100)

interface
  subroutine Sub.a (int_targ)
    integer, intent (in), target :: int_targ (: :)
  end subroutine Sub.a
end interface
```

```
vect.sub = [10, 20, 30]
  ! if any pointers are associated with dummy argument
  ! int_targ in subroutine Sub.a, they will become
  ! undefined after the following call exits.
  call Sub.a (array-1 (: vect.sub) )
```

+   dummy argument is an explicit-shape array or an assumed-size array

The standard dictates that in this situation it is processor-dependent whether pointers associated with the actual argument become associated with the target dummy argument, and that, on return from the subprogram, the association status of any pointers that become associated with the target dummy argument is also processor-dependent. That would be the case with both of the arguments in the subprogram interface shown here.

```
interface
  subroutine Target.a (exp_targ, assume_size_targ, &
    targ.a_size)
```