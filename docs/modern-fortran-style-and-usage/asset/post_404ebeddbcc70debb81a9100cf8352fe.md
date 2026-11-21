
component indicates if a variable of the type has been initialized, and an override of the structure constructor causes the initialization to occur.

```
module Mesh_mod
implicit none
private

type, public :: mesh_t
   character(:), allocatable :: filename
   integer, allocatable :: pts(:, :)
   integer, allocatable :: connects(:, :)
   logical :: init = .false.
end type mesh_t

! create structure constructor override by interface
! whose name is the type.
interface mesh_t
   module procedure Mesh_t_const
end interface

contains
! procedure called when using constructor override.
function Mesh_t_const (mesh_file) &
   result (return_value)
   character(*), intent (in) :: mesh_file
   type (mesh_t) :: return_value
   call Mesh_init (return_value, mesh_file)
end function Mesh_t_const

subroutine Mesh_init (this, mesh_file)
   type(mesh_t), intent (in out) :: this
   character(*), intent (in) :: mesh_file

   integer :: io_stat

   ! ... code to open, read, and close the file,
   ! ... setting io_stat at each stage.
   if (io_stat == 0) this%init = .true.
end subroutine Mesh_init

end module Mesh_mod
```

The following constructor will trigger a call to the user-defined constructor:

```
type (mesh_t), intent (in out) :: mesh
...
if (.not. mesh%init) &
   (mesh = mesh_t (mesh_file="data_dir/mesh.def"))
```

Here, the interface of the constructor override differs unambiguously from the default constructor. Therefore, the following constructor would trigger the normal structure constructor, not the user-defined one:

```
mesh = mesh_t ( filename="data_dir/mesh.def", &
pts=null(), connects=null(), init=.false. )
```

In cases where there might be an ambiguity, you can ensure that only a user-written override constructor, and not the default constructor, be called from outside a module by specifying the accessibility of the components to be private. If this is not possible, always specify argument names in the override that differ from the component names, and then invoke either the default constructor or the override, as necessary, by employing keywords. If the function statement interface to the override had been

```
function Mesh_t_const (mesh_file, pts, con) &
result (return_value)
```

the first of the following two statements invokes the default constructor, the second the override:

```
! dummy argument keyword is component name: default
! constructor
mesh_t (filename = "data_dir/mesh.def", &
       pts = null(), connects = null() )
...
! dummy argument keyword is argument name of override:
! override constructor
mesh_t (mesh_file = "data_dir/mesh.def", &
       pts = null(), cons = null() )
```

A significant restriction of user-defined structure constructors is that they cannot be used in initialization expressions in variable declarations.

Assignment. In this section we discuss using a defined assignment for extensive derived-type initialization.

## 141. For derived types requiring extensive initialization, consider using a defined assignment.

An alternative method of accomplishing the extended initialization described in Rule 140 is to use a defined assignment. Defined assignment operations are carried out by user-written subroutines that are assigned to the generic specifier assignment(=). This is an overload of the assignment operator. Here is the code to accomplish this:

```
module Mesh_mod
implicit none
private
public :: assignment (=)

type, public :: mesh_t
    character(:), allocatable :: filename
    integer, allocatable :: pts(:)
    integer, allocatable :: connects(:, :)
    logical :: init = .false.
end type mesh_t

interface assignment (=)
    module procedure Mesh_t_assign
end interface

contains

subroutine Mesh_t_assign (a, b)
    type (mesh_t), intent (out) :: a
    type (mesh_t), intent (in) :: b

    ! assign on a component-by-component basis.
    ! (a = b, itself an assignment, generates an
    ! illegal and endless recursive call.)
    if (b%init) then
        a%filename = b%filename
        a%pts = b%pts
        a%connects = b%connects
        a%init = b%init
    else
        call Mesh_init (a, mesh_file=b%filename)
    end if
end subroutine Mesh_t_assign

subroutine Mesh_init (this, mesh_file)
    type (mesh_t), intent (in out) :: this
    character(*), intent (in) :: mesh_file

    integer :: io_stat

    ! ... code to open, read, and close the file,
    ! ... setting io_stat at each stage.
    if (io_stat == 0) this%init = .true.
end subroutine Mesh_init

end module Mesh_mod
```

