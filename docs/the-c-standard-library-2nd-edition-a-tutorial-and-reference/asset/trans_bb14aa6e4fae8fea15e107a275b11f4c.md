

## 15.5.3 示例用法

经典的 C/UNIX 过滤器框架，仅将读取的所有字符写出，在 C++ 中如下所示：

```
// io/charcat1.cpp
#include <iostream>
using namespace std;

int main()
{
    char c;

    // while it is possible to read a character
    while (cin.get(c)) {
        // print it
        cout.put(c);
    }
}
```

对以下表达式的每次调用，下一个字符都会简单地赋值给 c，c 是按引用传递的：

cin.get(c)

get() 的返回值是流；因此，while 测试 cin 是否仍处于良好状态。10

为了获得更好的性能，你可以直接操作流缓冲区。有关使用流缓冲区迭代器进行 I/O 的此示例版本，请参见第 15.13.2 节，第 831 页；有关在一条语句中复制整个输入的版本，请参见第 15.14.3 节，第 846 页。

10 请注意，此接口优于过滤器通常的 C 接口。在 C 中，你必须使用 getchar() 或 getc()，它们既返回下一个字符，也返回是否到达文件末尾。这会导致一个问题：你必须将返回值作为 int 来处理，以区分任何 char 值与文件末尾的值。

## 15.5.4 sentry 对象

I/O 流运算符和函数使用一种通用方案来提供其功能：首先，一些预处理为流准备 I/O。然后执行实际的 I/O，随后进行一些后处理。

为实现此方案，类 basic_istream 和 basic_ostream 各自定义了一个辅助类 sentry。这些类的构造函数执行预处理，析构函数执行相应的后处理。11 因此，所有格式化和非格式化的 I/O 运算符和函数在执行实际处理之前都会使用一个 sentry 对象，并按如下方式操作：

```
sentry se(strm); // indirect pre- and postprocessing
if (se) {
    ...     // the actual processing
}
```

sentry 对象将流 strm 作为构造函数参数，预处理和后处理应在该流上执行。其余处理则取决于该对象的状态，该状态指示流是否正常。可以使用 sentry 对象转换为 bool 来检查此状态。对于输入流，sentry 对象可以使用一个可选的布尔值构造，该值指示即使设置了标志 skips，是否也应避免跳过空白字符：

```
sentry se(strm, true); // don't skip whitespaces during the additional processing
```

预处理和后处理执行使用流进行 I/O 的所有常规任务。这些任务包括同步多个流、检查流是否正常、跳过空白字符，以及可能的特定于实现的任务。例如，在多线程环境中，额外处理可能用于相应的锁定。

如果 I/O 运算符直接在流缓冲区上操作，则应首先构造相应的 sentry 对象。

11 这些类取代了 IOStream 库早期实现中使用的成员函数（ipfx()、isfx()、opfx() 和 osfx()）。使用新类可确保即使 I/O 因异常中止，后处理也会被调用。

## 15.6 操纵符

流操纵符（在第 15.1.5 节，第 746 页中介绍）是与标准 I/O 运算符一起应用时修改流的对象。这不一定意味着读取或写入了内容。在 <istream> 或 <ostream> 中定义的基本操纵符在表 15.8 中介绍。

| 操纵符 | 类 | 含义 |
| :--- | :--- | :--- |
| endl | basic_ostream | 将换行符插入缓冲区，并将输出缓冲区刷新到其设备 |
| ends | basic_ostream | 将（终止）空字符插入缓冲区 |
| flush | basic_ostream | 将输出缓冲区刷新到其设备 |
| ws | basic_istream | 读取并忽略空白字符 |

表 15.8. 在 <istream> 或 <ostream> 中定义的操纵符

### 带参数的操纵符

一些操纵符处理参数。例如，你可以使用以下内容来设置下一次输出的最小字段宽度和填充字符：

```
std::cout << std::setw(6) << std::setfill('.');
```

带参数的标准操纵符定义在头文件 <iomanip> 中，必须包含该头文件才能使用带参数的标准操纵符：

```
#include <iomanip>
```

带参数的标准操纵符都涉及格式化细节，因此在介绍常规格式化选项（参见第 15.7 节，第 779 页）、时间格式化（参见第 16.4.3 节，第 890 页）或货币格式化（参见第 16.4.2 节，第 882 页）时会对其进行描述。

## 15.6.1 所有操纵符概述

表 15.9 概述了 C++ 标准库提供的所有操纵符，包括可以找到详细信息的页码。hexfloat、defaultfloat、put_time()、get_time()、put_money() 和 get_money() 从 C++11 开始提供。

