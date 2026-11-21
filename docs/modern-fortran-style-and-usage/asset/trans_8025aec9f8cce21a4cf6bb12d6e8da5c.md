

```
if (.not. this%Empty()) then
   call this%top%Get(object)
else
   write (*, F_TEXT_BLANK) " Stack is empty", ""
end if
end subroutine Get_stack
```

```
subroutine Pop_stack (this, return.object, &
   return_stat)

! Purpose: Get the top of the stack and remove it.

class (base_stack_t), intent (in out) :: this
class (*), intent (out), allocatable :: &
   return.object
integer, intent (out) :: return.stat

integer :: alloc_stat

type (base_node_t), pointer :: node_ptr

return.stat = BASE_OP.SUCCESS
stack_status: if (.not. this%Empty()) then

   ! Get the object. Reassociate top pointer and
   ! deallocate. Decrement node count.
   call this%top%Get(return.object)
   node_ptr => this%top%next_node
   deallocate (this%top, stat=alloc_stat)
   if (alloc_stat == 0) then
      this%top => node_ptr
      this%number_of_nodes = this%number_of_nodes - 1
   else
      return.stat = BASE_ALLOC.ERROR
   end if
else
   write (*, F_TEXT_BLANK) " Stack is empty.", ""
end if stack_status
end subroutine Pop_stack
```

```
subroutine Print_stack (this)
class (Base_stack_t), intent (in) :: this
type (base_node_t), pointer :: traverse.ptr

integer, parameter :: NODE.CHAR.WID = 15

character (len=NODE.CHAR.WID) :: node.num

integer :: i_nod

call this%Print_stack_status
stack_status: if (.not. this%Empty()) then
   traverse_ptr => this%top
   i_nod = 0
   do
      i_nod = i_nod + 1
      write (node.num, "(A, I0)") "Node ", i_nod
      write (*, FA) trim (node.num) // " "
      call traverse_ptr%Print
      traverse_ptr => traverse_ptr%next_node
      if (associated (traverse_ptr, this%bottom)) then
         write (node.num, "(A, I0)") "Node ", &
            i_nod + 1
         write (*, FA) trim (node.num) // " "
         call traverse_ptr%Print
         exit
      end if
   end do
else stack_status
   write (*, F_TEXT_BLANK) "Stack is empty", ","
end if stack_status
end subroutine Print_stack

subroutine Print_stack_status (this)
   class (base_stack_t), intent (in) :: this
   character (80) :: text

   write (*, F_TEXT_BLANK) "Stack status", "============"
   if (this%Empty()) then
      write (text, FA) "Stack is empty"
   else
      write (text, "(A)") " The stack has " // &
         this%Count(1) // " nodes."
   end if

   write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_stack_status

subroutine Push_stack (this, object, return_stat)
   class (base_stack_t), intent (in out) :: this
   class (*), intent (in) :: object
   integer, intent (out) :: return_stat

   integer :: alloc_stat, call_stat
   type (base_node_t), pointer :: node_ptr

   call_stat = 0
   return_stat = BASE_OP.SUCCESS
   if (this%Empty()) then
      ! Empty stack, use top.
      allocate (base_node_t :: this%top, &
         stat=alloc_stat)
      if (alloc_stat == 0) then
         this%bottom => this%top
         nullify (this%bottom%next_node)
         call this%top%Put(object)
         call this%top%Print()
      else
         return_stat = BASE_ALLOC.ERROR
      end if
   else
      ! use temporary storage node.
      allocate (base_node_t :: node_ptr, &
         stat=alloc_stat)
      if (alloc_stat == 0) then
         call node_ptr%Put(object)
         node_ptr%next_node => this%top
         this%top => node_ptr
         nullify (this%bottom%next_node)
         call this%top%Print()
      else
         return_stat = BASE_ALLOC.ERROR
      end if
   end if
   ! Increment number of nodes.
   if (return_stat == BASE_OP.SUCCESS) &
      this%number_of_nodes = this%number_of_nodes + 1
end subroutine Push_stack
end module Base_stack_mod
```

```
module Key_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, public, extends(base_object_t) :: key_t
   integer :: key = 0
   character (:), allocatable :: key_name
contains
   procedure :: Print => Print_key_t
end type key_t

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"

contains

subroutine Print_key_t (this)
class (key_t), intent (in) :: this
character (80) :: text

write (*, F_TEXT_BLANK) "key_t", "======="
write (*, "(A, I0)") "key: ", this%key
if (allocated (this%key_name)) then
   write (text, FA) "key-name: " // &
      trim (this%key_name)
else
   write (text, FA) "key-name: unassigned"
end if
write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_key_t
end module Key_mod
```

