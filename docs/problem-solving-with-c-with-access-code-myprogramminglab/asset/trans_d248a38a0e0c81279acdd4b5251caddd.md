

请注意，分配给 C 字符串变量的 C 字符串不必填满整个数组。

当你初始化 C 字符串变量时，可以省略数组大小。C++ 会自动将 C 字符串变量的大小设置为带引号字符串长度加 1。（多出的那个索引变量用于 '\0'。）例如，

```cpp
char short_string[] = "abc";
```

等价于

```cpp
char short_string[4] = "abc";
```

请务必不要混淆以下两种初始化：

```cpp
char short_string[] = "abc";
```

和

```cpp
char short_string[] = {'a', 'b', 'c'};
```

它们不等价。这两种可能的初始化中的第一种会在字符 'a'、'b' 和 'c' 之后的数组中放置空字符 '\0'。第二种则不会在数组的任何位置放置 '\0'。

## 初始化 C 字符串变量

C 字符串变量可以在声明时初始化，如下例所示：

```cpp
char your_string[11] = "Do Be Do";
```

以这种方式初始化会自动将空字符 '\0' 放置在数组中指定 C 字符串的末尾。

如果省略方括号 [] 内的数字，则 C 字符串变量的大小将比 C 字符串的长度多一个字符。例如，以下声明使 my_string 拥有九个索引变量（其中八个用于 C 字符串 "Do Be Do" 的字符，一个用于空字符 '\0'）：

```cpp
char my_string[] = "Do Be Do";
```

C 字符串变量是一个数组，因此它拥有可以像任何其他数组一样使用的索引变量。例如，假设你的程序包含以下 C 字符串变量声明：

```cpp
char our_string[5] = "Hi";
```

按照前面所示声明 our_string 后，你的程序将拥有以下索引变量：our_string[0]、our_string[1]、our_string[2]、our_string[3] 和 our_string[4]。例如，以下代码会将 our_string 中的 C 字符串值更改为相同长度且全部由 'X' 字符组成的 C 字符串：

```cpp
int index = 0;
while (our_string[index] != '\0')
{
    our_string[index] = 'X';
    index++;
}
```

### 不要破坏 '\0'

在操作这些索引变量时，你应当非常小心，不要将空字符 '\0' 替换为其他值。如果数组丢失了 '\0' 值，它将不再表现得像 C 字符串变量。例如，以下代码会修改数组 happy_string，使其不再包含 C 字符串：

```cpp
char happy_string[7] = "DoBeDo";
happy_string[6] = 'Z';
```

执行这段代码后，数组 happy_string 仍将包含 C 字符串 "DoBeDo" 中的六个字母，但 happy_string 不再包含用于标记 C 字符串结束的空字符 '\0'。许多字符串操作函数都严重依赖 '\0' 的存在来标记 C 字符串值的结束。

作为另一个示例，请考虑之前修改 C 字符串变量 our_string 中字符的 while 循环。该 while 循环会更改字符，直到遇到 '\0'。如果循环永远不会遇到 '\0'，则它可能会将大块内存更改为某些不需要的值，这可能导致你的程序出现奇怪的行为。作为一种安全功能，最好将该 while 循环重写如下，以便如果空字符 '\0' 丢失，循环不会意外更改数组末尾之外的内存位置：

```cpp
int index = 0;
while ( our_string[index] != '\0' && (index < SIZE) )
{
    our_string[index] = 'X';
    index++;
}
```

SIZE 是一个定义的常数，等于数组 our_string 的声明大小。

## 陷阱：在 C 字符串中使用 = 和 ==

C 字符串值和 C 字符串变量与其他数据类型的值和变量不同，许多常规操作对 C 字符串无效。你不能在使用 = 的赋值语句中使用 C 字符串变量。如果使用 == 来测试 C 字符串是否相等，你将得不到预期的结果。这些问题的原因是 C 字符串和 C 字符串变量是数组。

为 C 字符串变量赋值不像为其他类型的变量赋值那样简单。以下是非法的：

