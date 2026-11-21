

Fortran 2008 的一项新功能适用于过程组件初始化，而 Fortran 2003 将其限制为 null() 内在函数。使用 Fortran 2008，您可以通过编写 transaction.t 的派生类型定义来初始化绑定，如下所示：

```
procedure (Print_type), pointer, private :: &
Print_ptr => Print_brief
```

### 145. 出于调试目的，为每个派生类型编写一个打印其组件的类型绑定过程。

您应该为每个派生类型编写一个打印其组件值的过程。Fortran 2003 引入了定义的派生类型输入/输出（DTIO），可用于编写打印派生类型组件的输出例程（参见规则 110）。

### 146. 为定义的赋值编写类型绑定子程序。

类型绑定过程的可访问性特征，以及绑定到它们的通用运算符或赋值（参见规则 142），使它们在定义的赋值中特别有用且更安全。它们应替代使用模块过程编写的用户定义结构构造函数（参见规则 140）。这些特征意味着，如果定义的赋值是类型绑定过程，则总会执行；如果两者都是相同的派生类型，几乎不可能发生变量对表达式的内在赋值。

本规则回到规则 141。在该规则中，定义的赋值是使用模块过程创建的。现在它是使用类型绑定过程创建的。类型 mesh.t 的定义现在如下：

```
module Mesh.mod
implicit none
private
type, public :: mesh.t
character (:), allocatable :: filename
integer, dimension (:), allocatable ::
pts, connects
logical :: init = .false.
contains
! no public access to the procedure.
private
procedure :: Mesh.t.assign
! public access to the assignment
generic, public :: assignment (=>) => Mesh.t.assign
end type mesh.t
```

有了这段代码，就可以编写如下赋值：

```
type (mesh.t) :: mesh.a, mesh.b
...
mesh.a = mesh.b
```

### 147. 为所有具有指针组件或在不再存在时需要特殊处理的派生类型提供终止子程序。

如章节介绍中所述，虽然 Fortran 不支持自动析构函数，但它支持用户定义的终止过程，在其他语言中通常称为析构函数。这些是类型绑定过程，程序会在派生类型对象不再存在时调用它们。终止过程允许您干净利落地处理具有非简单组件（如指向其他对象的指针、引用计数以及保留了打开数据文件等资源的对象）的对象。

当派生类型对象不再存在时，程序会自动调用类型绑定的终止子程序。为了防止内存泄漏和悬空指针，您应该编写一个处理所有派生类型指针组件的子程序。此外，需要特殊处理的组件（如表示需要关闭的打开文件的文件单元号）也应进行处理，以正确释放其资源。

引用规则 146 中展示模块 mesh.mod 和派生类型 mesh.t 的代码，我们为文件对象添加一个单元号组件。

```
type, public :: mesh.t
   integer :: unit_number = INVALID_UNIT
   character(*), allocatable :: filename
   integer, dimension(:,:), pointer :: pts, connects
   logical :: init = .false.
contains
   private
   ...
end type mesh.t
```

现在，当 mesh.t 类型的变量超出作用域且不再存在时，需要正确关闭文件。此外，还有两个指针组件需要处理。如果 mesh.t 类型的对象是可分配的，则在分配对象时只有 filename 会自动释放。以下代码会导致 filename 以及 mesh.t 被释放：但是，文件不会自动关闭，指针也不会自动释放。

```
type, allocatable :: mesh.t
...
deallocate (mesh.t, stat=alloc_stat)
```

在以下子程序 Mesh_generate 中，当变量 temp_mesh 在子程序退出时超出作用域时，temp_mesh 的任何组件都不会被释放，因为没有启动释放过程。

```
subroutine Mesh_generate (this)
    type (mesh.t), intent (in out) :: this
    type (mesh.t) :: temp_mesh
    ! code that allocates all components of variable
    ! ... temp_mesh and copies it on exit to argument this if
    ! ... there are no errors.
end subroutine Mesh_generate
```

为了确保文件始终关闭且组件被释放，您需要编写如下所示的终止器：

