

## 16.8 连接字符串

+ 运算符不是执行字符串连接的唯一方法。类 string 的静态方法 Concat（图 16.7）连接两个字符串，并返回一个包含两个原始字符串组合字符的新字符串。第 15 行使用方法 Concat 将 string2 的字符追加到 string1 副本的末尾。第 15 行的方法调用不会修改原始字符串。

```csharp
// Fig. 16.7: SubConcatenation.cs
// Demonstrating string class Concat method.

using System;

class StringConcatenation
{
   static void Main()
   {
     var string1 = "Happy ";
     var string2 = "Birthday";

     Console.WriteLine($"string1 = \"{string1}\"");
     Console.WriteLine($"string2 = \"{string2}\"");
     Console.WriteLine($"\nResult of string.Concat(string1, string2) = " +
        string.Concat(string1, string2));
     Console.WriteLine($"string1 after concatenation = {string1}");
   }
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_720_0.png)

图 16.7 | 演示 string 类 Concat 方法。

## 16.9 其他字符串方法

类 string 提供多个返回修改后字符串副本的方法。图 16.8 演示了字符串方法 Replace、ToLower、ToUpper 和 Trim。

```csharp
// Fig. 16.8: StringMethods2.cs
// Demonstrating string methods Replace, ToLower, ToUpper and Trim

using System;

class StringMethods2
{
   static void Main()
   {
      var string1 = "cheers!";
      var string2 = "GOOD BYE ";
      var string3 = " spaces ";

      Console.WriteLine($"string1 = \"{string1}\"\n" +
          $"string2 = \"{string2}\"\n" +
          $"string3 = \"{string3}\"\n");

      // call method Replace
      Console.WriteLine($"\nReplacing '\\e' with '\\E' in string1: " +
          $"\"{string1.Replace('e', 'E')}\"");

      // call ToLower and ToUpper
      Console.WriteLine(
          $"\nstring1.ToUpper() = \"{string1.ToUpper()}\"\n" +
          $"\nstring2.ToLower() = \"{string2.ToLower()}\"\n");

      // call Trim method
      Console.WriteLine(
          $"\nstring3 after trim = \"{string3.Trim()}\"");

      Console.WriteLine($"\nstring1 = \"{string1}\"");
   }
}
```

```
string1 = "cheers!"
string2 = "GOOD BYE "
string3 = " spaces "

Replacing "e" with "E" in string1: "chEErs!"

string1.ToUpper() = "CHEERS!"
string2.ToLower() = "good bye "
string3 after trim = "spaces"

