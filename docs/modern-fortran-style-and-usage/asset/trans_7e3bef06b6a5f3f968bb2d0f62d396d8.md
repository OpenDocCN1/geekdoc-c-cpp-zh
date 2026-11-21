

编译。预处理 Fortran 不是编译过程的标准阶段；它通常在工具（如 make 实用程序）使用的规范文件中指定，以自动化构建过程。

虽然 Fortran 本身的改进使得某些预处理器用途已过时，但使用它们复制代码仍然很普遍。预处理减少了手动编辑复制代码时可能出现的错误。从负面来看，代码乍一看可能更难理解。更严重的问题是，错误消息和诊断有时会指向预处理后代码中的位置，而不是原始代码。预处理还带来了预测并创建所有所需特定过程的挑战。当有大量不同类型、种类和秩的虚拟参数组合时，这可能导致特定例程数量激增。必须小心设计例程以尽量减少此问题。

常用的两种预处理器是：C 语言预处理器和 Fortran CoCo（条件编译）预处理器。我们描述后者，并举例说明前者。

## 131. 通过 CoCo 使用预处理器自动生成泛型代码。

从 Fortran 95 标准开始，就有可选预处理器的规范可用。预处理器规范主要是为条件编译而设计的，即针对需要针对不同环境以不同方式编译的代码段。例如，处理 Unix 和 Windows 文件命名约定之间差异的机器相关代码，可以使用类似 Fortran 的语法编写。在编译时，可以指示预处理器向编译器提供适当的代码版本。标准定义的预处理器通常称为 CoCo（发音为“cocoa”）。

CoCo 的增强版本可公开获取（参见参考文献 [19]）。这个扩展版本允许通过宏设施进行文本替换，这使其适用于执行泛型代码复制。它的用法与下一条规则中描述的 C 处理器类似，详情请参阅参考文献。

## 132. 通过 C 语言预处理器使用预处理器自动生成泛型代码。

C 语言预处理器通常用于条件编译、名称替换和代码复制（参见参考文献 [46]）。编译器供应商有时会提供 Fortran 特定的变体，因为 Fortran 和 C 共有的一些语法在含义上存在冲突。例如，// 是 Fortran 中字符串连接的运算符，但在 C99 中它开始一个行内注释。该变体略微限制了预处理器，以使其对 Fortran 代码更友好。某些 C 预处理器接受“传统”选项，这比严格的 ANSI C 模式对 Fortran 代码也更友好。

C 预处理器基于宏替换运行。它区分大小写。约定是对预处理器需要通过宏替换替换的单词使用大写。首先，要替换的代码放在其自己的文件中。以下是示例。该文件称为 scan-generic.inc：

```
function SPECIFIC_NAME (array) result (res)
   SPECIFIC_TYPEKIND, intent (in) :: array (:)
   SPECIFIC_TYPEKIND :: res(size (array, dim=1))

SPECIFIC_TYPEKIND, parameter :: zero = 0

integer :: i
   SPECIFIC_TYPEKIND :: carry
logical :: flip

carry = array(1)
res(1) = carry
do i = 2, size (array, dim=1)
   carry = SPECIFIC_OPERATOR(array(i), carry)
   res(i) = carry
end do
end function SPECIFIC_NAME
```

然后创建一个模块，可以通过预处理器运行。它使用 #define 指令为每个特定过程设置正确的名称、类型和种类以及操作来创建宏。泛型代码通过 #include 指令插入到每个特定例程中。然后使用 #undef 指令清除名称，以便可以为下一个特定例程重新定义它。泛型接口声明允许编译器在编译时选择正确的特定版本。

## 列表 10.2：模块 Scan_mod

```
module Kinds_mod
   implicit none
   integer, parameter :: DP = selected_real_kind (15, 300)
end module Kinds_mod

module Scan_mod
   use Kinds_mod
   implicit none

interface Scan_plus
   module procedure Scan_plus_real
   module procedure Scan_plus_dp
end interface

interface Scan_product
   module procedure Scan_product_real
   module procedure Scan_product_dp
end interface Scan_product
contains

! Plus scan
#define SPECIFIC_OPERATOR(a,b) (a + b)

#define SPECIFIC_NAME Scan_plus_real
#define SPECIFIC_TYPEKIND real
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

#define SPECIFIC_NAME Scan_plus_dp
#define SPECIFIC_TYPEKIND real(DP)
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

! Product scan
#define SPECIFIC_OPERATOR(a,b) (a * b)

#define SPECIFIC_NAME Scan_product_real
#define SPECIFIC_TYPEKIND real
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

#define SPECIFIC_NAME Scan_product_dp
#define SPECIFIC_TYPEKIND real(DP)
#include "scan_generic.inc"
#undef SPECIFIC_NAME
#undef SPECIFIC_TYPEKIND

end module Scan_mod
```

## 面向对象

在现代 Fortran 出现之前，该语言可被归类为严格的过程式语言，由子程序和函数构成。过程式程序可以被视为对这些过程的一系列调用，在其中执行所需的计算。另一方面，面向对象编程可以被视为独立实体之间的交互，其中计算是通过绑定到实体的过程（方法）发送和接收消息来执行的（参见参考文献 [8]）。

面向对象编程（OOP）是一种编程范式，强调构建对象以对相关数据进行分组。对象与相关过程分组并放入程序单元（模块）中，该模块从 Fortran 90 开始。Fortran 90 提供了有限的 OOP 功能，通常称为“基于对象”的编程。Fortran 2003 提供了额外功能，允许程序员使用面向对象技术进行编程。OOP 的一些关键特性是（a）实体构建为对象。所有对象都是通常称为“类”的东西的“实例”，Fortran 90 将其引入为“派生类型”。这些类型为类型数据及其过程定义模板。将数据放入派生类型称为“封装”。（b）过程称为“方法”。程序的执行是通过对象相互调用彼此的方法来进行通信。此过程称为“发送和接收消息”。在 Fortran 90 中，方法是通过编写模块过程创建的。Fortran 2003 通过引入类型绑定过程和过程组件（绑定到特定派生类型的方法）扩展了此功能。

Fortran 2003 引入语言的另外两种 OOP 技术，现在允许程序员编写符合 OOP 范式的代码，即“继承”和“多态”。通过继承，派生类型可以组织成类型层次结构。在 Fortran 中，这是通过从现有类型创建“扩展派生类型”或“后代”来完成的，后者称为“父类型”或“祖先”。这个新类型继承现有类型的数据和方法，并可以添加自己的数据和方法。多态是通过将对象声明为“类”来实现的。这样的对象可以采用其声明类型或该类型的任何后代的特性。

面向对象编程增加了创建可重用代码的可能性。Fortran 程序员习惯于将常用