| 操纵符 | 效果 | 页码 |
|---|---|---|
| endl | 写入换行符并刷新输出 | 776 |
| ends | 写入（终止）空字符 | 774 |
| flush | 刷新输出 | 774 |
| ws | 读取并忽略空白字符 | 774 |
| skipws | 使用运算符 >> 跳过前导空白字符 | 789 |
| noskipws | 使用运算符 >> 不跳过前导空白字符 | 789 |
| unitbuf | 每次写入操作后刷新输出缓冲区 | 789 |
| nounitbuf | 每次写入操作后不刷新输出缓冲区 | 789 |
| setiosflags(flags) | 将标志设置为格式标志 | 780 |
| resetiosflags(m) | 清除掩码 m 标识的组的所有标志 | 780 |
| setw(val) | 将下一次输入和输出的字段宽度设置为 val | 783 |
| setfill(c) | 将 c 定义为填充字符 | 783 |
| left | 左对齐值 | 783 |
| right | 右对齐值 | 783 |
| internal | 左对齐符号并右对齐值 | 783 |
| boolalpha | 强制对布尔值使用文本表示 | 781 |
| noboolalpha | 强制对布尔值使用数字表示 | 781 |
| showpos | 强制对正数写入正号 | 784 |
| noshowpos | 强制对正数不写入正号 | 784 |
| uppercase | 强制对数值使用大写字母 | 784 |
| nouppercase | 强制对数值使用小写字母 | 784 |
| oct | 以八进制读取和写入整型值 | 785 |
| dec | 以十进制读取和写入整型值 | 785 |
| hex | 以十六进制读取和写入整型值 | 785 |
| showbase | 指示数值的数值基数 | 786 |
| noshowbase | 不指示数值的数值基数 | 786 |
| showpoint | 对浮点值始终写入小数点 | 788 |
| noshowpoint | 对浮点值不要求小数点 | 788 |
| setprecision(val) | 将 val 设置为浮点值精度的新值 | 788 |
| fixed | 对浮点值使用十进制表示法 | 788 |
| scientific | 对浮点值使用科学计数法 | 788 |
| hexfloat | 对浮点值使用十六进制科学计数法 | 788 |
| defaultfloat | 使用正常浮点表示法 | 788 |
| put_time(val, fmt) | 根据格式 fmt 写入日期/时间值 | 890 |
| get_time(val, fmt) | 根据格式 fmt 读取日期/时间值 | 890 |
| put_money(val) | 使用本地货币符号写入货币值 | 882 |
| put_money(val, intl) | 根据 intl 使用货币符号写入货币值 | 882 |
| get_money(val) | 使用本地货币符号读取货币值 | 882 |
| get_money(val, intl) | 根据 intl 使用货币符号读取货币值 | 882 |

## 15.6.2 操纵符的工作原理

操纵符采用一种非常简单的技巧实现，这不仅能方便地操纵流，还展示了函数重载提供的能力。操纵符只不过是作为参数传递给 I/O 运算符的函数。然后由运算符调用这些函数。例如，类 ostream 的输出运算符基本上是这样重载的：

```
ostream& ostream::operator << ( ostream& (*op)(ostream&) )
{
    // call the function passed as parameter with this stream as the argument
    return (*op)(*this);
}
```

参数 op 是指向接受 ostream 作为参数并返回 ostream 的函数的指针（假设作为参数给出的 ostream 被返回）。如果 operator << 的第二个操作数是这样的函数，则该函数以 operator << 的第一个操作数作为参数被调用。

这听起来可能非常复杂，但实际上相对简单。一个示例应该能让它更清晰。ostream 的操纵符——即函数——endl() 基本上是这样实现的：

```
ostream& std::endl ( std::ostream& strm )
{
    // write newline
    strm.put( '\n' );

    // flush the output buffer
    strm.flush();

    // return strm to allow chaining
    return strm;
}
```

你可以在如下表达式中使用此操纵符：

```
std::cout << std::endl
```

在这里，operator << 为流 cout 被调用，endl() 函数作为第二个操作数。operator << 的实现将此调用转换为以流作为参数调用传递函数：

```
std::endl( std::cout )
```

直接调用此表达式也可以达到与“写入”操纵符相同的效果。使用函数表示法的一个优点是不需要为操纵符提供命名空间：

```
endl( std::cout )
```

原因是，根据 ADL（参数相关查找，也称为 Koenig 查找），如果找不到函数，则会在其参数定义所在的命名空间中查找函数。

