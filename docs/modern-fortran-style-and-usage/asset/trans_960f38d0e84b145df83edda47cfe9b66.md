

### 18. 不要使用“硬”制表符。

制表符（即“tabs”）可以通过一次按键在源代码中插入多列空白，是一种便捷的方式。然而，Fortran 标准并未规定制表符的使用。不同的环境和编辑器以不同方式显示和编译制表符。在一个编辑器中看起来排版良好的代码，在另一个编辑器中可能显示歪斜。有些编译器可能将制表符视为单个字符，而另一些编译器可能将其视为多个空白字符。在计算行长度限制以及制表符出现在字符常量中时，这会成为问题。请使用空格代替制表符，或设置编辑器在按下制表键时用等效数量的空格替换制表符。

## 3.5 语句和表达式

### 19. 考虑使用前置和号（&）标记延续行。

一些程序员可能更喜欢在延续行上放置可选的前置和号；这样做在沿左边缘向下阅读时会突出显示它们。作者所知的至少一个文本编辑器在换行代码行时会自动放置前置和号：

```
character(len=20), parameter :: line_strings(3) = &
& "first line of text", &
& "second line of text", &
& "third line of text "
```

使用前置和号的一种情况是，当你必须在旧的固定格式代码和更现代的自由格式代码中包含相同文本时。此时，前置和号允许你将新代码嵌入旧的固定格式代码中，可以直接嵌入，也可以使用 include 语句。将前置和号放在第 6 列，将后置和号放在第 72 列之后，如下所示：

```
character(len=20), parameter :: LINE_STRS(3) = ...&
& "first line of text", ...&
& "second line of text ", ...&
& "third line of text "
```

省略号（...）的点表示直到第 72 列的空白。此代码既可作为固定源形式编译，也可作为自由源形式代码编译。

你还应该注意，在将长字符常量拆分为多行时，需要使用前置和号：

```
error_message = "The velocity exceeds the turbulence&
& limit on the following blade sections :"
```

后置和号之后的空格以及前置和号之前的空格均不属于字符常量的一部分。在两个示例中，“turbulence”和“limit”两词之间只有一个空格。

作为替代方案，你可以使用连接运算符（//）：
```
error_message = "The velocity exceeds the turbulence" &
// " limit on the following blade sections"
```

### 20. 将每个程序语句单独放在一行上。

现在可以通过分号将多行代码放在同一行上。通常不推荐这样做。将每个编码语句（尤其是可执行语句）单独放在一行，有助于查看代码逻辑。在同一行上放置多个语句会使代码修改更加困难。在数据结构（如矩阵）的情况下，你可以做例外处理：将多行代码用分号放在同一行，反而能提高清晰度，如下面的旋转矩阵所示：

```
real , dimension(2 , 2) :: a, an
! ...
a(1 , 1) = cos(an) ; a(1 , 2) = -sin(an)
a(2 , 1) = sin(an) ; a(2 , 2) = cos(an)
```

### 21. 通常，避免在包含源代码的行末尾放置注释。

通常，注释的最佳位置是紧跟在所描述代码的前面。行末注释在编辑器中可能不可见，或者在打印代码时可能导致换行，从而破坏代码的逻辑排版布局。即使只标注一行，放在行末的注释有时也会构成一组同样注释的行的一部分，如下所示：

```
real (kind=double) , intent (in) :: real1 ! input args
character (len=*) , intent (in) :: char1 ! will not be
integer , intent (in) , optional :: int1 ! modified.
integer , intent (in out) :: int2 ! input arg
! will be
! modified.
```

如果参数 int1 或 int2 的意图发生更改，行末注释需要移动。

然而，对于需要简短注释的非常短的代码行，将注释放在行末可能是合适的。例如，在规则 109 中，代码包含以下三行。即使这三行需要作为一个块移动，这三个行末注释在逻辑上也会随之移动：

```
read (rep_unit , * , iostat=io_error) ! skip title
read (rep_unit , * , iostat=io_error_1) ! skip col , title
read (rep_unit , * , iostat=io_error_2) ! skip hyphens
```

