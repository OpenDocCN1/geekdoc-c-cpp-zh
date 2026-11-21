
## 201. Replace structures, records, unions, and maps with derived types.

STRUCTUREs and RECORDs, along with UNIONs and MAPs, constituted a nonstandard form of data structure whereby heterogeneous data types could be referred to, and manipulated by name. Structures and records could be nested. A typical structure could look like this:

```
C DEFINE STRUCTURE EMPLOYEE
    STRUCTURE /EMPLOYEE/
        CHARACTER*20 LASTNAME, FIRSTNAME
        INTEGER SSNUMBER
        LOGICAL SALARIED
    END STRUCTURE
    ...
C     ARRAY OF EMPLOYEES
    RECORD /EMPLOYEE/ EMPLOYEES(1000), WORKER
C
C     REFER TO EMPLOYEE LAST NAME
        I = 20
        WORKER = EMPLOYEES(I)
        WRITE (*, 100) NO.:, I, 'NAME: ', WORKER.LASTNAME
100     FORMAT (A, I5, A, A20)
```

Derived types should be used instead of structures:

```
type employee.t
    character(:), allocatable :: last_name , first_name
    integer :: ss_number
    logical :: salaried
end type employee.t
...
type (employee.t) :: employees(1000)
    i = 20
    write (*, "(A, I0, A)") 'no.: ', i, "name: ", &
        employees(i)%last_name
```

Unions, containing maps, created a specific area of data that could then be referred to, as indicated previously, by name. However, the map areas within the union are “overlaid” with one another to conserve storage. In this sense, unions are much like equivalence. For example, in the following, component REAL.1 is overlaid with INT.1, and REAL.2 is overlaid with INT.2:

```
STRUCTURE REALINT
    UNION
    MAP
        REAL REAL_1, REAL_2
    END MAP
    MAP
    MAP
        INTEGER INT_1, INT_2
END MAP
END UNION
END STRUCTURE
```

There are no direct replacements for unions. One possibility when converting to standard derived types is to simply not overlap the data components. A second possibility is to define and use extended types:

```
type realint_t
end type realint_t

type, extends(realint_t) :: realint_real_t
real :: real1, real2
end type realint_real_t

type, extends(realint_t) :: realint_int_t
integer :: integer1, integer2
end type realint_int_t
```

## 202. Replace integer pointers with allocatable arrays.

Integer pointers are a nonstandard technique for basing an array to a user-specified area of memory. The pointer statement incorporates two pieces of data: a “pointer” name that is used to set the base address of the array, and the “pointee” array it is associated with.

Integer pointers were generally used with nonstandard allocation procedures simply to provide a dynamic memory allocation capability. In many cases, the code can be modified to use allocatable arrays, along with the allocate statement. For example, the following uses a nonstandard allocator called “MALLOC”. In the following declaration, PARRAY is the pointer and contains an integer address; the rank-1 array ARRAY is the pointee:

```
REAL ARRAY(1)
POINTER (PARRAY, ARRAY)
EXTERNAL MALLOC
INTEGER MALLOC
...
PARRAY = MALLOC (1234*4)
```

In modern Fortran, you should use Fortran allocatable arrays:

```
real , allocatable :: array(:)
...
allocate (array(1234))
```

When allocation mechanisms outside the Fortran standard are needed, such as the need to reference data in a shared memory area, the c_f_pointer intrinsic subroutine in intrinsic module iso_c_binding may be useful (see Rule 177).

## Appendix A

### Source Code

### A.1 Type_bound.demo

### Listing 1.1: Program Type_bound.demo

```
module Pt2d.mod

! Purpose: Module for type Pt2d.t

implicit none
private
public :: operator (==)

type, public :: pt2d.t
   private
   real :: x = 0.0, y = 0.0
contains
   procedure :: Get.len => Comp.dist
   procedure :: Get.coord
   procedure :: Get.xy.coord.pair
   procedure :: Print.pt
   procedure :: Set => Set.coords

generic :: Get => Get.xy.coord.pair , Get.coord
generic :: Print => Print.pt
end type pt2d.t

! *Cmt=1- Argument parameter for calls to
! Get.coord,
type, public :: coord_spec.t
   integer :: coord
end type coord_spec.t

type (coord_spec.t), public, parameter :: &
   X.COORD = coord_spec.t (1), &
   Y.COORD = coord_spec.t (2)

interface operator (==)
   module procedure Coord.spec.eq
end interface

character(*), parameter :: &
MOD.HEAD = " Callee: Module pt2d.mod : ", FA = "(A)"
contains

function Coord.spec.eq (this, that) result (ret.eq1)
type (coord.spec.t), intent (in) :: this, that
logical :: ret.eq1

ret.eq1 = this%coord == that%coord
end function Coord.spec.eq

function Comp.dist (pt.1, pt.2) result (ret.val)
! *Cmnt-4: overridden for some instances in
! module pt3d.mod. See *Cmnt-5
class (pt2d.t), intent (in) :: pt.1, pt.2
real ( kind (pt.1%x) ) :: ret.val
real ( kind (pt.1%x) ) :: x.dist, y.dist

write ( *, FA) MOD.HEAD // "Comp.dist"
x.dist = pt.1%x - pt.2%x
y.dist = pt.1%y - pt.2%y
ret.val = sqrt ( (x.dist ** 2) + (y.dist ** 2))
end function Comp.dist

function Get.coord (this, mold) result (ret.val)
class (pt2d.t), intent (in) :: this
type (coord.spec.t), intent (in) :: mold
real ( kind (this%x) ) :: ret.val

write ( *, FA) MOD.HEAD // "Get.coord"

! *Cmnt-3 select case cannot be used with derived
! types. see *Cmnt-2 for alternative.
select case (mold%coord)
case (1)
ret.val = this%x
case (2)
ret.val = this%y
case default
ret.val = 0.0
end select
end function Get.coord

function Get.xy.coord.pair (this) result (ret.val)
class (pt2d.t), intent (in) :: this
real ( kind (this%x) ) :: ret.val(2)

write (*, FA) MOD.HEAD // "Get_xy_coord_pair"
ret.val = [this%x, this%y]
end function Get.xy.coord.pair

subroutine Print.pt (this)
class (pt2d.t), intent (in) :: this
write (*, FA, advance="no") MOD.HEAD // " Print.pt:"
write (*, "(2(A, G8.3))" " x: ", this%x, "y: ", &
this%y
end subroutine Print.pt

subroutine Set.coords (this , coords)
class (pt2d.t), intent (in out) :: this
real (kind (this%x)), intent (in) :: coords(:)
write (*, FA) MOD.HEAD // " Set.coords"
this%x = coords(1)
this%y = coords(2)
end subroutine Set.coords

end module Pt2d.mod
```

