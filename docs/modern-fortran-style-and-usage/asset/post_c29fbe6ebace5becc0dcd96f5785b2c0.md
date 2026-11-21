
character (*), parameter :: FA = "(A)", &
FG14_BLANK = "(A, 2G14.7, /, A)"

! Part 1: Inheritance

call pt_2d%Set ( [1.0, 2.0] )
point_pair = pt_2d%Get ()
write (*, FG14_BLANK) &
"Result: point_pair (pt_2d) x/y: ", point_pair, ""

call pt_3d%Set ( [11.0, 12.0, 13.0] )

! *Cmnt-8: Generic call.
point_pair = pt_3d%Get ()
write (*, FG14_BLANK) &
"Result: point_pair (pt_2d) x/y: ", point_pair, ""

coordinate_value = pt_2d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_2d%Get (Z_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""

coordinate_value = pt_3d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_3d%Get (Z_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""
coordinate_value = pt_3d%pt_2d%Get (Y_COORD)
write (*, FG14_BLANK) &
"Result: coordinate_value", coordinate_value, ""

! Part II: Polymorphism

poly_pntr => pt_2d
call poly_pntr%Print
write (*, FA) ""
nullify (poly_pntr)

poly_pntr => pt_3d
call poly_pntr%Print
write (*, FA) ""
nullify (poly_pntr)

! *Cmnt-6: sourced allocation

allocate ( poly_alloc_var , source=pt_2d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly_alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly_alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if

! *Cmnt-7: sourced allocation
allocate ( poly_alloc_var , source=pt_3d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly_alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly_alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if
end program Type_bound_demo

## A.2 Unlimited.demo

### Listing 1.2: Program Unlimited.demo

module Base_object_mod
! Purpose: A module defining an abstract type that
! every derived type is extended from.
implicit none
private
type, abstract , public :: base_object_t
   contains
   procedure ( Print_type ), deferred :: Print
end type base_object_t
abstract interface
   subroutine Print_type (this)

import :: base_object_t
class (base_object_t), intent (in) :: this
end subroutine Print_type
end interface
end module Base_object_mod

module Base_node_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, extends (base_object_t), public :: base_node_t
! *Cmnt-2: Unlimited polymorphic entity
class (*), allocatable :: object
type (base_node_t), pointer :: next_node => null ()
contains
procedure :: Get => Get_object
procedure :: Print => Print_object
procedure :: Put => Put_object
end type base_node_t
contains

subroutine Get_object (this, object)
! Purpose: Retrieve the object component.

class (base_node_t), intent (in) :: this
class (*), intent (out), allocatable :: object
integer :: alloc_stat

allocate (object, source=this%object, &
stat=alloc_stat)
end subroutine Get_object

subroutine Print_object (this)
use Base_object_mod, only : base_object_t
class (base_node_t), intent (in) :: this

! cannot use allocatable deferred-length character
! because text is used for internal write
! (see *Cmnt-4)
character (80) :: text
character (*), parameter :: FA = "(A)"
logical :: print_txt

! obj required because this%object is a component
! not a variable
! *Cmnt-5: Select both derived and intrinsic types
print_txt = .true.
select type (obj => this%object)
class is (base_object_t)
call obj%Print
print_txt = .false.
! not all intrinsic types required by standard are
! listed
type is (real)
! *Cmnt-4: Internal write to fixed-length
! character variable text.
write (text, "(A, F0.8)") "real: ", obj
type is (integer)
write (text, "(A, I0)") "integer: ", obj
type is (complex)
write (text, "(A, 2(F0.8, 1x))") "complex: ", obj
type is (character(*))
write (text, "(A)") "character: "// trim(obj)
class default
write (text, FA) "indeterminate type"
end select
if (print_txt) write (*, FA) trim (text)
end subroutine Print_object

subroutine Put_object (this, object)
class (base_node_t), intent (in out) :: this
class (*), intent (in) :: object
integer :: alloc_stat
! *Cmnt-3: Fortran 2008: this%object = object
allocate (this%object, source=object, &
stat=alloc_stat)
end subroutine Put_object

end module Base_node_mod

module Base_stack_mod
! Purpose: A stack data structure.
! Notes
! ======
! Implemented as a single-linked list.

! Component top is the beginning of the list.
! Component bottom is the end of the list.
! Items are pushed onto and popped off the top of the
! stack.

use Base_node_mod, only : base_node_t
use Base_object_mod, only : base_object_t

implicit none
private
public :: BASE_OP_SUCCESS

type, public, extends (base_object_t) :: base_stack_t
private
integer :: number_of_nodes = 0
character (:), allocatable :: name
type (base_node_t), pointer :: top => null (), &
bottom => null ()
contains
procedure :: Count_stack_no
procedure :: Count_stack_str
procedure :: Empty => Empty_stack
procedure :: Get => Get_stack
procedure :: Pop => Pop_stack
procedure :: Print => Print_stack
procedure :: Print_stack_status
procedure :: Push => Push_stack
generic :: Count => Count_stack_no, Count_stack_str
final :: Destroy
end type base_stack_t

enum, bind(C)
enumerator :: BASE_OP_SUCCESS = 0, BASE_OP_FAIL, &
BASE_ALLOC_ERROR, BASE_BAD_DATA
end enum

character (*), parameter :: FA = "(A)", &
F_TXT_BLANK = "(A, /, A)"

contains
function Count_stack_no (this , mold)
result (ret_no_of_nodes)
class (base_stack_t), intent (in) :: this
integer, intent (in) :: mold
integer :: ret_no_of_nodes

ret_no_of_nodes = this%number_of_nodes

end function Count_stack_no

function Count_stack_str (this, mold) result (ret_str)
    class (base_stack_t), intent (in) :: this
    character, intent (in) :: mold
    character (:), allocatable :: ret_str

    character (len=80) :: local_str
    write (local_str, "(I10)") this%Count(1)
    ret_str = trim (local_str)
end function Count_stack_str

subroutine Destroy (this)

    ! *Cmnt-1: Finalizer, using recursion.

    type (base_stack_t), intent (in out) :: this

    type (base_node_t), pointer :: traverse_ptr
    integer :: call_stat

    call_stat = BASE_OP_SUCCESS

    if (.not. this%Empty()) then

        ! initiate recursive destruction of nodes
        traverse_ptr => this%top
        call Destroy_worker (traverse_ptr, call_stat)

    else
        write (*, F_TXT_BLANK) "Stack is empty.", ""
    end if

    ! clean up

    if (call_stat == BASE_OP_SUCCESS) then
        this%number_of_nodes = 0
        nullify (this%top)
        nullify (this%bottom)
    end if

contains

recursive subroutine Destroy_worker (current_ptr, &
    return_stat)

    ! Note that return_stat is intent (in out) to
    ! allow retention of a failure at any call.

    type (base_node_t), intent (in out), pointer :: &
    current_ptr

integer, intent (in out) :: return_stat
integer :: dealloc_stat
logical :: last_node

! recursive calls to the bottom of the stack
if (associated (current_ptr%next_node)) then
   last_node = .false.
   call Destroy_worker (current_ptr%next_node, &
                        return_stat)
else

! deallocate the bottom
last_node = .true.
deallocate (current_ptr, stat=dealloc_stat)
if (dealloc_stat /= 0) then
   return_stat = BASE_ALLOC_ERROR
else
   return_stat = BASE_OP_SUCCESS
end if
end if

! deallocate backing out of recursive calls
if (.not. last_node) then
   deallocate (current_ptr, stat=dealloc_stat)
   if (dealloc_stat /= 0) then
      return_stat = BASE_ALLOC_ERROR
   else
      return_stat = BASE_OP_SUCCESS
   end if
end if
end subroutine Destroy_worker
end subroutine Destroy

function Empty_stack (this) result (return_value)
   class (base_stack_t), intent (in) :: this
   logical :: return_value

return_value = .not. associated (this%top)
end function Empty_stack

subroutine Get_stack (this, object)

! Purpose: Return the first item (not node) in the
! list without removing it.

class (base_stack_t), intent (in) :: this
class (*), intent (out), allocatable :: object
