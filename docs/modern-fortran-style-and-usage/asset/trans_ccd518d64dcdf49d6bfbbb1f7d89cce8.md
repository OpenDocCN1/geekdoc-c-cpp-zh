

一到五位数字的系列，配合 stop 语句使用。成功终止的默认退出状态为数字“0”。这允许 shell 脚本检测不同的终止情况并采取相应措施。

以下是一段显示错误终止的代码。其后是一个符合 POSIX 标准的 shell 脚本，展示如何通过问号（?）环境变量访问进程的退出状态：

```fortran
use ISO_FORTRAN_ENV, only : ERROR_UNIT

...

open (MYDATA_UNIT, file=DATA_FILE_NAME, status='old', &
     access='read', iostat=ioerr, iomsg=msgxt)
if (ioerr /= 0) then
   write (ERROR_UNIT,*) &
      'Error encountered opening: ', DATA_FILE_NAME
   write (ERROR_UNIT,*) ' message: ', trim (msgxt)
   stop 1
end if
```

```sh
# sh shell script to run the program
meltdown.sim
if [ $? = 0 ]; then
   echo Successful execution;
else
   echo Exit status was: $?;
fi
```

通常，将错误状态返回给过程的调用者，比中止程序更好。这允许调用者决定采取适当的措施。它还使过程更容易进行单元测试。示例：

```fortran
if ( present ( error_status ) ) then
   error_status = ERROR_CODE
   return
else
   write (ERROR_UNIT, *) "Procedure xyz: Error ..."
   stop 1
end if
```

## 打包规范

### 9.1 文件

- 120. 将每个程序单元放在单独的文件中。

Fortran 中的程序单元包括主程序、外部子程序、模块和子模块。将每个单元放在单独的文件中，可以使程序更易于维护。较短的文件通常编译速度更快。你可以更容易地在文件中定位不同的程序组件。当程序员团队协作开发项目时，较小的文件可以减少一个程序员的工作与其他程序员工作冲突的可能性。

将子模块放在与其父模块分开的文件中至关重要。这样做可以防止“编译级联”，即子模块实现的更改不必要地导致其他程序单元重新编译的现象（参见规则 124）。

- 121. 尽可能使用模块名、类型名、子程序名或程序名作为文件名。

此规则使程序更易于维护。如果你遵循规则 133 进行编码，并将每个派生类型放在其自己的模块中，同时在命名派生类型和包含它们的模块时选择使用附加到公共基名前缀或后缀，则这一点尤其适用。在这种情况下，根据基准名命名文件。例如，你可能有一个名为 pixel_t 的类型，定义在模块 pixel_mod 中，你可以将文件命名为 pixel_t.f03（参见第 4.2 节）。

### 9.2 外部过程

外部过程是指不驻留在模块中或是主程序内的内部过程的过程。除非使用接口块创建显式接口，否则不会定义显式接口。外部过程的示例包括较旧的 FORTRAN 77 代码以及用其他语言（如 C）编写的代码。

- 122. 将所有用户定义外部过程的接口块分组到一个或多个模块中。在引用这些外部过程的所有过程中使用这些模块。

使用此规则可以轻松更改接口。假设你有一个包含在其自身文件中的外部子程序：

```fortran
subroutine Sub_a (argi, argr)
    implicit none
    integer, intent (in) :: argi
    real, intent (in out) :: argr
    ... code to calculate argr
end subroutine Sub_a
```

在程序中调用 Sub_a 的每个位置（无论是从模块子程序还是从另一个外部过程调用），都应提供接口。一种方法是在调用单元的说明部分中包含一个接口块。

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    end interface
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

如果接口更改，所有此类接口块都必须相应更改。更好的方法是将所有此类接口块收集到模块中，并在需要时使用这些模块。模块将如下面的代码所示。这是打包外部过程库的首选方式。源代码放置在一个或多个文件中，并提供一个包含所有过程接口的模块。

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (argi, argr)
            integer, intent (in) :: argi
            real, intent (in out) :: argr
        end subroutine Sub_a
    ... additional blocks for other procedures
    end interface
end module Interface_mod
```

```fortran
subroutine Sub_b
    implicit none
    integer :: int1
    real :: real1
    use Interface_mod
    ...
    call Sub_a (int1, real1)
    ...
end subroutine Sub_b
```

- 123. 将外部过程的虚拟参数声明放在单独的文件中，然后使用 include 行将其包含在包含该过程的文件以及包含其接口块的每个文件中。

遵循此规则将防止你在修改过程本身的接口后，无意中忘记更改外部过程的接口块。

以下是一个包含在其自身文件 sub_a_args.f90 中的外部过程，随后是包含文件的内容：

```fortran
subroutine Sub_a (arg_1, arg_2)
    implicit none
    include "sub_a_args.f90"
    ...
end subroutine Sub_a
```

```fortran
! contents of file sub_a_args.f90
complex, intent (out) :: arg_1
real, intent (in), optional :: arg_2
```

提供接口的模块如下所示：

```fortran
module Interface_mod
    implicit none
    interface
        subroutine Sub_a (arg_1, arg_2)
            include "sub_a_args.f90"
        end subroutine Sub_a
        ... additional blocks for other procedures
    end interface
end module Interface_mod
```

### 9.3 子模块

模块是现代 Fortran 中用于分组高度相关的定义、全局可用变量和过程的基本特性。然而，在大型应用程序中会出现问题，因为模块为外部世界定义的接口与该接口的内部实现之间没有清晰的分隔。

一个问题是“编译级联”，即低级模块中不影响其过程接口的更改会触发许多依赖于该模块接口的程序单元的不必要的重新编译。更改可能只是修复注释行中的拼写错误，但仍可能发生大规模重新编译。

第二个问题是，有时希望以源代码形式分发接口，但将实际过程代码单独维护为外部过程。在这种情况下，为过程定义接口块。这里的问题是，接口块与实际过程之间没有关联。因此，接口在至少两个位置定义。开发人员必须警惕地保持多个文件同步，或以某种方式使用包含文件（参见第 9.2 节）。

ISO/IEC 技术报告 TR 17667，增强模块设施（参见参考文献 [32]）通过开发“子模块”解决了该问题。该 TR 作为 Fortran 2008 的一部分被纳入。子模块提供了一种清晰分离模块过程接口与其实现的方法。

- 124. 使用子模块分离模块过程的接口与其实现。仅在父模块中指定接口。

以下是一个定义数据类型 vector.t 并为该类型定义函数的接口块的模块：其后是包含函数 Comp.components 实际实现的子模块：

```fortran
module Vector_mod
implicit none
private
public :: Comp.components , UNIT.VECTORS, vector.t

type , public :: vector.t
real , dimension(3) :: origin = 0.0, &
dir.cos = [1.0, 0.0, 0.0], vec.len = 0.0
end type vector.t

interface
function Comp.components (this) result (ret.vals)
import :: vector.t
implicit none
type (vector.t), intent (in) :: this
real :: ret.vals(3)
end function Comp.components
end interface

type (vector.t), parameter, dimension(3) :: &
UNIT.VECTORS = &
[vector.t (vec.len=1.0), &
vector.t (dir.cos=[0.0, 1.0, 0.0], vec.len=1.0), &
vector.t (dir.cos=[0.0, 0.0, 1.0], vec.len=1.0)]
end module Vector_mod
```