```
module Pt3d.mod
! Purpose: Module for type pt3d.t
use Pt2d_mod, only : coord_spec.t, pt2d.t, &
X.COORD, Y.COORD, operator (==)
implicit none
private

type, public, extends(pt2d.t) :: pt3d.t
private
real :: z = 0.0
contains
procedure :: Get.coord
procedure :: Get.len => Comp.dist
procedure :: Print.pt
procedure :: Set => Set.coords
end type pt3d.t

type (coord_spec.t), public, parameter :: &
Z.COORD = coord.spec.t (3)

character(*), parameter :: &
MOD.HEAD = "Callee: Module pt3d.mod: ", FA = "(A)"

contains

function Comp.dist (pt.1, pt.2) result (ret.val)
    ! *Cmnt-5: overrides some cases in module
    ! Pt2d.mod.
    ! See *Cmnt-4
    class (pt3d.t), intent (in) :: pt.1
    class (pt2d.t), intent (in) :: pt.2
    real ( kind (pt.1%z) ) :: ret.val
    real ( kind (pt.1%z) ) :: x.dist , y.dist , z.dist
    write (*, FA) MOD.HEAD // "Comp.dist"
    select type (pt.1)
    type is (pt3d.t)
    select type (pt.2)
    type is (pt3d.t)
    associate (pt1 => pt.1%pt2d.t, &
    pt2 => pt.2%pt2d.t)
    x.dist = pt1%Get (X.COORD) - pt2%Get (X.COORD)
    y.dist = pt1%Get (Y.COORD) - pt2%Get (Y.COORD)
    z.dist = pt.1%z - pt.2%z
    end associate
    end select
    end select
    ret.val = sqrt ((x.dist ** 2) + (y.dist ** 2) + &
    (z.dist ** 2))
    end function Comp.dist

function Get.coord (this, mold) result (ret.val)
    class (pt3d.t), intent (in) :: this
    type (coord_spec.t), intent (in) :: mold
    real ( kind (this%z) ) :: ret.val
    write (*, FA) MOD.HEAD // "Get.coord"
    select type (this)
    ! *Cmnt-2: alternative to select case. See *Cmnt-3
    type is (pt3d.t)
    if (mold == X.COORD .or. mold == Y.COORD) then
    associate (pt2d => this%pt2d.t)
    ret.val = pt2d%Get (mold)
    end associate
    else if (mold == Z.COORD) then
    ret.val = this%z
    end if
    end select
end function Get.coord

subroutine Print.pt (this)
    class (pt3d.t), intent (in) :: this

    write (*, FA) MOD.HEAD // " Print.pt"
    select type (this)
    type is (pt3d.t)
        associate (pt2d => this%pt2d.t)
            call pt2d%Print.pt ()
        end associate
    end select
end subroutine Print.pt

subroutine Set.coords (this, coords)
    class (pt3d.t), intent (in out) :: this
    real ( kind (this%z) ), intent (in) :: coords(:)

    write (*, FA) MOD.HEAD // " Set.coords"
    select type (this)
    type is (pt3d.t)
        associate (pt2d => this%pt2d.t)
            call pt2d%Set (coords)
            this%z = coords(3)
        end associate
    end select
end subroutine Set.coords

end module Pt3d.mod
```

```
program Type.bound.demo
    use Pt2d.mod, only : pt2d_t, Y_COORD
    use Pt3d.mod, only : pt3d_t, Z_COORD
    implicit none

    type (pt2d_t), target :: pt_2d
    type (pt3d_t), target :: pt_3d
    class (pt2d_t), pointer :: poly_pntr
    class (pt2d_t), allocatable :: poly_alloc_var

    integer :: alloc_stat
    real, allocatable :: point_pair(:)
    real :: coordinate_value
```