```cpp
char a_string[10];
a_string = "Hello";    <-- Illegal!
```

虽然你可以在声明变量时使用等号为 C 字符串变量赋值，但在程序的其他任何地方都不能这样做。从技术上讲，在声明中使用等号，如

```cpp
char happy_string[7] = "DoBeDo";
```

是初始化，而不是赋值。如果你想为 C 字符串变量赋值，必须采用其他方法。

为 C 字符串变量赋值有多种不同的方法。最简单的方法是使用预定义函数 strcpy，如下所示：

```cpp
strcpy(a_string, "Hello");
```

这将把 a_string 的值设置为 "Hello"。不幸的是，strcpy 函数的这个版本不会检查复制是否超过第一个参数（即字符串变量）的大小。

许多（但不是所有）C++ 版本也提供了 strcpy 的更安全版本。这个更安全的版本称为 strncpy（带 n）。strncpy 函数接受第三个参数，指定要复制的最大字符数。例如：

```cpp
char another_string[10];
strncpy(another_string, a_string_variable, 9);
```

使用这个 strncpy 函数，无论 a_string_variable 中的字符串有多长，最多只会从 C 字符串数组 a_string_variable 复制九个字符（为 '\0' 留出空间）。

你也不能在表达式中使用运算符 == 来测试两个 C 字符串是否相同。（情况实际上比这更糟。你可以对 C 字符串使用 ==，但它并不测试 C 字符串是否相等。因此，如果你使用 == 来测试两个 C 字符串是否相等，很可能会得到错误的结果，但不会有错误消息！）要测试两个 C 字符串是否相同，可以使用预定义函数 strcmp。例如：

```cpp
if (strcmp(c_string1, c_string2))
    cout << "The strings are NOT the same.";
else
    cout << "The strings are the same.";
```

请注意，strcmp 函数的工作方式可能与你猜测的不同。如果字符串不匹配，则比较为真。strcmp 函数会逐个字符比较 C 字符串参数中的字符。如果在任何一点 c_string1 中字符的数值编码小于 c_string2 中对应字符的数值编码，则测试停止，并返回一个负数。如果 c_string1 中的字符大于 c_string2 中的字符，则返回一个正数。（strcmp 的某些实现返回字符编码的差值，但你不应依赖此行为。）如果 C 字符串相同，则返回 0。用于比较字符的排序关系称为字典序。需要注意的是，如果两个字符串都全大写或全小写，则字典序就是字母顺序。

我们可以看到，strcmp 返回负值、正值或零，具体取决于 C 字符串在字典序上是小于、大于还是等于。如果你在 if 或循环语句中将 strcmp 用作布尔表达式来测试 C 字符串是否相等，那么当字符串不同时，非零值将转换为 true；当字符串相同时，零将转换为 false。在测试 C 字符串相等时，请务必记住这种反转的逻辑。符合标准的 C++ 编译器提供了 strcmp 的更安全版本，该版本带有第三个参数，指定要比较的最大字符数。

函数 strcpy 和 strcmp 位于头文件 <cstring> 的库中，因此要使用它们，请在文件顶部附近插入以下内容：

```cpp
#include <cstring>
```

函数 strcpy 和 strcmp 不需要以下内容或任何类似内容（尽管你的程序的其他部分可能需要它）：

```cpp
using namespace std;
```

## <cstring> 库

声明和初始化 C 字符串不需要任何包含指令或 using 指令。但是，在处理 C 字符串时，你不可避免地会使用库 <cstring> 中的一些预定义字符串函数。因此，在使用 C 字符串时，你通常会在代码文件开头附近给出以下包含指令：

```cpp
#include <cstring>
```

## <cstring> 中的其他函数

显示 8.1 包含头文件 <cstring> 库中一些最常用的函数。要使用它们，请在文件顶部附近插入以下内容：

```cpp
#include <cstring>
```

- 如你在第 12 章中将看到的，strcpy 和 strcmp 的定义以及 <cstring> 中所有其他字符串函数的定义都放在全局命名空间中，而不是 std 命名空间中，因此不需要 using 指令。

