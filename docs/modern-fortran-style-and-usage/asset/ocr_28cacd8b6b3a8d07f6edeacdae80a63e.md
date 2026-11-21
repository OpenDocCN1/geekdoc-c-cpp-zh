```
import :: base_object.t
class (base_object.t), intent (in) :: this
end subroutine Print_type
end interface
end module Base.object.mod

module Base.node.mod
use Base.object.mod, only : base_object.t
implicit none
private

type, extends (base_object.t), public :: base_node.t
! *Cmnt-2: Unlimited polymorphic entity
class (*), allocatable :: object
type (base_node.t), pointer :: next.node => null ()
contains
procedure :: Get => Get.object
procedure :: Print => Print.object
procedure :: Put => Put.object
end type base_node.t
contains

subroutine Get.object (this, object)
! Purpose: Retrieve the object component.

class (base_node.t), intent (in) :: this
class (*), intent (out), allocatable :: object
integer :: alloc_stat

allocate (object, source=this%object, &
stat=alloc_stat)
end subroutine Get.object

subroutine Print.object (this)
use Base.object.mod, only : base_object.t
class (base_node.t), intent (in) :: this

! cannot use allocatable deferred-length character
! because text is used for internal write
! (see *Cmnt-4)
character (80) :: text
character (*), parameter :: FA = "(A)"
logical :: print_txt
```