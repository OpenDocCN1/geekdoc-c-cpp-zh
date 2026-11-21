Here, the interface of the constructor override differs unambiguously from the default constructor. Therefore, the following constructor would trigger the normal structure constructor, not the user-defined one:

```
mesh = mesh_t ( filename="data_dir/mesh.def", &
pts=null (), connects=null (), init=false. )
```

In cases where there might be an ambiguity, you can ensure that only a user-written override constructor, and not the default constructor, be called from outside a module by specifying the accessibility of the components to be private. If this is not possible, always specify argument names in the override that differ from the component names, and then invoke either the default constructor or the override, as necessary, by employing keywords. If the function statement interface to the override had been

```
function Mesh.t.const (mesh.file, pts, con) &
result (return_value)
```

the first of the following two statements invokes the default constructor, the second the override:

```
! dummy argument keyword is component name: default
! constructor
mesh.t (filename = "data_dir/mesh.def", &
       pts = null (), connects = null () )
...
! dummy argument keyword is argument name of override:
! override constructor
mesh.t (mesh_file = "data_dir/mesh.def", &
       pts = null (), cons = null () )
```

A significant restriction of user-defined structure constructors is that they cannot be used in initialization expressions in variable declarations.

Assignment. In this section we discuss using a defined assignment for extensive derived-type initialization.

+   141. For derived types requiring extensive initialization, consider using a defined assignment.

An alternative method of accomplishing the extended initialization described in Rule 140 is to use a defined assignment. Defined assignment operations are carried out by user-written subroutines that are assigned to the generic specifier assignment(=). This is an overload of the assignment operator. Here is the code to accomplish this:

```
module Mesh_mod
implicit none
private
public :: assignment (=)
```