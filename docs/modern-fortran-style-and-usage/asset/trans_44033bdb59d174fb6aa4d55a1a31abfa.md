

过程 Organism_assign_name 已重写为 Organism_assign_image。其第二个虚拟参数现在为 photograph.t 类型。

```
subroutine Organism_assign_image (this, image)
    type (organism.t), intent(in out) :: this
    type (photograph.t), intent(in), target :: image

    this%image => image
end subroutine Organism_assign_image
...
```

```
end module Organism.mod
```

在以下代码中，使用结构构造函数创建了一个 photograph.t 对象 aardvark_photo。执行第二个赋值语句将调用子程序 Organism_assign_image。

```
type (photograph.t) :: aardvark_photo
type (organism.t) :: aardvark

aardvark_photo = photograph.t("aardvark.bmp")
aardvark = aardvark_photo
```

这里的潜在问题是使用了赋值运算符。Fortran 标准规定，赋值语句的右侧只需在调用期间存在（参见参考文献 [39]）。因此，按当前写法，aardvark%image 可能指向一个临时对象，该对象会在程序转到下一条可执行语句时立即消失。在这种情况下，其与 aardvark_photo 的预期关联未能建立。与其使用赋值，不如调用子程序。

```
call Organism_assign_image (aardvark, aardvark_photo)
```

- **88. 在包含可分配分量的派生类型层次结构中，从父类型的分量开始分配，并按层次结构顺序进行；释放时按逆序进行。**

以下代码勾勒出三个模块的轮廓。第一个模块 Widget.mod 定义了名为 widget.t 的类型；第二个模块 Widget.list.mod 通过定义派生类型 widget.node.t 创建了 widget.t 对象的链表；最后一个模块 assembly.mod 定义了类型 assembly.t，其分量之一是此类链表的可分配数组。

```
module Widget.mod
    implicit none
    private

type, public :: widget.t
    private
    character(len=:), allocatable :: widget_name
```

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
type, public :: widget.node.t
private
type (widget.t) :: widget
type (widget.node.t), pointer :: &
next.widget.ptr => null()
! ... other components
contains
! ... procedure binding statements
end type widget.node.t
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
type, public :: assembly_t
private
type (widget.node.t), allocatable :: widget.lists (:)
! ... other components
contains
procedure :: Get_no_of.lists
! ... other procedure binding statements
end type assembly_t
...
```

```
contains
elemental function Get_no_of.lists (this) &
result (ret_val)
class (assembly.t), intent (in) :: this
```

```
integer :: ret_val
   ...
end function Get_no_of.lists

! other module procedures
end module Assembly.mod
```

当希望填充 widget.t 对象的链表并将其赋给类型 assembly.t 的分量 widget.lists 的某个元素时，需要从最包容的分量开始分配组件，在此例中即分量 widget.lists，并逐步分配到最不包容的分量，此处即类型 widget.node.t 的分量 next.widget.ptr。因此，第一次分配必须为：

```
type (assembly_t) :: wing
   ...
allocate (widget.node.t :: &
   wing%widget.lists(wing%Get_no_of.lists()), &
   stat=alloc_stat)
```

现在，在以下代码中，已分配的 widget.lists 数组的第一个元素被填充为包含两个小部件（aileron 和 flap）的列表。这里可以看到第二个、内部的分配，即小部件列表中下一个节点的指针。

```
type (widget.t) :: aileron, flap
associate (crnt_list => wing%widget.lists(1))
   crnt_list%widget = aileron
   allocate (widget.node.t :: &
      crnt_list%next.widget.ptr, stat=alloc_stat)
   if (alloc_stat == 0) &
      crnt_list%next.widget.ptr%widget = flap
end associate
```

释放时，需要按逆序进行：首先，释放对象 wing 的可分配数组 widget.lists 中每个元素的所有节点，然后释放数组本身。

如果可以使用可分配变量来构建此数据结构，则一条针对最包容对象的简单释放语句将释放层次结构中的所有组件。因此，如果类型 Widget.t 和 assembly.t 的指针组件可以更改为可分配数组，则变量 wing 的所有组件将由以下语句中的最后一条释放：

```
type, public :: widget_list_t
   ...
type (widget.t), allocatable :: widgets(:)
   ...
```

```
end type widget_list_t

type, public :: assembly_t
...
type (widget_list_t), allocatable :: widget.lists(:)
...
end type assembly_t

deallocate (wing, stat=alloc_stat)
```

- **89. 为跟踪指针目标的所有者建立约定。**

多个指针可以关联到同一个指针目标。如果指针目标最初是通过 allocate 语句分配的，标准未指定任何“引用计数”或其他机制，以确保当所有指针都取消关联时，目标内存会被释放。Fortran 中没有“垃圾回收”。为了避免内存泄漏，程序员必须建立约定，明确代码的哪个部分负责释放目标。

在目标生命周期较短的代码区域中，例如在几行代码之内，目标可能通过同一个指针同时分配和释放，这非常明显。所有权很清晰。

相比之下，常见的情况是：目标在某个子程序中分配，然后沿调用链传递给另一个例程。目标的所有权可能被视为拥有对目标访问权限的最外层指针。

```
real, pointer :: input_data(:)
...
call read_routine (input_data)
call compute_routine (input_data)
deallocate (input_data, stat=alloc_stat)
```

处理更复杂情况的一种可能性是：当确实有多个指针同时关联到一个目标时，可以将目标设为私有模块变量，并定义一个伴随的模块变量来跟踪关联到目标的指针数量。然后，有纪律地使用用户编写的例程可以用于控制关联。

### 列表 7.2：模块 Global_target_mod

```
module Global_target.mod
implicit none
private
public :: Deallocate, Nullify, Pnt_at_glob_targ
! target & association counter. Neither public.
```

```
integer, pointer :: glob_targ(:) => null()
integer, protected :: i.ref_cnt = 0
```

```
interface Deallocate
module procedure Deallocate_ptr
end interface
```

```
interface Nullify
module procedure Nullify_ptr
end interface
```

```
contains
subroutine Deallocate_ptr (ptrnt_to_targ, return_stat)
integer (kind=kind (glob_targ())), intent (in out), &
pointer :: ptrnt_to_targ (:)
integer, intent (out) :: return_stat
enum, bind(C)
enumerator :: DEALLOC_ERR = 1, NO_ASSOC, BAD_ASSOC
end enum
integer :: alloc_stat, i_one_pass
return_stat = 0
! (Alternative : F2008, one_pass: block statement)
one_pass: do i_one_pass = 1, 1
! check association
if (i.ref_cnt == 0 .or. &
.not. associated (glob_targ)) then
return_stat = NO_ASSOC
exit one_pass
else if (.not. associated (ptrnt_to_targ, &
glob_targ)) then
return_stat = BAD_ASSOC
exit one_pass
end if
if (i.ref_cnt > 1) then
! further associations remain, only nullify
call Nullify (ptrnt_to_targ)
else if (i.ref_cnt == 1) then
! final association
call nullify (ptrnt_to_targ)
deallocate (glob_targ, stat=alloc_stat)
if (alloc_stat /= 0) return_stat = DEALLOC_ERR
end if
! (Alternative : F2008, end block one_pass statement)
```

