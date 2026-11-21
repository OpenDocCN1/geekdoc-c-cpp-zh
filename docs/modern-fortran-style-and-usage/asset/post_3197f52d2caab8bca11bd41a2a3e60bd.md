
```
cycle each_column
else
...
end if
end do each_row
end do each_column
```

Also, where constructs may be nested, a compiler can give better diagnostics if construct names appear at the end of the construct.

## 38. Always use optional names on end statements.

Several Fortran syntax forms in addition to constructs allow names on the final statement as an option. For example, you can write the type name at the end of an end type statement, and when there are many components, doing so better delineates them.

```
type, extends (genus_t), public :: specie_t
! ... components
end type specie_t
```

## 39. Make liberal use of the associate construct.

In sections of code that include extensive use of both data and procedure components, you can clarify your code to a great extent by using the associate construct to assign them one-word names. For example, if you had this type definition

```
type, public :: pt2d_t
real :: x, y
contains
procedure :: Get => Get_x_coordinate
end type pt2d_t
```

and you had a long section of code in a subroutine with the following interface

```
subroutine Calculate_val (this)
type (pt2d_t), intent (in) :: this
end subroutine Calculate_val
```

the code will read much better if it is enclosed in an associate construct block if there's a long section of code in which there are numerous reference to the x and y components of argument this, that is,

```
a = this%x + b
e = this%y + d
... many more references
```

```
comp_assign: associate (x=>this%x, y=>this%y)
a = x + b
e = y + d
... many more references
end associate comp_assign
```

In object-oriented code (see Chapter 11) this rule is even more applicable. Here a new type pt3d_t extends type pt2d_t

```
type, public, extends(pt2d_t) :: pt3d_t
   real :: z
end type pt3d_t
```

In code where the variable this is one of type pt3d_t, you can easily have code that is calling the type-bound binding Get of type pt2d_t that looks like this:

```
coords = this%pt2d_t%Get()
```

This is especially confusing. The entity this is a variable of type pt3d_t; because type pt3d_t is extended from type pt2d_t, the entity pt2d_t is a component of this; and Get is a type-bound procedure. Even if this is used only once, the following nomenclature makes the code clearer:

```
associate (comp_2d => this%pt2d_t)
   coords = comp_2d%Get()
end associate
```

The following code snippet, taken from a program manipulating pieces on a chess board, uses the associate construct advantageously:

```
comp_assoc: associate (row => this%row, &
   column => this%column)
   if (row == test%row) then
      return_value = .true.
   else
      ! test diagonals.
      column_difference = test%column - column
      if (row + column_difference == test%row .or. &
         row - column_difference == test%row) &
         return_value = .true.
      end if
      ! this queen cannot attack a queen at test%row /
      ! test%column; investigate if its neighbor can.
      if (.not. return_value) then
         neighbor_pointer => this%neighbor
         if (.associated(neighbor_pointer)) &
            return_value = neighbor_pointer%Can_attack(test%row, test%column)
      end if
   end associate comp_assoc
```

In the standard, the specification for the aliasing is

```
associate-name=>selector
```

Be especially aware that, even though the => operator is used in both the associate statement and in pointer assignments, the name assigned is not a pointer; rather, it is an alias.

The selector can be a variable or an expression, such as a function. It can be an array. It cannot be the name of a subroutine. Furthermore, the selector can be allocatable, but, in this case, the associate name is not allocatable. The same applies if the selector is a pointer; the associate-name does not acquire the pointer attribute. This means that if you have the following derived type:

```
type, public :: element_t
    real, allocatable :: real_array(:)
end type element_t
```

you can use the following associate construct:

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
... code using real_item
end associate
```

But the following code is not valid because real_item is not allocatable:

```
type (element_t) :: object
...
associate (real_item => object%real_array(i))
    if (allocated(real_item)) then
    ... code using real_item
    end if
