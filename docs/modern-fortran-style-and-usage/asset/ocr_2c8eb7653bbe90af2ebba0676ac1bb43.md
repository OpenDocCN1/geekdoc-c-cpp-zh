```
integer :: ret_val
   ...
end function Get_no_of.lists

! other module procedures
end module Assembly_mod
```

When you wish to populate a linked list of widget.t objects and assign it to an element of the component widget.lists of type assembly.t, you need to allocate the components beginning with the most inclusive component, which in this case is component widget.lists, and proceed to the least inclusive, which here would be the component next.widget.ptr of type widget.node.t. Therefore, the first allocation must be:

```
type (assembly.t) :: wing
   ...
allocate (widget.node.t :: &
   wing%widget.lists(wing%Get_no_of.lists()), &
   stat=alloc_stat)
```

Now, in the following code, the first element of the widget.lists array that was allocated is populated with a list of two widgets, aileron and flap. Here you can see the second, inner, allocation, which is the pointer to the next node in the widget list.

```
type (widget.t) :: aileron, flap
associate (crt_list => wing%widget.lists(1))
   crnt_list%widget = aileron
   allocate (widget.node.t :: &
      crnt_list%next.widget.ptr, stat=alloc_stat)
   if (alloc_stat == 0) &
      crnt_list%next.widget.ptr%widget = flap
end associate
```

When deallocating, you need to proceed in the reverse order: First, you would deallocate all nodes in each element of the allocatable array widget.lists of object wing, and then deallocate the array itself.

If it was possible to construct this data structure using allocatable variables instead, one simple deallocation statement, of the most inclusive object, would deallocate all components throughout the hierarchy. If, therefore, the pointer components of types Widget.t and assembly.t can be changed to allocatable arrays, all components of variable wing would be deallocated by the last of the following statements:

```
type, public :: widget_list_t
   ...
type (widget.t), allocatable :: widgets(:)
   ...
```