```
type, public :: mesh.t
    integer :: unit_number = INVALID_UNIT
    character (:), allocatable :: filename
    integer, dimension (:,:), pointer :: pts, connects
    logical :: init = .false.
contains
    private
    procedure :: Mesh.t.assign
    generic, public :: assignment (=) => Mesh.t.assign
    final, public :: Finalize => Final_mesh
end type mesh.t
```

```
contains
! finalizer
subroutine Final_mesh (this)
    type (mesh.t), intent(in out) :: this
    integer, parameter :: IO_MESSAGE_LEN = 80
    logical :: file_opened
    integer :: io_stat, dealloc_stat
    character (IO_MESSAGE_LEN) :: io_message
    if (associated (this%pts) ) &
        deallocate (this%pts, stat=dealloc_stat)
    if (associated (this%connects) ) &
        deallocate (this%connects, stat=dealloc_stat)
    inquire (unit=this%unit_number, opened=file_opened, &
        iostat=io_stat, iomsg=io_message)
    if (file_opened) close (this%unit_number, &
        iostat=io_stat, iomsg=io_message)
end subroutine Final_mesh
```

### 148. 了解发生终止的情况。

正如对象可能以不明显的方式创建一样，终止器也可能以不明显的方式被调用。标准列出了发生终止的七种情况以及两种发生情况取决于处理器的附加情况（参见参考文献 [399]）。

为了避免意外行为，程序员需要了解发生终止的三种较为不寻常的情况：

- 如果指针的目标具有终止器，则在释放指针时会终止目标。

```
type (mesh.t), target :: obj_mesh_t
type (mesh.t), pointer :: mesh_ptr
...
mesh_ptr => obj_mesh_t
...
deallocate (mesh_ptr, stat=alloc_stat)
```

- 如果派生类型对象具有终止器，并且它是具有 intent (out) 属性的子程序虚参对应的实际参数，则在进入子程序时会终止该对象。

在这里，规则 147 中子程序 mesh_generate 的参数 this 的意图被更改为 intent (out)。对 mesh_generate 的调用将引用对象 mesh_1 的终止器，如果文件 mesh_1%unit_number 已打开，则将其关闭：

```
subroutine Mesh_generate (this)
type (mesh.t), intent (out) :: this
end subroutine Mesh_generate
...
type (mesh.t) :: mesh_1
...
call mesh_generate (mesh_1)
...
```

- 另一种情况是内在赋值。在以下代码片段中，变量 obj_mesh_t 是 mesh.t 类型。虚参将在赋值之前被终止：

```
subroutine Mesh_generate (this)
type (mesh.t), intent (in out) :: this
...
type (mesh.t) :: obj_mesh_t
...
this = obj_mesh_t
end subroutine Mesh_generate
```

需要注意的是，当通过执行 stop 语句或遇到主程序单元的末尾来结束程序时，活动对象的终止不会发生。因此，如果对象需要终止，应显式调用终止过程。

## 11.4 继承

### 149. 对 Has-A 关系使用类型包含，对 Is-A 关系使用类型扩展。

从其他对象构建对象时，有两种基本技术：类型包含和类型扩展。第一种，类型包含，自 Fortran 90 起即可用，是其“基于对象”编程模型的一个特性。第二种，类型扩展，是 Fortran 2003 引入的一个更强大的特性。

**[类型包含]** 当对象嵌套在派生类型中时，会发生类型包含。类型包含代表从包含对象的角度来看的“有一个”关系。包含的对象是派生类型的组件。下一个代码中定义的两个类型，photograph.t 和 organism.t，演示了这一点：

```
module Photograph.mod
implicit none
private

type, public :: photograph.t
  character(:), allocatable :: mesh_file
contains
  procedure, private :: Photograph_t_print
  generic :: Print => Photograph_t_print
end type photograph.t

contains
  subroutine Photograph_t_print (this)
    class (photograph.t), intent (in) :: this

    print * , "Photo in file: " // trim (this%mesh_file)
  end subroutine Photograph_t_print
end module Photograph.mod
```

```
module Organism.mod
use Photograph.mod , only : photograph.t
implicit none
private
```