end associate
```

## Documentation Conventions

### 40. Write self-documenting code.

Well-written code, that which is written following the rules in Chapter 4, documents itself. A person reading it can understand the operations the code performs with little or no supplemental code documentation. It also passes the “telephone test.” (See Rule 1.)

There is an instructive example, one that uses an old graphics standard, the Graphical Kernel System (GKS) from the 1980s that was used for creating two-dimensional graphics (see Reference [34]). It demonstrates how the appropriate naming of data entities and procedures produces code that documents itself. The original language binding for GKS was FORTRAN 77. The members of the standards committee that created it, constrained by the limitations of the FORTRAN standard, were forced to develop a set of procedure names of six characters or fewer in length. A further constraint was that the first letter of all procedures be the letter “G” and that the second letter represented a particular action. The letter “S,” for example, was used for procedures that set the value of an entity.

Here is a short section of code.

```
CALL GSWN (TRNUMX,XMINW,YPOSW+8.0,XMIN,WINDOW,
+ YPOSW+8.0)
CALL GSPV (TRNNUM,XMINVP,XMAXVP,YMINVP,YMAXVP)
CALL GSELNT (TRNNUM)
CALL GSTXI (TXTIDX)
CALL GSCHH (0.8 x CHH)
CALL GSTXP (RGTXP)
CALL GSCHUP (CHUX,CHUY)
CALL GSPLI (LINIDX)
```

Only a person familiar with GKS or one who refers frequently to a GKS manual would be able to understand this without supplemental documentation in the form of comments.

Had modern Fortran been available when the standard was written, the code might have looked like this:

```
call GKS_Set_window ( transform_num , window_limit_data )
call GKS_Set_viewport (transform_num, wvport_limit_data)
call GKS_Set_element_trans_matrix (transform_num)
call GKS_Set_text_index (text_index)
call GKS_Set_char_height (0.8*char_height)
call GKS_Set_text_path (TEXT_PATH_RIGHT)
call GKS_Set_char_up_vector (char_up_vector)
call GKS_Set_polyline_index (line_index)
```

where window_limit_data and wvport_limit_data are data objects of the following type:

```
type GKS_limit
  real :: x_min, x_max, y_min, y_max
end type GKS_limit
```

and char_up_vector is one of the following type:

```
type GKS_vector
  real :: delta_x, delta_y
end type GKS_vector
```

The longer names clarify the purpose of the code. Additionally, the GKS prefixes make it clear that the derived types and calls are intended for the GKS library.

## 41. Add comments to your code to allow other programmers to understand its purpose. It is especially important to explain what cannot be read from the source text itself;

Writing code in adherence with the precepts of the previous rule makes its operation clear. However, it does not necessarily explain the purpose of the code; for this, you need to add supplementary documentation. Here is a code example:

```
y_sqrd = y_ht ** 2
eccen = 1.0 + this%con_const
curv_sqrd = (this%curv)**2
dis = 1.0 - eccen * y_sqrd * curv_sqrd
if (dis < 0.0) then
  max_radius = sqrt(1.0 / (eccen * curv_sqrd))
  sag_data = sag_values_t(y_ht, max_radius, 0.0, &
                          0.0, 0.0, SAG_Ytgr)
else
```

```
denom = 1.0_DP + sqrt(dis)
sag = this%curv * y_sqrd / denom
denom = 1.0_DP - this%curv * eccen * sag
sag1By = Divide(this%curv, denom)
sag_prime = sag1By * y_ht
sag_doub_prime = sag1By * &
                (1.0_DP + sag**2 * eccen)
```

```
max_radius = HUGE_DP
sag_data = sag_values_t ( y_ht , max_radius , sag , &
sag_prime , sag_doub_prime , SAG_SUCCESS )
end if
```

This code may or may not be clear to someone reading it – it would depend on his or her familiarity with the program. Here is the same code with explanatory comments added.

```
! determine the perpendicular distance from the
! tangent plane to the conic surface at y_ht from the
! tangent point. (this%con_const = 0 for sphere)
y_sqrd = y_ht * y_ht
eccen = 1.0 + this%con_const
curv_sqrd = (this%curv) ** 2
dis = 1.0 - eccen * y_sqrd * curv_sqrd

! two possibilities:
! SAG_YgtR: y_ht > maximum height at which there is an
! intersection – set the sag and the first
! and second derivatives to 0.0
! SAG_SUCCESS: otherwise.
if (dis < 0.0) then
max_radius = sqrt ( 1.0 / ( eccen * curv_sqrd ) )
sag_data = sag_values_t ( y_ht , max_radius , 0.0 , &
0.0 , 0.0 , SAG_YgtR)

else

! compute distance (sag) and 1st & 2nd derivatives
! (sag_prime , sag_doub_prime)
! (use lib. function Divide to trap floating-point
! problems.)
denom = 1.0 + sqrt ( dis)
sag = this%curv * y_sqrd / denom
denom = 1.0 - this%curv * eccen * sag
sag1By = Divide (this%curv , denom)
sag_prime = sag1By * y_ht
sag_doub_prime = sag1By * ( 1.0 + sag**2 * eccen)
max_radius = HUGE_DP
sag_data = sag_values_t ( y_ht , HUGE_DP , sag , &
sag_prime , sag_doub_prime , SAG_SUCCESS )
end if
```