string1 = "cheers!"
```

图 16.8 | 演示字符串方法 Replace、ToLower、ToUpper 和 Trim（第 2 部分，共 2 部分）。

第 20 行使用字符串方法 Replace 返回一个新字符串，将 string1 中字符 'e' 的每个出现替换为 'E'。方法 Replace 接受两个参数——一个用于查找的 char 和另一个用于替换所有匹配第一个参数出现项的 char。原始字符串保持不变。如果字符串中没有第一个参数的出现项，该方法返回原始字符串。此方法的重载版本允许你提供两个字符串作为参数。

字符串方法 ToUpper 生成一个新字符串（第 24 行），将 string1 中的任何小写字母替换为其大写等效字符（使用当前区域性的规则）。该方法返回包含转换后字符串的新字符串；原始字符串保持不变。如果没有字符可转换，则返回原始字符串。第 25 行使用方法 ToLower 返回一个新字符串，其中 string2 中的任何大写字母都替换为其小写等效字符（使用当前区域性的规则）。原始字符串不变。与 ToUpper 类似，如果没有字符可转换为小写，方法 ToLower 返回原始字符串。

第 29 行使用字符串方法 Trim 删除字符串开头和结尾处的所有空白字符。在不以其他方式更改原始字符串的前提下，该方法返回一个新字符串，该字符串包含原字符串，但省略了前导和尾随空白字符。此方法特别适用于检索用户输入（即，通过 TextBox）。方法 Trim 的另一个版本接受一个字符数组，并返回字符串的副本，该副本不以数组参数中的任何字符开头或结尾。

## 16.10 类 StringBuilder

类 string 提供许多处理字符串的功能。但是，字符串的内容永远不会改变。看似连接字符串的操作实际上是在创建新字符串——+ 运算符创建一个新字符串，并将其引用赋给 += 运算符左侧的变量。

接下来的几个节将讨论类 StringBuilder（命名空间 System.Text）的特性，用于创建和操作动态字符串信息——即可变字符串。每个 StringBuilder 可以存储由其容量指定的一定数量的字符。超出 StringBuilder 的容量会导致容量扩展以容纳额外的字符。正如我们将看到的，类 StringBuilder 的成员（例如方法 Append 和 AppendFormat）可用于连接，就像类 string 的运算符 + 和 += 一样——而不会创建任何新字符串对象。StringBuilder 特别适用于就地操作大量字符串，因为它比创建单个不可变字符串高效得多。

> 性能提示 16.2 类 string 的对象是不可变的（即常量字符串），而类 StringBuilder 的对象是可变的。C# 可以执行涉及字符串的某些优化（例如在多个引用之间共享一个字符串），因为它知道这些对象不会更改。

### StringBuilder 构造函数

类 StringBuilder 提供六个重载构造函数。类 StringBuilderConstructor（图 16.9）演示了其中三个重载构造函数。第 10 行使用无参数的 StringBuilder 构造函数创建一个不包含任何字符且具有实现特定默认初始容量的 StringBuilder。第 11 行使用接受 int 参数的 StringBuilder 构造函数创建一个不包含任何字符且具有 int 参数指定的初始容量（即 10）的 StringBuilder。第 12 行使用接受字符串参数的 StringBuilder 构造函数创建一个包含字符串参数字符的 StringBuilder——初始容量可能与字符串大小不同。第 14–16 行隐式使用 StringBuilder 方法 ToString 获取 StringBuilder 内容的字符串表示形式。

```csharp
// Fig. 16.9: StringBuilderConstructor.cs
// Demonstrating StringBuilder class constructors.
using System;
using System.Text;

class StringBuilderConstructor
{
   static void Main()
   {
      var buffer1 = new StringBuilder();
      var buffer2 = new StringBuilder(10);
      var buffer3 = new StringBuilder("hello");

      Console.WriteLine("buffer1 = \"{0}\"", buffer1);
      Console.WriteLine("buffer2 = \"{0}\"", buffer2);
      Console.WriteLine("buffer3 = \"{0}\"", buffer3);
   }
}
```

```
buffer1 = ""
buffer2 = ""
buffer3 = "hello"
```

图 16.9 | 演示 StringBuilder 类构造函数。（第 2 部分，共 2 部分）。

## 16.11 类 StringBuilder 的 Length 和 Capacity 属性、EnsureCapacity 方法及索引器

类 StringBuilder 提供 Length 和 Capacity 属性，分别用于返回 StringBuilder 中当前的字符数以及 StringBuilder 在不分配更多内存的情况下可以存储的字符数。这些属性也可用于增加或减少 StringBuilder 的长度或容量。方法 EnsureCapacity 允许你减少 StringBuilder 容量必须增加的次数。该方法确保 StringBuilder 的容量至少为指定值。图 16.10 演示了这些方法和属性。

```csharp
// Fig. 16.10: StringBuilderFeatures.cs
// StringBuilder size manipulation.
using System;
using System.Text;

class StringBuilderFeatures
{
   static void Main()
   {
      var buffer = new StringBuilder("Hello, how are you?");

      // use Length and Capacity properties
      Console.WriteLine($"buffer = {buffer}" +
         $"\nLength = {buffer.Length}" +
```

