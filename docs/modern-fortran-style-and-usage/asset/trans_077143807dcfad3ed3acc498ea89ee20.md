

这是少数几个函数可以安全返回指针的情况之一。没有可能导致内存问题的所有权问题。

## 11.2 创建、构造、初始化和赋值

### 创建

对象可以以多种方式创建。第 7.1 节包含同样适用于内置类型和派生类型对象的规则。在本节中，我们将重点放在派生类型对象上。创建对象的最基本方法是简单的标量或数组声明。

```
type(object_t) :: object_1, obj_vector(100)
type(object_t), target :: obj_tar, obj_mat3tar(:, :)
! object is created by an assignment or an allocation
type(object_t), allocatable :: object2, obj_mat2(:, :)
! object may be created by an allocation (but may
! be associated with a previously created object)
type(object_t), pointer :: obj_p, obj_mat_row_p(:, :)
```

对象也可能以不明显的方式创建。函数的返回值可以是派生类型。带有 intent (out) 的过程参数也会创建对象。同样，涉及对象的表达式也可以创建临时对象。

### 构造

与其他面向对象语言不同，Fortran 不支持用户定义的构造函数，即在以任何方式创建派生类型对象时自动执行的过程。派生类型规范中组件的可选默认初始化是自动初始化对象的唯一途径。Fortran 确实有所谓的“结构构造函数”。这些将在下一节关于初始化的内容中解释。尽管它们被称为构造函数，但从严格的面向对象意义上讲，它们并不是真正的构造函数，因为它们不会在每次创建对象时自动执行；相反，必须在需要执行的每个位置将其显式写入代码中。

### 初始化，第 1 部分：组件初始化

以下规则适用于在定义中初始化派生类型的组件：

- 136. 尽可能在定义中初始化派生类型的组件。始终将指针组件初始化为 null()。

每当派生类型变量进入作用域，即被创建时，其组件将采用其定义中可选指定的值（参见规则 137）。例如，如果子程序有一个派生类型的虚拟参数，其 intent 为 intent (out)，并且该类型的任何组件在

```
type vector_t
 ! set all components of origin = 0.0
 real, dimension(3) :: origin = 0.0, &
  dir_cosines = [1.0, 0.0, 0.0]
 real :: vec_len = 0.0
end type vector_t
```

中初始化，则在带有以下接口的程序入口时，虚拟参数 ret_value 的组件值将按定义中指定的方式初始化：

```
subroutine Init_vector (origin, components, ret_value)
 real, dimension(3), intent (in) :: origin, components
 type (vector_t), intent (out) :: ret_value
end subroutine Init_vector
```

### 137. 在参数化派生类型的定义中初始化所有派生类型参数。

在定义参数化派生类型时，初始化长度和 kind 类型参数。下面是一个包含文本标签的类型示例。类型参数和组件都已初始化（参见规则 136）。

```
integer, parameter :: MAX_LENGTH = 80
type, public :: label_t (text_j, text_k, loc_k)
 integer, len :: text_j = MAX_LENGTH
 integer, kind :: text_k = kind ("a"), &
  loc_k = selected_int_kind(3)
 character (len=text_j, kind=text_k) :: text = ""
 integer (kind=loc_k) :: location (2) = 0
end type label_t
```

### 初始化，第 2 部分：结构构造函数

结构构造函数可用于在声明中初始化变量，并在表达式中创建无名对象。但是，与第 1 部分中描述的行为不同，结构构造函数仅在它们（即构造函数）在代码中显式指定时才初始化派生类型组件。

下面是两个使用结构构造函数初始化数据的示例：第一个是名为 blood_cells 的 cell_t 类型数组，第二个是名为 us_flag_colors 的 color_t 类型变量。赋值语句右侧的每个无名表达式，例如 cell_t ("red") 和 colors_t ("red")，也都是结构构造函数。

```
! initialization in a declaration.
type(cell_t) :: blood_cells(2) = &
[cell_t("red"), cell_t("white")]

! initialization in an assignment.
type(colors_t), allocatable :: us_flag_colors(:)
...
us_flag_colors = [colors_t("red"), &
colors_t("white"), colors_t("blue")]
```

### 138. 始终在结构构造函数中使用关键字。

在派生类型结构构造函数中使用关键字，可以覆盖类型定义中给组件的初始值。它允许派生类型定义在程序开发和维护过程中发生变化，包括其内容（组件）及其顺序，而不会影响现有代码。下面是一个包含多态派生类型（参见第 11.5 节）的简短程序。首先，定义两个类型，各自在自己的模块中。随后是一个使用结构构造函数的简短程序：

