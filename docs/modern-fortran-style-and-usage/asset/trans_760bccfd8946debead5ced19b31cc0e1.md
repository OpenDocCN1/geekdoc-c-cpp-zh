

```
end do one_pass
end subroutine Deallocate_ptr
subroutine Nullify_ptr (ptrn_to_targ)
   integer (kind=kind (glob_targ)), intent (in out), &
      pointer :: ptrn_to_targ (:)
   nullify (ptrn_to_targ)
   i_ref_cnt = i_ref_cnt - 1
end subroutine Nullify_ptr
function Pnt_at_glob_targ () result (ptrn_to_targ)
   integer (kind=kind (glob_targ)), pointer :: &
      ptrn_to_targ (:)
   i_ref_cnt = i_ref_cnt + 1
   ptrn_to_targ => glob_targ
end function Pnt_at_glob_targ
end module Global_target_mod
```

## 90. 使用过程指针调用具有相同接口的不同子程序

Beginning with Fortran 2003, programmers can use procedure pointers. You use them to choose between two or more subprograms that have identical interfaces. In this rule, we discuss general procedure pointers and reserve that for derived-type procedure pointer components to Rule 144.

自 Fortran 2003 起，程序员可以使用过程指针。您可以使用它们在两个或多个具有相同接口的子程序之间进行选择。在本规则中，我们讨论一般过程指针，并将派生类型过程指针组件留给规则 144。

The language has long possessed a restrictive and unchecked method for accomplishing this task: You could pass the name of subprogram as an actual argument and then invoke the dummy argument in the called procedure. In the following snippet of code, written in FORTRAN 77 style, SUB1 and SUB2 are two different subroutines with the same interface, a single REAL dummy argument. The name of the subroutine passed as an argument to subroutine CALPRC depends of the value of an integer variable ICALL. Subroutine CALPRC invokes the subroutine whose name was passed to it in dummy argument SUBARG.

该语言长期以来一直拥有一种限制性且未经检查的方法来完成此任务：您可以将子程序名称作为实际参数传递，然后在被调用过程中调用虚拟参数。在以下用 FORTRAN 77 风格编写的代码片段中，SUB1 和 SUB2 是两个具有相同接口的不同子程序，具有一个 REAL 类型的虚拟参数。传递给子程序 CALPRC 作为参数的子程序名称取决于整数变量 ICALL 的值。子程序 CALPRC 调用通过虚拟参数 SUBARG 传递给它的子程序。

```
SUBROUTINE TOPPRC (ICALL)
   IMPLICIT NONE
   INTEGER ICALL
   EXTERNAL SUB1, SUB2
   IF (ICALL .LT. 0) THEN
      CALL CALPRC (SUB1)
   ELSE
      CALL CALPRC (SUB2)
   ENDIF
END
```

```
SUBROUTINE CALPRC (SUBARG)
    IMPLICIT NONE
    EXTERNAL SUBARG

    REAL A
    ...
    CALL SUBARG(A)
    ...
END
```

In the following code, procedure pointers are used to choose between two possible versions of a subprogram based on the value of a state variable debug_on. The standard permits the use of optional arguments in the interface; hence, the calls can be different even though the interfaces must be identical, and this is demonstrated.

在以下代码中，过程指针用于根据状态变量 debug_on 的值在子程序的两个可能版本之间进行选择。标准允许在接口中使用可选参数；因此，尽管接口必须相同，调用可以不同，这一点已得到演示。

### Listing 7.3: Program Proc_point_test

### 清单 7.3：程序 Proc_point_test

```
module Calc_mod
implicit none
private
public :: Calc_debug , Calc_normal , Calc_proc

! set up an interface to be used by the procedure
! statement that declares the procedure pointers.
interface
    function Calc_proc (real_arg , opt_format) &
        result (ret_val)
        real , intent (in) :: real_arg
        character (*) , intent (in) , optional :: opt_format
        real :: ret_val
    end function Calc_proc
end interface

contains

! two functions whose interfaces conform to the
! interface to Calc_proc.
function Calc_debug (arg1 , opt_format) &
    result (ret_val)
    real , intent (in) :: arg1
    character (*) , intent (in) , optional :: opt_format
    real :: ret_val
    ret_val = 0.0
    print * , "with debug"
    ...
end function Calc_debug
```