Contrasting this with the code in Rule 140, with this code in place, a mesh_t object can be created by simply using the structure constructor in an assignment to trigger the initialization:

```
! Assignment invokes call to Mesh_t_assign
! with default constructor on r.h.s. of =
mesh = mesh_t (filename="data_dir/mesh.def")
```

Make further note that because allocatable array components are used, and therefore cannot have their default initialization specified in the type definitions, they will be initialized to an unallocated state in the structure constructor. This is a Fortran 2008 feature. For Fortran 2003 compilers, the intrinsic function null() needs to be explicitly used to achieve the same end:

```
mesh = mesh_t ( filename="data_dir/mesh.def", &
pts=null(), connects=null() )
```

A caveat applies to this: The assumption in writing this particular assignment is that the data components of mesh_t are public; otherwise, you cannot access them from outside the module. If the data components are private, as Rule 135 recommends for most situations, a defined assignment can still be used. One way would be to write a public module function that returns a variable of the target type, mesh_t in the example, whose dummy argument corresponds to the filename component:

```
function Build_mesh_t ( filename ) result (return_mesh_t)
character(*), intent (in) :: filename
type (mesh_t) :: return_mesh_t
return_mesh_t%filename = filename
end function Build_mesh_t
```

The defined assignment would then work if it was written like this:

```
mesh_object=Build_mesh_t ( filename="data_dir/mesh.def" )
```

## 11.3 Type-Bound Procedures and Procedure Pointer Components

Type-bound procedures, introduced in Fortran 2003, are intricately involved in type design and object orientation. This section discusses their general capabilities. The first rule explains their syntax, accessibility, and invocation; the second explains how to use the generic statement to create generic names from two or more of these procedures. The third moves to a related and similar feature, procedure pointer components, also referred to simply as procedure components.

## 142. Write type-bound procedures to implement inheritance and polymorphism.

In object-oriented terminology, procedures bound to objects of a specific type are called methods; invoking the procedure is called “sending the object a message.” The creation of the object is termed “instantiation.” In Fortran 2003, you create methods by writing type-bound procedures.

Type-bound procedures are an indispensable tool in inheritance. Their use greatly reduces the need to rewrite code, but you need not restrict their use to types that are extended; you can use them for all derived types.

What follows in this guideline is a basic description of type-bound procedures: the syntax used to declare them, and the attributes that fix the manner in which they are both accessible to and invoked in program units other than the one in which they are defined.

**Basic Syntax** Type-bound procedures are specified within the derived-type definition in a separate section marked by the keyword contains.

```
module Pt2d_mod
  implicit none
  private
  public
  type, public :: pt2d_t
    private
    real :: x = 0.0, y = 0.0
  contains
    ! binding-name => [procedure-name]
    ! no procedure name if it is the same as the
    ! binding name
    procedure :: Add_points
    procedure :: Get_length => Comp_dist
    ! more process binding statements.
  end type pt2d_t
  ...
contains
  ! ... code for procedure Add_points
  function Comp_dist (pt1, pt2) result (ret_val)
    ! class must be used for the passed argument.
    class (pt2d_t), intent (in) :: pt1, pt2
    real ( kind = pt1%x ) :: ret_val
    real ( kind = pt1%x ) :: x_dist , y_dist
    ! executable code
  end function Comp_dist
  ...
end module Pt2d_mod
```

**Accessibility:** public and private. An important feature in the previous code is the fact that the type-bound procedures are not listed in a module-scope public statement. Their accessibility differs from module procedures and other entities having module scope.
