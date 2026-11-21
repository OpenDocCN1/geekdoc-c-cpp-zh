```
```fortran
class (element_t), intent (in out) :: this
    real , intent (in) :: temperature
    type (element.t) :: element

    ! copy to temp. variable in the event of an
    ! exception.
    element = this
    ... code calculating the evaporation for element .
    end subroutine Calculate_evaporation
end module Element_mod
```
```

# ## 29. Add an identifying tag to all derived type names.

Type names appear in several different contexts in a program. In some, the fact that they are derived types is obvious because the keyword **type** appears in the statement. One example is the definition of the type; a second is the declaration of a dummy argument that is a derived type. Here, there is no question that particle is the name of a derived type.

```
```fortran
type particle
    real (WORKING.PREC) :: weight , momentum
end type particle
```
```

```
```fortran
elemental function Calc.force (this)
    result (return_value)
    type (particle), intent (in) :: this
    real (WORKING.PREC) :: return_value
end function Calc.force
```
```

In other situations, however, this may not be clear. For example, structure constructors have the same appearance as functions. Here is an assignment:

```
```fortran
new.command = command (init=.false. , no.of.pars=0)
```
```

There is no way to know just by reading this line if it is a normal function call or an initialization of a variable of derived type command with a structure constructor. Adding a suffix to form the name makes this clear.

```
```fortran
new.command = command.t (init=.false. , no.of.pars=0)
```
```

An additional situation where the use of a type name is not obvious and adding a suffix assists in identification is their inclusion in a list of objects following the **only** option in use statements.

```
```fortran
use element_mod, only : Add, element.t , Print
```
```

Extended derived data types present another instance where adding a suffix clarifies code. Here are two derived types:

```
```fortran
type, public :: plane_point_t
    real (WORKING.PREC) :: x, y
end type plane_point_t
```
```