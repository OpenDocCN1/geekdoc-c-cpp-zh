

内在类型 character 的命名常量也可用于格式说明。例如，如果程序经常打印一个字符串后跟一个整数，请为格式说明创建一个命名良好的命名常量，并在整个程序中使用它。

```fortran
character (len=*), parameter :: FRMT_STR_INT = "( a, i0 )"
integer, allocatable :: atoms(:)
write ( *, FRMT_STR_INT ) atoms = ", size ( atoms, dim=1 )
```

请注意，使用命名常量比使用格式语句更灵活。命名常量可以放置在模块作用域，因此可以被许多客户端共享。

## 78. 使用已知精确值设置数学常量。

从可信来源获取数学常量的值，而不是使用内在函数的结果。

例如，在 CRC 手册（参考文献 [78]）中查找 π，而不是使用 4.0 * tan⁻¹(1) 这样的表达式。通过在字面量中使用比变量精度多两位的数字，可以保证“最后一位”匹配，需取决于编译器的舍入模式。

```fortran
real (DBL_K), parameter :: PI = 3.14159265358979324_DBL_K
```

## 7.2 可分配和指针属性

可分配数组在 Fortran 90 中引入。增强其功能的需求是技术报告 TR 15581（参考文献 [31]）的推动力。该报告增加了将可分配属性赋予派生类型分量、函数结果和虚拟参数的能力。Fortran 2003 吸收了这些功能并增加了一些额外功能。

本节包含两个小节：第一小节包含可分配数组和标量的特性列表及相应说明，在大多数情况下，这些特性使其在行为和内存管理能力方面都优于指针。有些情况下必须使用指针或指针很有用；这些情况在第二小节中列出，并附带一些关于使用指针注意事项的规则。

### 7.2.1 可分配数据对象

可分配变量的分配只有一个所有者——声明该变量的过程或模块。当分配空间的所有者超出作用域时，分配会自动释放。与指针的关联不会改变所有权。事实上，试图通过指向它的指针释放可分配变量是非法的。分配空间的所有权可以通过 move_alloc 内在子程序更改。在这种情况下，只有新所有者可以显式释放空间。

## 79. 尽可能使用可分配变量而非数据指针。

### 局部可分配变量的自动释放

子程序局部的可分配变量在程序退出子程序时会自动释放，除非该变量具有 save 属性。这可防止“内存泄漏”。以下是一个类型定义，其分量表示粒子的初始条件：

```fortran
type, public :: start_conds_t
    real, dimension(3) :: coords, dir_cosines
end type start_conds_t
```

在以下代码中，程序分配了 start_conds_t 类型的可分配数组以及 real 变量的可分配数组 random_nums。程序用随机数填充后者，然后调用一个名为 Init_particles（未显示）的函数来初始化粒子数组的分量。当程序退出函数时，它会自动释放这两个可分配变量。

```fortran
function Comp_disp (no_of_particles) &
    result (return_value)
    integer, intent (in) :: no_of_particles
    real :: return_value

    type(start_conds_t), allocatable :: particles(:)
    real, allocatable :: random_nums(:, :)
    integer :: alloc_stat
    integer, parameter :: RAND_NUMS_PER_TYPE = 6

    allocate (start_conds_t :: &
        particles (no_of_particles), stat=alloc_stat)
    alloc1: if (alloc_stat == 0) then
        allocate (real :: random_nums(RAND_NUMS_PER_TYPE, &
            no_of_particles), stat=alloc_stat)
        alloc_check: if (alloc_stat == 0) then
            call random_seed ()
            call random_number (random_nums)
            particles = Init_particles (random_nums)
        else alloc_check
            ! ... code to handle allocation error
        end if alloc_check
    else alloc1
        ! ... code to handle allocation error
    end if alloc1
    ! ... code to compute return_value
! arrays, particles, and random_nums automatically
! deallocate on procedure exit.
end function Comp_disp
```

作用域为整个模块的可分配变量，即其声明位于将说明部分与模块过程分开的 contains 语句之前，当模块超出作用域时不一定以这种方式释放。标准规定此行为取决于处理器（参见参考文献 [39]）。如果希望如此，程序员有责任确保该数组在超出作用域时被释放。一个示例可能是被模块中多个子程序使用的可分配模块变量。在 Fortran 2008 中，所有此类变量默认都获得 save 属性。

在下一个示例中，一个模块包含一个派生类型的可分配数组，其中包含员工信息。它可能由模块的一个子程序填充，由第二个子程序排序，并由第三个子程序从中计算统计信息。模块的相关部分可能如下所示：

```fortran
module Employee_mod
implicit none
private
public :: ! ... list of public entities

integer, parameter :: MAX_NAME_LEN = 100

type, public :: employee_t
   character (MAX_NAME_LEN) :: full_name
   integer :: id_num
   real :: salary
end type employee_t

type (employee_t), save, allocatable :: work_data(:)
contains
   ... subprograms that reference work_data
end module Employee_mod
```

### 可分配派生类型分量的自动释放

在 Fortran 90 和 Fortran 95 中，动态调整派生类型分量大小的唯一方法是使用指针。随着 TR 15581（参见参考文献 [31]）的开发及其纳入 Fortran 2003，派生类型分量也可以声明为可分配。

可分配分量享有可分配变量的常规优势。也就是说，当你释放派生类型的可分配变量，且该类型在任何层级包含可分配分量时，所有此类分量都会自动释放。因此，如果你有一个当前已分配的 screen_t 类型可分配数组，以下程序在释放数组时也会释放 pixels 分量。

```fortran
type, public :: pixel_t
  private
  integer :: rgb(3) = 0.0
  ! ... other components
contains
  ! ... type-bound procedures
end type pixel_t
```

```fortran
type, public :: screen_t
  type (pixel_t), allocatable :: pixels(:, :)
  integer :: resolutions(2) = [1024, 768]
  real :: dimensions(2) = [0.1, 0.1]
contains
  ! ... type-bound procedures
end type screen_t
```

```fortran
type (screen_t), allocatable :: screens(:)
integer :: alloc_stat, num_screens

allocate (screen_t :: screens(num_screens), &
  stat=alloc_stat)
if (alloc_stat == 0) &
  allocate (pixel_t :: &
    screens%pixels(vert_resol, horiz_resol), &
    stat=alloc_stat)
! ... Code operating on variable screens and
! ... its components
! ... Then deallocate screens, which also deallocates
! ... screens%pixels.
deallocate (screens, stat=alloc_stat)
```

### 可分配标量和字符串长度

标量变量可以声明为可分配。可分配标量对于标量派生类型变量很有用，这些变量可能只在部分时间使用，但会占用大量内存。

```fortran
type (huge_type_t), allocatable :: scalar_huge_obj
```

字符串长度也可以是可分配的（参见规则 80）。在前一个示例中使用的 employee_t 派生类型中，可以对 full_name 分量使用以下声明以消除固定长度限制：

```fortran
type, public :: employee_t
  character(len=:), allocatable :: full_name
  ...
end type employee_t
```

