```
... other components
contains
! ... procedure binding statements
end type widget_t
...
```

```
contains
! module procedures
end module Widget.mod
```

```
module Widget_list_mod
use Widget.mod, only : widget_t
implicit none
private
```

```
type, public :: widget.node-t
private
type (widget.t) :: widget
type (widget.node-t), pointer :: &
next.widget.ptr => null()
! ... other components
contains
! ... procedure binding statements
end type widget.node-t
...
```

```
contains
! module procedures
end module Widget.list.mod
```

```
module Assembly.mod
use Widget.list.mod, only : widget.node.t
implicit none
private
```

```
type, public :: assembly.t
private
type (widget.node.t), allocatable :: widget.lists (:)
! ... other components
contains
procedure :: Get.no.of.lists
! ... other procedure binding statements
end type assembly.t
...
```

```
contains
elemental function Get.no.of.lists (this) &
result (ret.val)
class (assembly.t), intent (in) :: this
```