```
function Calc_normal (arg1, opt_format) &
result (ret_val)
real, intent (in) :: arg1

! not used, but must be present.
character (*), intent (in), optional :: opt_format
real :: ret_val
ret_val = 0.0
print *, "normal"
...
end function Calc_normal
end module Calc_mod
```

```
program Proc_point_test
use Calc_mod, only : Calc_debug, Calc_normal, &
Calc_proc
implicit none

! declare procedure pointer that points to
! procedures whose interface conforms to the
! interface of Calc_proc.
procedure (Calc_proc), pointer :: &
calc_func_ptr => null ()
real :: func_value = 0.0, real_arg = 0.0
integer :: i_two_pass
logical :: debug_on = .false.

do i_two_pass = 1, 2
if (debug_on) then
calc_func_ptr => Calc_debug
else
calc_func_ptr => Calc_normal
end if
select case (i_two_pass)
case (1)
func_value = calc_func_ptr (real_arg)
debug_on = .not. debug_on
case (2)
func_value = calc_func_ptr (real_arg, "(G15.8)")
end select
end do
end program Proc_point_test
```

The program output is:

normal
with debug

程序输出为：

normal
with debug

## 7.3 Dynamic Data Attributes

## 7.3 动态数据属性

### 91. Where possible and appropriate, use the intrinsic function kind in conjunction with the intrinsic conversion functions int , real , and cmplx when converting types.

### 91. 在可能且适当的情况下，转换类型时将内置函数 kind 与内置转换函数 int、real 和 cmplx 结合使用。

Several situations exist where it may be useful to use the kind intrinsic function in conjunction with intrinsic functions such as int , real , and cmplx . This can help clarify potential portability, scalability, or accuracy problems inherent in the default type conversion rules.

存在几种情况，将 kind 内置函数与 int、real 和 cmplx 等内置函数结合使用可能很有用。这有助于澄清默认类型转换规则中固有的潜在可移植性、可扩展性或准确性问题。

In arithmetic expressions involving mixed data types, the basic rule is that less precise types, meaning those with less precision or those requiring fewer storage units, are converted to the more precise type; they are “promoted.” The following code assumes that both the default integer kind and default real kind occupy four bytes of memory. The code defines two named constants using the intrinsic functions selected_int_kind and selected_real_kind . The integer kind corresponds to a single-byte integer; the real kind to double precision, requiring eight bytes of storage. The declaration of four variables, two integers, and two reals follow.

在涉及混合数据类型的算术表达式中，基本规则是精度较低的类型（即精度较低或所需存储单元较少的类型）会转换为更精确的类型；它们会被“提升”。以下代码假设默认整数类型和默认实数类型均占用四个字节的内存。代码使用内置函数 selected_int_kind 和 selected_real_kind 定义了两个命名常量。整数类型对应单字节整数；实数类型对应双精度，需要八个字节的存储空间。以下是四个变量（两个整数和两个实数）的声明。

```
! establish named constants for two non-default integers
! and one non-default real.

integer , parameter :: BYTE_1INT = selected_int_kind (2)
integer , parameter :: D_PREC = &
selected_real_kind (15, 307)

real :: x_def_real
real (D_PREC) :: y_doub
integer :: i_def_int
integer (BYTE_1INT) :: j_byte_int
```

The next section of code presents four mixed arithmetic expressions, with comments describing the promotions.

代码的下一部分展示了四个混合算术表达式，注释描述了提升过程。

```
! Promote i_def_int to default real
x_def_real + i_def_int

! Promote j_byte_int to default integer
j_byte_int * i_def_int

! Two expressions, each in parentheses,
! Promote result of the second to default real.
(x_def_real + i_def_int) * (i_def_int - j_byte_int)

! Promote result from default real to D_PREC.
y_doub = x_def_real + i_def_int
```

When kind type parameters were introduced in Fortran 90, an optional kind argument was introduced to the intrinsic functions that convert data types. It is possible to think of the conversions the program is performing in the previous expressions as implicit use of these conversion functions. Using them, the last expression would be:

当 Fortran 90 引入种类类型参数时，可选的 kind 参数被引入到转换数据类型的内置函数中。可以将前面表达式中程序执行的转换视为这些转换函数的隐式使用。使用它们，最后一个表达式将是：

```
y_doub = real (x_def_real +
&    real (i_def_int , kind=kind (x_def_real) ), &
&    kind=kind (y_doub))
```

You can override the default conversion behavior by using these conversion functions; when you do, use the kind function. Here, for example, the requirement is to add the truncated value of a real number to whole number m_int.