### 示例 11.1：程序 Comp_name

```
module Position_mod
implicit none
private

type, public :: pos_t
real :: xy_coords(2) = 0.0
contains
procedure :: Get_coords
end type pos_t

contains

function Get_coords(this) result (ret_vals)
class(pos_t), intent(in) :: this
real (kind(this%xy_coords)) :: ret_vals(2)

ret_vals = this%xy_coords
end function Get_coords
end module Position_mod

module Pixel_mod
use Position_mod, only : pos_t
implicit none
private
public :: BLACK, GRAY, WHITE
```

```fortran
integer, parameter :: &
MAX_LEVEL = 256, GRAY_LEVEL = MAX_LEVEL / 2
integer, parameter :: &
BLACK = 0, GRAY = GRAY_LEVEL, WHITE = MAX_LEVEL

type, public, extends (pos_t) :: pixel_t
integer :: rgb(3) = BLACK
contains
procedure :: Get_rgb
end type pixel_t
```

```fortran
contains
function Get_rgb (this result (ret_vals))
class (pixel_t), intent (in) :: this
integer (kind=kind (this%rgb)) :: &
ret_vals(size (this%rgb))
ret_vals = this%rgb
end function Get_rgb
end module Pixel_mod
```

```fortran
program Comp_name
use Position_mod, only : pos_t
use Pixel_mod, only : GRAY, pixel_t
implicit none

integer, parameter :: I_ROWS = 10, I_COLS = 10
type (pixel_t), allocatable :: pixels(:, :)
type (pos_t) :: loc
integer :: alloc_stat

allocate (pixel_t :: pixels(I_ROWS, I_COLS), &
stat=alloc_stat)
if (alloc_stat == 0) then

! two structure constructors with keywords:
! use name of the parent type in pixel_t.
! override default rgb component.
loc = pos_t (xy_coords=[5.3, -4.2])
pixels = pixel_t (rgb=GRAY, pos_t=loc)

print *, "rgb = ", pixels(1, 1)%rgb
print *, "xy_coords = ", pixels(1, 1)%xy_coords
else
print *, "allocation problem"
stop
end if

end program Comp_name
```

### 139. 在声明参数化派生类型以及使用结构构造函数初始化它们时，始终使用关键字指定类型参数的值。

Fortran 2003 标准规定了声明派生类型时使用的类型参数顺序。对于非扩展类型，该顺序为定义中类型参数的顺序。对于扩展类型，顺序首先是父类型的类型参数，然后是子类型的类型参数，两者均按其各自定义中指定的顺序排列。为避免混淆，请使用关键字指定值。下面是这样的类型 temp_grid_t 的定义：

```fortran
integer , parameter :: SP = selected_real_kind(6, 37)
integer , parameter :: DP = selected_real_kind(15, 307)
integer , parameter :: DEF_COLS = 20, DEF_ROWS = 20
```

```fortran
type temp_grid_t (prec , cols , rows)
    integer , kind :: prec = SP
    integer , len :: cols = DEF_COLS, rows = DEF_ROWS
    real (kind=prec) :: temperatures(rows , cols) = 1.0
end type temp_grid_t
```

当 temp_grid_t 类型的数据对象通过进入作用域来初始化时，其组件和类型参数将采用类型定义中指定的默认值。可以覆盖长度类型参数（仅限长度）的默认值，可以在声明中或使用结构构造函数来实现，如下面的两个示例所示：

```fortran
! declaration
type (temp_grid_t (cols=40, rows=40)) :: temp_grid_1
...
! structure constructor
type (temp_grid_t) :: temp_grid_2
temp_grid_2 = temp_grid_t (cols=40, rows=40) &
       (temperatures = 100.0)
```

### 140. 对于需要大量初始化的派生类型，考虑使用用户定义的结构构造函数。

Fortran 2003 引入了为需要更广泛初始化的对象覆盖默认结构构造函数的功能。例如，对象可能需要从数据文件中读取一些元素，因此可以编写一个过程并在对象创建后显式调用它。这是通过创建一个名称与派生类型相同但接口与默认构造函数的接口明确不同的通用函数来完成的。

例如，下面是一段代码。它包含一个需要由子程序初始化的类型。与显式调用例程不同，一个逻辑

