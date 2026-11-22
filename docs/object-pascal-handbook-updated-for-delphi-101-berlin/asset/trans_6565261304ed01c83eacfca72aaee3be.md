

程序窗体在按钮上方有一个编辑框，最初保存一个简单的预定义格式字符串作为占位符（'%d - %d - %d'）。应用程序的第一个按钮允许你在编辑框中显示一个更复杂的示例格式字符串（代码对格式字符串的编辑文本进行了简单的赋值：'Value %d, Align %d, Fill %4.4d'）。第二个按钮允许你将格式应用于预定义的值，使用以下代码：

```
var
  strFmt: string;
  n1, n2, n3: Integer;
begin
  strFmt := Edit1.Text;
  n1 := 8;
  n2 := 16;
  n3 := 256;
  Show (Format ('format string: %s', [strFmt]));
  Show (Format ('Input data: [%d, %d, %d]', [n1, n2, n3]));
  Show (Format ('Output: %s', [Format (strFmt, [n1, n2, n3])]));
  Show (''); // blank line
end;
```

如果你先使用初始格式字符串显示输出，然后再使用示例格式文本显示输出（也就是说，按第二个按钮，再按第一个，然后再按第二次第二个），你应该得到如下输出：

> 格式字符串: %d - %d - %d
> 输入数据: [8, 16, 256]
> 输出: 8 - 16 - 256
> 格式字符串: Value %d, Align %4d, Fill %4.4d
> 输入数据: [8, 16, 256]
> 输出: Value 8, Align 16, Fill 0256

然而，该程序背后的思想是编辑格式字符串并对其进行实验，以查看所有可用的各种格式选项。

## 字符串的内部结构

虽然你通常可以在不了解太多内部细节的情况下使用字符串，但查看这种数据类型背后的实际数据结构很有趣。在 Pascal 语言早期，字符串最多有 255 个元素，每个元素占一个字节，并使用第一个字节（或零字节）来存储字符串长度。自那些早期时代以来已经过去了很多时间，但将关于字符串的一些额外信息作为其数据一部分存储的概念，仍然是 Object Pascal 语言的一种特定方法（与许多从 C 语言派生并使用字符串终止符概念的语言不同）。

**注意** ShortString 是传统 Pascal 字符串类型的名称，即一种由单字节字符或 AnsiChar 组成、限制为 255 个字符的字符串。ShortString 类型在桌面编译器中仍然可用，但在移动编译器中不可用。你可以使用字节的动态数组、TBytes 或简单的字节元素静态数组来表示类似的数据结构。

正如我之前提到的，字符串变量只不过是指向堆上分配的数据结构的指针。实际上，字符串中存储的值不是对数据结构开头的引用，而是对字符串第一个字符的引用，字符串元数据可从该位置的负偏移处获得。字符串类型数据的内存表示如下：

| -12 | -10 | -8 | -4 | 字符串引用地址 |
|---|---|---|---|---|
| 代码页 | 元素大小 | 引用计数 | 长度 | 字符串的第一个字符 |

第一个元素（从字符串本身开头开始倒数）是一个包含字符串长度的 Integer，第二个元素保存引用计数。进一步的字段（用于桌面编译器）是以字节为单位的元素大小（1 或 2 字节）以及较旧的基于 Ansi 的字符串类型的代码页（可在桌面编译器中使用）。

出乎意料的是，可以使用特定的低级字符串元数据函数访问其中的大多数字段，除了显而易见的 Length 函数之外：

```
function StringElementSize(const S: string): word;
function StringCodePage(const S: string): word;
function StringRefCount(const S: string): Longint;
```

例如，你可以创建一个字符串并获取一些关于它的信息，就像我在 StringMetaTest 应用程序项目中所做的那样：

