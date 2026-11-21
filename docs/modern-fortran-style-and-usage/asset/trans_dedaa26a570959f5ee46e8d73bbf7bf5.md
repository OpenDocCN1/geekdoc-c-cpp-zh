

## 82. 使用指针创建动态数据结构.

您应使用指针创建标准的、可能是自引用的动态数据结构，例如链表、树和队列。以下是可用于创建整数链表的两个派生类型示例（参见规则 85）：

```
type, private :: int_node_t
   integer :: int_value
   type (int_node_t), pointer :: ptr_next_node => null()
end type int_node_t

type, public :: int_linked_list_t
   private
   type (int_node_t), pointer :: first_node => null()
end type int_linked_list_t
```

## 83. 使用指针访问数组节并形成嵌套派生类型的组件数组.

众多数值方法使用数组节进行代数运算。您可能会发现使用指针指向这些节很有用。以下是使用高斯消元法求解线性方程组的部分代码（参见参考文献 [77]）。此处未显示所有代码，也未显示您可能希望包含的检查。

```
subroutine Gauss_solve (c_mat, rhs, x)
   real, intent(in) :: c_mat(:, :)
   real, intent(in) :: rhs(:)
   real, intent(out) :: x(:)
   integer :: n_eqns, i_piv, j_targ
   real :: factor
   real (kind=kind (c_mat)), pointer :: piv_ptr(:), &
      targ_ptr(:)

   n_eqns = ubound (c_mat, dim=1)
   ! loop through the pivot equations
   eqn_loop: do i_piv = 1, n_eqns - 1
      ! for all rows below the pivot equation:
      ! 1) determine the multiplication factor.
      ! 2) point at a section of pivot row
      !    and a section of the target row.
      ! 3) subtract.
      do j_targ = i_piv + 1, n_eqns
         factor = c_mat(j_targ, i_piv) / c_mat(i_piv , &
            i_piv)
         piv_ptr => c_mat(i_piv , i_piv + 1: n_eqns)
         targ_ptr => c_mat(j_targ , i_piv + 1: n_eqns)
         targ_ptr = targ_ptr - factor * piv_ptr
         rhs(j_targ) = rhs(j_targ) - factor * rhs(i_piv)
      end do
   end do eqn_loop
end subroutine Gauss_solve
```

指针还可用于创建指向派生类型组件的快捷方式，尤其是当它们嵌套较深时。以下是一段代码，其中指向整数邮政编码数组的指针被格式化：

```
subroutine Sort_mailing (employees)
   type (employee_t), intent(in), target :: employees(:)
   integer, pointer :: codes_ptr(:)
   ...
   codes_ptr => employees%address%post_code
   ...
end subroutine Sort_mailing
```

请注意，也可以使用 associate 构造（参见规则 39）。

## 84. 当需要保持实际参数的数组边界时，使用指向数组的虚拟参数.

将数组作为参数传递给子程序时，除非下界为 1，否则调用中不会保持实际参数的上界和下界。但是，传递指针时，会保持下界和上界。以下代码显示了子程序的接口及其引用；子程序中虚拟参数 array_1 的下界和上界将分别为 1 和 21。

```
interface
   subroutine Sub_a (this, array_1)
      type (element_t), intent(in out) :: this
      real, dimension(:), intent(in) :: array_1
   end subroutine Sub_a
end interface
...
type (element_t) :: elem_1
real :: velocities(-10: 10)
call Sub_a (elem_1, velocities)
```

如果将 Sub.a 的接口更改为第二个参数是指向数组的指针，则代码和引用如下：

```
interface
   subroutine Sub_a (this, array_1)
      type (element_t), intent(in out) :: this
      real, pointer, intent(in) :: array_1(:)
   end subroutine Sub_a
end interface
...
```

```
type (element_t) :: elem_1
real, target :: velocities(-10: 10)
real, pointer :: velocities_ptr
velocities_ptr => velocities
call Sub_a(elem_1, velocities_ptr)
```

虚拟参数 array_1 将保留实际变量 velocities_ptr 的边界，即下界为 -10，上界为 10（参见规则 61）。

## 85. 如有需要，通过定义带有单个组件的补充派生类型来创建指针数组.

在某些类型的数据结构中，例如树结构，如果使用指针数组，可以更高效地执行操作。Fortran 不具备创建此类数组的能力；您只能像以下语句一样声明指向数组的指针：

