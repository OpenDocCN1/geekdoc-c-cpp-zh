
## 10. Generic Programming

A common requirement when writing code is the ability to use the identical, or nearly identical, code for different data types. In the case of the public domain LAPACK linear algebra library (see Reference [5]), for instance, procedures support much the same set of operations for each of real, double precision, and complex data types. For example, the real version of a matrix operation routine might be identical to the complex version, except for a few details, primarily:

- The data type of the dummy arguments.
- The data type of function return values.
- The data type of localized temporary variables.
- Numeric constants (e.g., 1.0 vs (1.0,0.0)).

In addition to the data type, the kind and rank of arguments may also differ. A routine that processes real data may be identical to its double precision counterpart, thereby making the kinds different. And often routines accepting scalar arguments may need to be expanded to accept array arguments.

A number of techniques are used to make the job of generic programming easier and less error prone than simply replicating and hand-editing code. These techniques can be divided into three general methodologies: reducing the need to replicate code, reducing the number of code changes required to replicate code, and finally, automating the replication of code. The specific techniques we discuss are:

- Use parameterized derived types to avoid replication based on kind and len.
- Create and use generic names for procedures with interface blocks.
- Use optional arguments to avoid the need for additional replication.
- Use elemental procedures for rank independence.
- Use the result clause for function result names.
- Use generic names for intrinsic procedures.
- Use a preprocessor for automated replication of code and handling conditional operations.
- Create and use generic specifications for two or more type-bound procedures using the generic keyword.
- Use polymorphic dummy arguments.

The guidelines in this chapter cover all these points except the final two: They more naturally belong in Chapter 11, Object Orientation, where you can find the guidelines that explain them (see Rules 143 and 154).

### 10.1 Generic Code Techniques

### 125. Use parameterized derived types to create generic code.

Parameterized derived types, new in Fortran 2003, add a generic capability to derived types. They enable the programmer to use a single derived-type definition to serve as the derived type for components of various kinds and lengths. Here is an example definition; it is based on a type used in Rule 170. The kind type parameters are pixelKind and colorKind. They set the kinds, respectively, of components pixelIntensity and iColors, and they are identified by the keyword kind. The length type parameter is colorLen; it sets the dimension of the rank 1 array iColors and is identified by the keyword len. The length parameter may also be used for character string lengths (see Rule 137). All type parameters are integers.

```
type pixel_t (pixel_kind, color_kind , color_len)
   integer, kind :: pixelKind , colorKind
   integer, len :: colorLen
   real (real_kind) :: pixel_intensity = 0.0
   integer (color_kind) :: i_colors(color_len) = NO_COLOR
end type pixel_t
```

You must specify the kind type parameters such that they can be determined during compilation. The length type parameters can vary. Here is a sample declaration of an assumed-shape array of pixels, where SMALL_INT is a named constant, and number_of_colors is a variable:

```
type (pixel_t (pixel_kind=selected_real_kind (6, 37), &
   color_kind=SMALL_INT, &
   color_len=number_of_colors)) :: pixels(:, :)
```

Liberal use of parameterized derived types can eliminate the necessity of writing separate code to handle different kinds of intrinsic data types. Here is the code, for example, for a simple linked list of default integers:

```
module Int_Linked_List_mod
   implicit none
   private
   type, public :: int_node_t
      integer :: int_value
      type (int_node_t), pointer :: next_node => null()
   contains
      procedure :: Get_next_node
      procedure :: Insert_node
! other type-bound procedures
end type int_node_t
```

The code declaring a linked list would be:

```
type (int_node_t), pointer :: def_int_list
```

If the need exists for a linked list for a second kind of integer, you could create a separate module and duplicate the code for the default kind for the second kind. The procedures could then be made generic using the techniques described in Rule 126. An alternative method is to make this type a parameterized derived type as shown here:

```
type, public :: int_node_t ( int_kind )
integer, kind :: int_kind = int_kind ( 1 )
integer ( int_kind ) :: int_value
type ( int_node_t ), pointer :: next_node => null()
contains
procedure :: Get_next_node
procedure :: Insert_node
! other type-bound procedures
end type int_node_t
```

The following is a declaration for a list containing integer values of extended magnitude:

```
type (int_node_t (int_kind = selected_int_kind(15))), &
pointer :: ext_int_list
```

### 126. Create generic names for related specific procedures.

When multiple procedures exist that perform identical, or nearly identical, operations, interface blocks can be used to create a single generic name for them. At compile time, when the compiler encounters a call to a generic name, it will examine each of the actual arguments in the call and attempt to match it to one of the specific procedures based on the type, kind, and rank of the arguments. Fortran 2008 also differentiates between the allocatable and pointer attributes. Each of the procedures will be coded to handle its own specific arguments. The advantage to the caller of a generic named procedure is that the specific routine name is irrelevant, provided the compiler can find a suitable specific version of the routine to call. This manner of creating a generic procedure for two or more distinct derived types is referred to in object-oriented terminology as “overloading.” The method shown here was