```
var
  str1: string;
begin
  str1 := 'F' + string.Create ('o', 2);
  Show ('Sizeof: ' + sizeof (str1).ToString);
  Show ('Length: ' + str1.Length.ToString);
  Show ('StringElementSize: ' +
    StringElementSize (str1).ToString);
  Show ('StringRefCount: ' +
    StringRefCount (str1).ToString);
  Show ('StringCodePage: ' + StringCodePage (str1).ToString);
  if StringCodePage (str1) = DefaultUnicodeCodePage then
    Show ('Is unicode');
  Show ('Size in bytes: ' +
    (Length (str1) * StringElementSize (str1)).ToString);
  Show ('ByteLength: ' +
    ByteLength (str1).ToString);
```

**注意** 程序动态构建 'Foo' 字符串而不是赋予常量，有一个特定原因，即常量字符串的引用计数被禁用（或设置为 -1）。在演示中，我更倾向于显示引用计数的适当值，因此采用了动态字符串构建。

该程序在 Windows 上运行时产生类似于以下内容的输出：

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

如果在 Android 上运行相同的程序，输出如下：

```
SizeOf: 4
Length: 3
StringElementSize: 2
StringRefCount: 1
StringCodePage: 1200
Is Unicode
Size in bytes: 6
ByteLength: 6
```

UnicodeString 返回的代码页是 1200，这是存储在全局变量 DefaultUnicodeCodePage 中的一个数字。在上面的代码（及其输出）中，你可以清楚地注意到字符串变量的大小（恒为 4）、逻辑长度和以字节为单位的物理长度之间的区别。

这可以通过将每个字符的字节大小乘以字符数来获得，或者通过调用 ByteLength 来获得。但是，后者函数不支持旧桌面编译器的一些字符串类型。

## 查看内存中的字符串

查看字符串元数据的能力可以用于更好地理解字符串内存管理的工作原理，特别是与引用计数的关系。为此，我向 StringMetaTest 应用程序项目添加了一些更多代码。

该程序有两个全局字符串：MyStr1 和 MyStr2。程序将一个动态字符串赋给这两个变量中的第一个（出于前面注意中解释的原因），然后将第二个变量赋给第一个：

```
MyStr1 := string.Create(['H', 'e', 'l', 'l', 'o']);
```

```
MyStr2 := MyStr1;
```

除了操作字符串之外，程序还使用以下 StringStatus 函数显示它们的内部状态：

```
function StringStatus (const str: string): string;
begin
  Result := 'Addr: ' +
    IntToStr (Integer (Str)) +
    ', Len: ' +
    IntToStr (Length (Str)) +
    ', Ref: ' +
    IntToStr (PInteger (Integer (Str) - 8)^) +
    ', Val: ' + str;
end;
```

在 StringStatus 函数中，将字符串参数作为 const 参数传递很重要。按值传递此参数会导致副作用，即在函数执行期间字符串多一个引用。相比之下，通过引用（var）或常量（const）传递参数并不意味着对字符串的进一步引用。在此示例中，我使用了 const 参数，因为该函数不应修改字符串。

要获取字符串的内存地址（这对于确定其实际身份以及查看两个不同字符串何时引用同一内存区域很有用），我只是将字符串类型强制转换为 Integer 类型。字符串在实践中是引用，它们是指针：它们的值保存的是字符串的实际内存位置，而不是字符串本身。

用于测试字符串会发生什么情况的代码如下：

```
Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
  MyStr1[1] := 'a';
  Show ('Change 2nd char');
  Show ('MyStr1 - ' + stringStatus (MyStr1));
  Show ('MyStr2 - ' + stringStatus (MyStr2));
```

最初，你应该得到两个内容相同、内存位置相同且引用计数为 2 的字符串。

MyStr1 - 地址: 51837036, 长度: 5, 引用: 2, 值: Hello
MyStr2 - 地址: 51837036, 长度: 5, 引用: 2, 值: Hello

当应用程序更改两个字符串中的一个的值（无论更改哪一个都无关紧要）时，更新后的字符串的内存位置将发生变化。这是写时复制技术的效果。这是输出的第二部分：

更改第 2 个字符
MyStr1 - 地址: 51848300, 长度: 5, 引用: 1, 值: Hallo
MyStr2 - 地址: 51837036, 长度: 5, 引用: 1, 值: Hello

