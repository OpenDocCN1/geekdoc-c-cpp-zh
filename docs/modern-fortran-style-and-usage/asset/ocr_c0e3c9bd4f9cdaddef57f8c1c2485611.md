```
allocate ( poly.alloc_var , source=pt.2d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly.alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly.alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if

! *Cmt=7: sourced allocation
allocate ( poly.alloc_var , source=pt.3d , &
   stat=alloc_stat )
if ( alloc_stat /= 0 ) then
   stop "allocation problem"
else
   call poly.alloc_var%Print
   write ( *, FA ) ""
   deallocate ( poly.alloc_var , stat=alloc_stat )
   if ( alloc_stat /= 0 ) &
      stop "deallocation problem, Demo "
end if
end program Type.bound.demo
```

# A.2 Unlimited.demo

# Listing 1.2: Program Unlimited.demo

```
module Base.object_mod
! Purpose: A module defining an abstract type that
! every derived type is extended from.
implicit none
private
type, abstract , public :: base.object_t
   contains
   procedure ( Print_type ), deferred :: Print
end type base.object_t
abstract interface
   subroutine Print_type (this)
```