您可以通过使用这些转换函数来覆盖默认转换行为；这样做时，请使用 kind 函数。例如，这里的要求是将实数的截断值加到整数 m_int 上。

```
! No change required if kind of m_int is changed.
i_def_int = m_int + int (x_def_real , kind (m_int) )
```

There exists one type of conversion where you do not use the kind function. You may need to convert the type or the kind of an actual subprogram argument. In the following two lines, the real kinds WORK_PREC and SING_PREC are not the same:

存在一种转换情况不需要使用 kind 函数。您可能需要转换实际子程序参数的类型或种类。在以下两行中，实数种类 WORK_PREC 和 SING_PREC 不相同：

```
real (WORK_PREC) :: temperature
...
call Sub_1 ( real (temperature , kind=SING_PREC ) )
```

Another opportunity for using the kind function occurs in the case construct. Here is an example where the execution branches based on the type of line being processed.

使用 kind 函数的另一个机会出现在 case 构造中。以下是一个示例，其中执行根据正在处理的行的类型进行分支。

```
subroutine Process_line (this)
...
type (line_t), intent (in) :: this
...
select case (this%line_type)
case (SOLID)
...
case (DASHED)
...
case default
...
end select
...
end subroutine Process_line
```

Here, line_type is an integer component of type line_t, and SOLID and DASHED are named constants. The standard requires that all the case-selector entities, such as SOLID, be of the same type and kind as the case-expression, this%line_type. To ensure this, the case construct may be written:

在这里，line_type 是类型 line_t 的整数分量，SOLID 和 DASHED 是命名常量。标准要求所有 case 选择器实体（例如 SOLID）必须与 case 表达式 this%line_type 具有相同的类型和种类。为确保这一点，case 构造可以写成：

```
select case (this%line_type , kind=kind (SOLID))
   case (int (SOLID))
   ...
   case (int (DASHED))
   ...
   case default
end select
```

which allows for subsequent changes in the kind of the component line_type without requiring modification to the statements of the construct.

这样可以在以后更改分量 line_type 的种类，而无需修改构造中的语句。

There are several situations where explicitly using the conversion functions, even though they are not required, are worthwhile because they mark potential problem spots.

存在几种情况，即使不需要，显式使用转换函数也是有价值的，因为它们标记了潜在的问题点。

The first occurs when the program converts from a higher precision number to a lower precision one, that is, the data is “narrowed.” With floating-point numbers, the danger is, at best, a loss of precision; at worst, the generation of a floating-point overflow exception. Using the variables x_def_real and y_doub that were declared in the previous code, the following code will generate such an exception (see Section 13.3):

第一种情况发生在程序将高精度数字转换为低精度数字时，即数据被“收窄”。对于浮点数，危险最轻是精度损失；最严重是生成浮点溢出异常。使用前面代码中声明的变量 x_def_real 和 y_doub，以下代码将生成此类异常（参见第 13.3 节）：

```
real (D_PREC), parameter :: HUGE_DP = huge &
   (1.0_D_PREC)
y_doub = HUGE_DP
x_def_real = y_doub
```

It is best to signal to the reader that the program is executing a mixed-precision operation requiring converting a floating-point number, with the danger of raising an exception or losing precision, and to explicitly use the conversion function with the kind argument.

最好向读者表明程序正在执行需要转换浮点数的混合精度操作，存在引发异常或丢失精度的危险，并应显式使用带 kind 参数的转换函数。

```
x_def_real = real (y_doub , kind (x_def_real) )
```

A more egregious problem can occur when converting integer values. Using the variable j_byte_int that uses one byte of storage, the following code will not work, meaning the expected assignment will not be correct because the number on the right-hand side is too large to be expressed by a single-byte integer.

转换整数值时可能会出现更严重的问题。使用占用一个字节存储空间的变量 j_byte_int，以下代码将无法工作，这意味着预期的赋值将不正确，因为右侧的数字太大，无法由单字节整数表示。

```
i_def_int = 20000
...
j_byte_int = i_def_int
```

Making the problem worse, Fortran is silent with integers; no warning will be issued or exception raised, but the number will not be correct. To point out the potential problem, write this using the conversion function using the kind argument.

更糟糕的是，Fortran 对整数保持沉默；不会发出警告或引发异常，但数字将不正确。为指出潜在问题，请使用带 kind 参数的转换函数来编写此代码。

```
j_byte_int = int (i_def_int , kind (j_byte_int) )
```

