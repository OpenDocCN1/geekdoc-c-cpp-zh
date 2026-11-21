

private

public :: Target_arg

! saved_int_ptr has the save attribute because
! it is initialized in its declaration;
! non_saved_int_ptr does not.
! Fortran 2008 stipulates that module variables
! have the save attribute.
integer, pointer :: saved_int_ptr => null()
integer, pointer :: non_saved_int_ptr
contains
subroutine Target_arg (i_targ)
integer, intent (in out), target :: i_targ
! loc_saved_ptr has the save attribute because
! it is initialized in its declaration;
! loc_non_saved_ptr does not.
integer, pointer :: loc_saved_ptr => null()
integer, pointer :: loc_non_saved_ptr
! In the first call to Target_arg, these
! references to the intrinsic function
! associated will work because both
! loc_saved_ptr and saved_int_ptr are
! initialized in the declarations as nullified.
! On subsequent calls, the references will not
! work if the actual argument of the most recent
! call did not have the target attribute.
if (associated (loc_saved_ptr)) then
print *, "loc_saved_ptr is ", loc_saved_ptr
else
print *, "loc_saved_ptr is not associated"
end if
if (associated (saved_int_ptr)) then
print *, "saved_int_ptr is ", loc_saved_ptr
else
print *, "saved_int_ptr is not associated"
end if
! this call to intrinsic function associated
! will always cause a problem. The variable
! loc_non_saved_ptr has a processor-dependent
! state on entry and, therefore, its use is
! unreliable.
if (associated (loc_non_saved_ptr)) then
  print *, "loc_non_saved_ptr is ", &
  loc_non_saved_ptr
else
  print *, "loc_non_saved_ptr is not associated"
end if

! this reference to associated will cause a
! problem in the first call to Target_arg
! because it is not initialized in its
! declaration.

! variable non_saved_int_ptr does not possess
! the save attribute, but it is a module
! variable.
! Subsequent calls to associated will cause
! a problem if it becomes undefined, by,
! for example, going out of scope, or if
! the actual argument in the most recent
! call did not possess the target
! attribute.

if (associated (non_saved_int_ptr)) then
  print *, "non_saved_int_ptr is ", loc_saved_ptr
else
  print *, "non_saved_int_ptr is not associated"
end if

saved_int_ptr => i_targ
non_saved_int_ptr => i_targ

i_targ = 98

loc_saved_ptr => i_targ
loc_non_saved_ptr => i_targ
end subroutine Target_arg
end module Proc_mod

### 57. 始终按以下顺序放置子程序参数：传递参数、intent (in out) 参数、intent (in) 参数、intent (out) 参数、可选参数。

默认情况下，过程指针分量和类型绑定过程的第一个参数都是一个类的对象。传递的实际参数必须是该类的类型之一，可以是基类型或从其扩展的类型（参见规则 149）。因此，将此类参数尽可能放在第一位是合理的（参见规则 152）。以下是结构梁模块的部分代码：

```
module Beam_mod
type beam_t
... components describing geometry, structural
... properties, material, etc.
contains
procedure :: Compute_deflection
end type beam_t
```

```
subroutine Compute_deflection (this, load, deflection)
class (beam_t), intent (in) :: this
type (load_t), intent (in) :: load
type (deflection_t), intent (out) :: deflection
! ...code to compute beam deflection.
end subroutine Compute_deflection
end module Beam_mod
```

第一个参数 this 默认具有传递属性。类型绑定过程 Compute_deflection 的调用方式如下所示代码：

```
type (beam_t) :: a_beam
type (load_t) :: load_1
type (deflection_t) :: deflection_1
call a_beam%Compute_deflection (load_1, deflection_1)
```

关于将可选参数放在末尾，带有一个可选参数的子程序接口如下：

```
subroutine Put_a (r_arg, i_arg1, i_arg_op)
real, intent (in out) :: r_arg
integer, intent (in) :: i_arg1
integer, intent (in), optional :: i_arg_op
end subroutine Put_a
```

对该子程序的调用（无论是否带有可选参数）将如下所示：