```
module Simple_mod
use Base_object_mod, only : base_object_t
implicit none
private

type, public, extends(base_object_t) :: simple_t
   real :: real_comp = 0.0
   integer :: integer_comp = 0
contains
   procedure :: Print => Print_simple_t
end type simple_t

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"

contains

subroutine Print_simple_t (this)
class (simple_t), intent (in) :: this
character (80) :: text

write (*, F_TEXT_BLANK) "simple_t", "========"
write (text, "(A, T16, F0.8)") "real_comp: ", &
   this%real_comp
write (*, FA) trim (text)
write (text, "(A, T16, I0)") "integer_comp: ", &
   this%integer_comp
write (*, F_TEXT_BLANK) trim (text), ""
end subroutine Print_simple_t
end module Simple_mod
```

```
! Main program

program Unlimited_demo
use Base_object_mod, only : base_object_t
use Base_stack_mod, only : base_stack_t
use Key_mod, only : key_t
use Simple_mod, only : simple_t
implicit none

type (simple_t) :: simple
type (key_t) :: key
type (base_stack_t) :: stack
integer :: call_stat, i_node, integer_value
real :: real_value
complex :: cmplx_val
class (*), allocatable :: object
character (80) :: text
character (len=:), allocatable :: char_string

integer_value = 23
real_value = 14.5
cmplx_val = cmplx(10.5, -8.1)
char_string = "hello world"
call stack%Push(simple, call_stat)
call stack%Push(integer_value, call_stat)
call stack%Push(key, call_stat)
call stack%Push(real_value, call_stat)
call stack%Push(char_string, call_stat)
call stack%Push(cmplx_val, call_stat)
call stack%Print

do i_node = 1, stack%Count(1)
   call stack%Pop(object, call_stat)
   call Print_obj(object)
end do
call stack%Print_stack_status
contains

subroutine Print_obj (obj)
class (*), intent (in), allocatable :: obj

character (*), parameter :: FA = "(A)", &
   F_TEXT_BLANK = "(A, /, A)"
logical :: print_txt

print_txt = .true.
select type (obj)
class is (base_object_t)
   call obj%Print
   print_txt = .false.

type is (real)
   write (text, "(A, F0.8)") "real: ", obj
type is (integer)
   write (text, "(A, I0)") "integer: ", obj
type is (complex)
   write (text, "(A, 2(F0.8, 1x))") "complex: ", obj
type is (character(*))
   write (text, FA) "character: "// trim (obj)
class default
   write (text, FA) "Indeterminate type"

end select
if (.print_txt) write (*, F_TEXT_BLANK) trim (text), &
   ""
end subroutine Print_obj
end program Unlimited_demo
```

```
simple_t
========
real_comp: .00000000
integer_comp: 0

integer: 23
key_t
===
key: 0
key_name: unassigned

real: 14.50000000
character: hello world
complex: 10.50000000 -8.10000038
Stack status
============
```

```
The stack has 6 nodes.
```

```
Node 1:
complex: 10.5000000 -8.10000038
Node 2:
character: hello world
Node 3:
real: 14.5000000
Node 4:
key_t
=======
key: 0
key_name: unassigned
Node 5:
integer: 23
Node 6:
simple_t
=======
real_comp: .00000000
integer_comp: 0
complex: 10.5000000 -8.10000038
character: hello world
real: 14.5000000
key_t
key: 0
key_name: unassigned
integer: 23
simple_t
=======
real_comp: .00000000
integer_comp: 0
```

## 栈状态

栈为空

## 附录 B 规则列表

本附录为用户提供了本书中包含的所有准则的完整列表。它们按出现顺序列出，并按章节分组。每条规则所在的页码在规则后的括号中给出。

### 第 2 章 一般原则

- 1. 编写对读者和编译器都清晰的程序。(3)
- 2. 编写可以高效测试的程序。(4)
- 3. 编写可以适应不同问题规模的程序。(5)
- 4. 编写可重用的代码。(6)
- 5. 记录所有代码更改，保留所有代码修订的历史记录。(6)

### 第 3 章 格式约定

- 6. 始终使用自由源代码格式。(9)
- 7. 采用并使用一致的大小写规则。(10)
    - 7.1 全程使用小写。(11)
    - 7.2 将所有用户编写的过程名大写。(11)
    - 7.3 所有命名常数均使用大写字母。(12)
    - 7.4 所有数据实体的名称均以小写字母开头。(12)
- 8. 缩进代码时使用一致的空格数。(13)
- 9. 每次数据作用域变化时，增加源代码的缩进。(13)
- 10. 缩进所有控制结构内的代码语句块。(14)
- 11. 缩进命名结构后的所有代码，使名称突出。(15)
- 12. 考虑对块结构使用一种缩进，对语句续行使用另一种缩进。(15)