## 3.6 符号和数字

### 22. 使用符号关系运算符，<, <=, /=, ==, >=, >，

在数学和科学的计算机语言中，使用表达数字之间关系的符号来取代由点分隔的旧式字母缩写是合适的。这样代码更接近数学表达。请使用此处的第一组三行代码，而不是第二组三行：

```
if (a <= b) ...
first_quad = x > 0.0 .and. y > 0.0
near_axis = abs (z) <= EPSILON
...
if (a .le. b) ...
first_quad = x .gt. 0.0 .and. y .gt. 0.0
near_axis = abs (z) .le. EPSILON
```

但是，请注意，逻辑数据类型的正确关系运算符是 .eqv. 和 .neqv。这些运算符在 FORTRAN 77 之前不存在。因此，发现一些编译器扩展了 .eq. 和 .ne. 在逻辑数据上的使用（通常通过将逻辑值视为整数）并不罕见。结果是程序无意中使用了错误的运算符。这可能导致可移植性问题，因为 .true. 和 .false. 对 .true. 和 .false. 的值使用不同的内部表示：

```
logical :: a, b, c
...
c = a .eqv. b
if (a .neqv. c) ...
```

### 23. 对于数组构造函数，使用 Fortran 2003 引入的方括号表示法 [ ]。

在 Fortran 中，圆括号用于多种目的。例如，它们用于括起过程的参数列表；用于括起格式说明；并用于数组、字符和类型的声明。它们还用作数组构造函数表示法的一部分。

在 Fortran 2003 中，可以使用方括号来指定数组构造函数。请使用前两个赋值语句，而不是最后两个：

```
integer, parameter :: NO_OF_ELEMS = 3
integer, dimension(NO_OF_ELEMS) :: array_a, array_b
integer :: i
! Use these two assignments instead of the last two
array_a = [0, 1, 5]
array_b = [i, i=1, size(array_b)]
...
array_a = (/ 0, 1, 5 /)
array_b = (/ (i, i=1, size(array_b)) /)
```

使用方括号数组构造函数可以通过减少多次使用圆括号的情况来增加代码的清晰度。从视觉上看，这使代码更易于阅读。但是，请注意，Fortran 2008 中的共数组数据实体也将方括号作为其表示法的一部分（参见规则 169）。

### 24. 浮点数字面量常量的小数点两侧至少各写一位数字。

```
real , save :: a = 0.0
```

优点是小数点会被看见，且不会与任何其他标记混淆，例如与运算符混淆。

## 4. 命名约定

### 4.1 模块、过程和类型

### 25. 对作用域为全局的数据对象使用详细名称，对作用域为模块的数据对象使用不太详细的名称，对作用域为单个过程的数据对象使用简单但清晰的名称。

符号名称在许多地方使用。在最外层是模块、主程序和外部过程程序单元的名称。在程序单元范围内是派生类型定义、命名常量和变量。此外，还有内部过程和接口块。

在单个过程内，有用于控制流和 I/O 目的的语句标签。

一般来说，名称越全局，就应该越长、越具描述性。同样，名称的作用域越有限，就应该越短。例如，模块名称应指示其包含的定义和相关过程的用途，例如：Triangular_solver.mod，而简单的循环索引变量可以称为 i 或 j。

### 26. 使用动词命名用户编写的过程。

几乎所有过程都执行某项任务。使用一个或多个简洁描述所执行操作的动词来命名它们。如果合适，在每个动词后跟一个描述所使用对象的特定名词。在命名函数时，这种方法尤其有用；它有助于将函数与数组区分开。（另见规则 7.2 和 16。）

```
subroutine Perform_alpha_sort (list)
```

```
function Calc_dir_cosines (ray) result (dir_cosines)
```

尽可能具体，但不要使函数名称过长。并且要注意，针对特定数据类型的过程有特定名称。编写：

```
subroutine Read_temperature_data (input_port)
```

同样，对于泛型过程或可能在扩展类型中使用的类型绑定过程，应使用更通用的名称（参见规则 149）：

```
subroutine Read_data (input_port)
```