```
integer, pointer :: ptr_int(:)
```

要创建指针数组，请定义一个包含您希望指向的类型的单个组件的派生类型。以下是可用于二叉树的派生类型：

```
type, public :: node_t
   type (node_t), pointer :: left_child => null()
   type (node_t), pointer :: right_child => null()
   type (node_t), pointer :: parent => null()
end type node_t
```

要创建 node_t 类型的指针数组，首先定义一个新类型。然后按以下方式定义 node_t 类型的指针数组：

```
type, public :: p_node
   type (node_t), pointer :: a_node
end type p_node
...
type (p_node) :: node_ptr_array(NUM_OF_ARRAYS)
```

## 86. 避免为包含指针组件的派生类型虚拟参数分配 intent (out) 属性.

此规则是规则 53 的更严格形式。这是因为，将 intent (out) 分配给包含任何级别指针组件的派生类型虚拟参数，如果在组件定义中将指针组件置空，很容易导致内存泄漏。

以下代码概述了两个派生类型，各自位于自己的模块中。第一个定义了 photograph_t，其组件是包含照片的文件名以及用于执行名称定义赋值的类型绑定过程。第二个是描述动物的模块。

其一个组件是指向 photograph_t 类型对象的指针。它还包含用于执行照片文件名定义赋值的类型绑定过程（参见第 11.3 节）。

```
module Photograph_mod
implicit none
private

type, public :: photograph_t
private
   character(len=:), allocatable :: file_name
contains
   procedure :: Photo_assign_name
   generic :: assignment(=) => Photo_assign_name
end type photograph_t

contains
subroutine Photo_assign_name (this, file_name)
   class (photograph_t), intent(out) :: this
   character(len=*), intent(in) :: file_name

   this%file_name = file_name
end subroutine Photo_assign_name
end module Photograph_mod
```

```
module Organism_mod
use Photograph_mod, only : photograph_t
implicit none
private

type, public :: organism_t
private
   real :: average_life = 0.0
   real :: average_mass = 0.0
   logical :: can_move = true.
   logical :: is_extinct = false.
   character(*), allocatable :: name_organism
   type(photograph_t), pointer :: image => null()
contains
   procedure :: Organism_assign_name
   generic :: assignment(=) => Organism_assign_name
end type organism_t
contains
subroutine Organism_assign_name (this, file_name)
   class (organism_t), intent(out) :: this
   character(len=*), intent(in) :: file_name
   integer :: alloc_stat

   if (.not. associated (this%image)) then
      allocate (photograph_t :: this%image, &
                stat=alloc_stat)
      if (alloc_stat == 0) then
         this%image = file_name
      else
         print *, "allocation problem"
      end if
   end if
end subroutine Organism_assign_name
end module Organism_mod
```

以下代码片段将导致调用 Organism_assign_name。

```
type (organism_t) :: aardvark
aardvark = "aardvark_bmp"
```

问题代码是子程序 Organism_assign_name 中分配给虚拟参数的 intent (out) 属性。程序将在赋值语句中调用此过程。如果这不是变量 aardvark 的第一次此类调用，执行此赋值将导致内存泄漏。进入子程序 Organism_assign_name 时，指针组件 image 将根据类型 organism_t 的定义被置空，因为意图参数是 intent (out)。如果没有其他指针与进入时 image 关联的 photograph_t 对象相关联，则对它的所有引用都将丢失。为避免此问题，意图需要设置为 intent (in out)。

更好的技术是编写一个最终过程，自动释放指针组件。如果虚拟参数具有 intent (out) 属性，并且子程序的相应实际参数是带有最终子程序的派生类型变量，则最终子程序将在调用子程序之前执行（参见规则 147）。

## 87. 不要对指针赋值使用定义赋值.

可以使用定义赋值来覆盖指针赋值（=>）。以下代码是前一条规则代码的轻微修改。在此，我们展示差异。

在子程序 Photo_assign_name 中，参数 file_name 的意图为 intent (in out)，符合前一条准则。

```
subroutine Photo_assign_name (this, file_name)
   class (photograph_t), intent(in out) :: this
   character(len=*), intent(in) :: file_name
   this%file_name = file_name
end subroutine Photo_assign_name