```
integer :: int1, int2
real :: real1
call Put_a (real1, int1)
...
call Put_a (r_arg=real1, i_arg1=int1, i_arg_op=int2)
```

如果在程序开发过程中需要向参数列表添加可选参数，应将其添加到末尾。这样，只有需要传递新参数的调用才需要修改。

```
subroutine Put_a (r_arg, i_arg1, i_arg_op, k_arg_op)
real, intent (in out) :: r_arg
integer, intent (in) :: i_arg1
integer, intent (in), optional :: i_arg_op, k_arg_op
end subroutine Put_a
```

! a new call to Put_a
call Put_a (r_arg=real1, i_arg1=int1, k_arg_op=int3)

! an old call to Put_a, which still works
call Put_a (real1, int1)

请注意，如果在所有过程调用中始终对所有可选参数使用关键字，则新的可选参数可以放置在非可选参数之后的任何位置。但是，如果存在不使用关键字的情况，则实际参数可能会被错误地传递给非预期的虚拟参数。如果之前的新调用未使用关键字编写，则参数 int3 会错误地传递给虚拟参数 i_arg_op：

```
call Put_a (real1, int1, int3)
```

以下代码片段摘自地球系统建模框架（ESMF）（参见参考文献 [23]），展示了一种可帮助避免此问题的技术。第一段代码显示了在实用模块中定义的具有公共访问权限的派生类型：

```
module ESMF_UtilMod
...
! define a derived type of public access
type ESMF_KeywordEnforcer
    private :: quiet
    integer :: keyword
end type ESMF_KeywordEnforcer
...
end module ESMF_UtilMod
```

在所有包含可选参数的子程序中，此类型的一个虚拟参数将必需参数与可选参数分隔开。下一段展示了此类子程序的接口：

```
use ESMF_UtilMod
...
subroutine ESMF_FieldRedistStore (srcField, dstField, &
    routehandle, factor, keywordEnforcer, &
    srcToDstTransposeMap, rc)
```

```
! input arguments
type (ESMF_Field), intent (in) :: srcField
type (ESMF_Field), intent (inout) :: dstField
type (ESMF_RouteHandle), intent (inout) ::
    routehandle
integer (ESMF_KIND_14), intent (in) :: factor
```

```
! must use keywords below
type (ESMF_KeywordEnforcer), optional :: &
    keywordEnforcer
integer, intent (in), optional :: &
    srcToDstTransposeMap (:)
integer, intent (out), optional :: rc
end subroutine ESMF_FieldRedistStore
```

尽管可以声明并传递 ESMF_KeywordEnforcer 类型的变量给此例程（因为该类型具有公共属性），但作为政策，从不这样做，因此，必须对接口中 keywordEnforcer 参数之后的所有参数使用关键字。以下是其中一个调用示例：

```
call ESMF_FieldRedistStore (src_field, dst_field, &
    route_handle, factor, &
    srcToDstTransposeMap = transpose_map, rc = rc_out)
```

### 58. 为所有具有可选属性的虚拟参数分配默认值。

与使用内置过程 present 来测试子程序是否存在具有 intent (in) 或 intent (in out) 属性的可选参数不同，应声明一个与其类型和种类兼容的局部变量。然后，在过程开始时，如果可选参数存在则赋予其值，否则赋予默认值，并在例程的其余部分使用该局部变量代替。

```
function Calc_val (this, arg_1, o_flg_1) &
    result (ret_val)
    type (object_t), intent (in) :: this
    real,
        intent (in) :: arg_1
    integer,
        intent (in), optional :: o_flg_1
    real :: ret_val
    integer (kind (o_flg_1)), parameter :: &
        DEFAULT_FLAG_1 = 0
    integer (kind (o_flg_1)) :: local_flag_1
    if (present (o_flg_1)) then
        local_flag_1 = o_flg_1
    else
        local_flag_1 = DEFAULT_FLAG_1
    end if
    !... code that may use local_flag_1
end function Calc_val
```

如果这是一个子程序而不是函数，并且参数 o_flg_1 的意图被赋予 in out 而不是 in，则还需要测试

