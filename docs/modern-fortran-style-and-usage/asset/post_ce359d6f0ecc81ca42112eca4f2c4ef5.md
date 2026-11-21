
for its presence at the function exit and set its value to the local variable as explained next for the case of intent (out).

For optional, intent (out) dummy arguments, declare a local variable and set it to a default value at the beginning of the subprogram. In the case of a derived-type object, component initializations may be used to perform this automatically. Set the local variable as needed throughout the procedure and then set the optional argument, if present, at program exit (see Rule 127).

```
subroutine Sub_a (this, arg1, error_flag)
  type (object_t), intent (in out) :: this
  real, intent (in) :: arg1
  intent (out), optional :: error_flag
  integer, parameter :: DEFAULT_ERROR_FLAG = 0
  integer :: local_error_flag
  local_error_flag = DEFAULT_ERROR_FLAG
  ... code that may set local_error_flag
  if (present (error_flag)) &
    error_flag = local_error_flag
end subroutine Sub_a
```

## 59. Reduce long argument lists by placing arguments in derived types.

Before Fortran 90 introduced derived types, you would often see procedures with long argument lists. This made them difficult to maintain and test. As new pieces of information needed to be maintained, extra arguments would have to be added to every related routine – tedious and error-prone work. Alternatively, common blocks might have been used, but this also had negative ramifications with regard to testability and reusability. When derived-type objects are passed between procedures, additional information can be included within the derived-type object and no modifications are needed to procedures that pass the object around.

Here, as a simple example, is the interface to the subroutine GSV (SET VIEWPORT) in the Graphical Kernel System (GKS). The Fortran language binding was for FORTRAN 77 (see Reference [34]).

```
SUBROUTINE GSV (TRNUM, XMIN, XMAX, YMIN, YMAX)
INTEGER TRNUM
REAL XMIN, XMAX, YMIN, YMAX
END
```

The argument TRNUM is the transformation number, and the arguments XMIN, XMAX, YMIN, and YMAX are the viewport limits in normalized device coordinates. They are all input arguments. In the GKS specification for the C language binding, the prototype for the same function is:

```
void gset_vp (Gint tran_num, const Glimit *vp);
```

where Glimit is defined as follows:

```
typedef struct {
  Gfloat xmin;
  Gfloat xmax;
  Gfloat ymin;
  Gfloat ymax;
} Glimit;
```

(See Reference [36].)

If you were writing a Fortran 2003 version of GKS, you would most likely mimic the C struct with a derived type and create a new interface to the routine:

```
type glimit_t
  real :: xmin, xmax, ymin, ymax
end type glimit_t
...
```

```
subroutine GKS_svp (trnum, vp)
  integer (kind=g_int), intent (in) :: trnum
  type (glimit_t), intent (in) :: vp
end subroutine GKS_svp
```

Where appropriate, organize arguments to all procedures in this manner. This rule is especially pertinent when the arguments are arrays. For example, had the original interface in FORTRAN 77 been written like this:

```
SUBROUTINE GSVP (TRNUM, XLIM, YLIM)
  INTEGER TRNUM
  REAL XLIM(2), YLIM(2)
END
```

This subroutine, as written, could not be prefixed by elemental (although it could be made pure). However, when it is rewritten using argument vp of derived type glimit_t, it can be an elemental routine because all the arguments are scalars (see Rule 128).

## 60. In all calls to subprograms, use the form dummy-argument-name = actual-argument-name with all optional arguments.

Using keywords for all optional arguments clearly distinguishes between required arguments and those that are optional. Strictly speaking, however, keywords are required for optional arguments in only two situations: in a procedure reference where you do not place the optional arguments in the order that conforms to the procedure's interface; or where you skip some optional arguments when calling it. In the following example, keywords are required in the first call to subroutine Calc_energy because the optional actual arguments are out of order; in the second call because the first optional dummy argument, o_flg_1, is skipped, that is there is no corresponding actual argument. The third call does not require keywords; they are included to distinguish between the required arguments and the optional ones (see Rule 57).

```
subroutine Calc_energy (this, arg_1, arg_2, o_flg_1, &
    op_err_2)
    type(object_t), intent (in out) :: this
    real, intent (in) :: arg_1
    real, intent (out) :: arg_2
    integer, intent (in), optional :: o_flg_1
    integer, intent (out), optional :: op_err_2
end subroutine Calc_energy
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_ind, o_flg_1=switch)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_ind)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    o_flg_1=switch, op_err_2=err_ind)
```

Using keywords offers some additional benefits: They enhance the clarity of your code; when you choose good names for dummy arguments, a reader can quickly determine the purpose of passing the various variables to the procedure. Using keywords also forces the compiler to look for an explicit interface to the called routine, which the standard requires when there are optional arguments. The availability of the interface can be either via use association of public procedures in other modules, or through an explicit interface block to an external subprogram, or use association with a module whose sole purpose is to provide interface information (see Rule 48).

And, finally, as arguments are added to the procedure over time, keywords prevent you from inadvertently passing an actual argument to an unintended dummy argument. With this in mind, a more stringent rule you may wish to adopt for references to external subprograms, but not necessarily to module procedures, is to always specify keywords to arguments, whether they are optional or not, thereby forcing the compiler to require access to an explicit interface.

## 61. Use assumed-shape arrays as dummy array arguments in subprograms.

The Fortran 90 standard (see Reference [40]) introduced assumed-shape arrays as a new method of passing arrays of different shapes to subprograms, improving on and supplanting both explicit-shape and assumed-size arrays. The preferred method to pass arrays is to use these assumed-shape arrays. An explicit interface must be provided for subprograms that have assumed-shape array dummy arguments. Either they must be module subprograms with the public attribute or an interface block must be provided to the calling routine. These assumed-shape arrays help prevent array violations that result when there is a mismatch between the actual array shape and the dummy argument array boundaries when using the older-style array-passing methods. You should note, however, that assumed-size arrays need to be used when inter-operating with a C array of unspecified size (see Chapter 14). Here is an example of a subprogram with an assumed-size array dummy argument:

```
subroutine Process_array (array_dum)
    real, intent (in out) :: array_dum(:, :)
    ...
end subroutine Process_array
```

In this case, any rank 2 array of default intrinsic type real can be passed to subroutine Process_array, and the shape of the dummy array takes on the shape of the actual array argument. For example:

```
real :: array_act_1(15, 22)
...
call Process_array (array_act_1)
```

Note that if, for some reason, you need to maintain the lower and upper bounds of the actual array argument in the called subprogram, the lower bound can be explicitly specified in the called subroutine or passed to it as an argument. Otherwise it defaults to a value of 1. For example, in this call:

```
real :: array_act_2(-15: 15, 22)
...
call Process_array (array_act_2)
```

the lower and upper bounds of the first dimension of array_dum will be 1 and 31, respectively. If, however, the interface to Process_array and a call to it are modified as shown here, the lower and upper bounds of the first dimension of array_dum will be -15 and 15, respectively (see Rule 84).

```
subroutine Process_array (array_dum, lower_bound_1)
    real, intent (in out) :: array_dum(lower_bound_1:, :)
    integer, intent (in) :: lower_bound_1
    ...
end subroutine Process_array
```

```
real :: array_act_2(-15: 15, 22)
...
call Process_array (array_act_2, lbound(array_act_2, &
    dim=1))
```
