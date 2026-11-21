for its presence at the function exit and set its value to the local variable as explained next for the case of intent (out).

For optional, intent (out) dummy arguments, declare a local variable and set it to a default value at the beginning of the subprogram. In the case of a derived-type object, component initializations may be used to perform this automatically. Set the local variable as needed throughout the procedure and then set the optional argument, if present, at program exit (see Rule 127).

```
subroutine Sub_a (this, arg1, error_flag)
  type (object_t), intent (in out) :: this
  real
  integer ,
  intent (in) :: arg1
  intent (out), optional :: error_flag
integer , parameter :: DEFAULT_ERROR_FLAG = 0
integer :: local_error_flag
local_error_flag = DEFAULT_ERROR_FLAG
... code that may set local_error_flag
if (present (error_flag)) &
error_flag = local_error_flag
end function Sub_a
```

# 59. Reduce long argument lists by placing arguments in derived types.

Before Fortran 90 introduced derived types, you would often see procedures with long argument lists. This made them difficult to maintain and test. As new pieces of information needed to be maintained, extra arguments would have to be added to every related routine – tedious and error-prone work. Alternatively, common blocks might have been used, but this also had negative ramifications with regard to testability and reusability. When derived-type objects are passed between procedures, additional information can be included within the derived-type object and no modifications are needed to procedures that pass the object around.

Here, as a simple example, is the interface to the subroutine GSV (SET VIEWPORT) in the Graphical Kernel System (GKS). The Fortran language binding was for FORTRAN 77 (see Reference [34]).

```
SUBROUTINE GSV (TRNUM,X.MIN, X.MAX, Y.MIN, Y.MAX)
INTEGER TRNUM
REAL X.MIN, X.MAX, Y.MIN, Y.MAX
END
```

The argument TRNUM is the transformation number, and the arguments XMIN, XMAX, YMIN, and YMAX are the viewport limits in normalized device coordinates. They are all input arguments. In the GKS specification for the C language binding, the prototype for the same function is: