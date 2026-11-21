its definition, the program will initialize them to the specified values when execution enters the routine. The value of any component not so specified is undefined. Providing a default initialization in this manner will prevent accidentally referencing an undefined variable. Here is an example of a derived type that is a three-dimensional vector defined by its origin, direction cosines, and length:

```
type vector.t
 ! set all components of origin = 0.0
 real, dimension(3) :: origin = 0.0, &
 dir.cosines = [1.0, 0.0, 0.0]
 real :: vec.len = 0.0
 end type vector.t
```

On entry to a program with the following interface, the value of the component of dummy argument ret.value will be initialized as specified in the definition:

```
subroutine Init.vector (origin, components, ret_value)
 real, dimension(3), intent (in) :: origin, components
 type (vector.t), intent (out) :: ret.value
 end subroutine Init.vector
```

# 137. Initialize all derived-type parameters in the definition of parameterized derived types.

Initialize the length and kind type parameters in parameterized derived types when they are defined. Here is an example of a type containing a text label. Both the type parameters and the components are initialized (see Rule 136).

```
integer, parameter :: MAX-LENGTH = 80
type, public :: label_t (text.j, text.k, loc.k)
 integer, len :: text.j = MAX-LENGTH
 integer, kind :: text.k = kind ("a"), &
 loc.k = selected.int.kind (3)
 character (len=text.j, kind=text.k) :: text = ""
 integer (kind=loc.k) :: location (2) = 0
 end type label.t
```

# Initialization, Part 2: Structure Constructors

Structure constructors may be used to initialize variables in their declarations and to create unnamed objects within expressions. However, unlike the behavior described in Part 1, structure constructors initialize derived-type components only when they, the constructors, are specified explicitly in the code.

Here are two examples of structure constructors being used to initialize data: in the first, an array called blood.cells of type cell.t in the second, a variable of type color.t called us.flag.colors. Each of the nameless expressions such as cell.t ("red") and colors.t ("red") on the right-hand side of the assignment statements are also structure constructors.