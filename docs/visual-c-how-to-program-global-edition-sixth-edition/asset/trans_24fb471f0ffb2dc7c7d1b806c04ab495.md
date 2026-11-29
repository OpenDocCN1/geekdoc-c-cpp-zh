

> **软件工程观察 16.1**
> 在大多数情况下，没有必要复制现有字符串。所有字符串都是不可变的——它们的字符内容在创建后无法更改。另外，如果对字符串（或任何引用类型对象）有一个或多个引用，则垃圾回收器无法回收该对象。

## 16.4 string 索引器、Length 属性和 CopyTo 方法

图 16.2 介绍了

- 字符串索引器 ([])，用于检索字符串中的任意字符，
- 字符串属性 Length，它返回字符串的长度，以及
- 字符串方法 CopyTo，它将字符串中的指定数量的字符复制到 char 数组中。

```
// Fig. 16.2: StringMethods.cs
// string Indexer, Length property and CopyTo method.

using System;

class StringMethods
{
   static void Main()
   {
      var string1 = "hello there";
      var characterArray = new char[5];

      Console.WriteLine($"string1: \"{string1}\"\n"); // output string1

      // test Length property
      Console.WriteLine($"Length of string1: {string1.Length}");

      // loop through the characters in string1 and display reversed
      Console.WriteLine("The string reversed is: ");

      for (int i = string1.Length - 1; i >= 0; --i)
      {
         Console.Write(string1[i]);
      }

      // copy characters from string1 into characterArray
      string1.CopyTo(0, characterArray, 0, characterArray.Length);
      Console.WriteLine("\nThe character array is: ");

      foreach (var element in characterArray)
      {
         Console.Write(element);
      }
   }
}
```

```
34
35         Console.WriteLine("\n");
36     }
37 }
```

```
string1: "hello there"
Length of string1: 11
The string reversed is: ereht olleh
The character array is: hello
```

### 图 16.2 | 字符串索引器、Length 属性和 CopyTo 方法。（第 2 部分，共 2 部分。）

第 16 行使用字符串属性 Length 来确定 string1 中的字符数。与数组一样，字符串始终知道自己的大小。第 21–24 行使用字符串索引器 ([]) 以反向显示 string1 的字符，该索引器将字符串视为 char 数组并返回字符串中特定索引处的字符。与数组一样，字符串的第一个元素的索引为 0。

> **常见编程错误 16.1**
> 尝试访问超出字符串范围的字符会导致 IndexOutOfRangeException。

第 27 行使用字符串方法 CopyTo 将 string1 的字符复制到字符数组 (charArray) 中。传递给方法 CopyTo 的第一个参数是方法开始在字符串中复制字符的索引。第二个参数是复制字符的目标字符数组。第三个参数是指定方法开始将复制的字符放入字符数组的起始位置的索引。最后一个参数是方法将从字符串中复制的字符数量。第 30–33 行一次输出 char 数组中的一个字符内容。

我们在第 21–24 行使用了 for 语句来演示字符串的 Length 属性和字符串索引器，并使用它们以反向显示字符串。该循环本可以使用 foreach 和 Reverse 扩展方法来实现，如下所示

```
foreach (var element in string1.Reverse())
{
   Console.Write(element);
}
```

Reverse 方法是许多 LINQ 扩展方法之一，需要为命名空间 System.Linq 添加 using 指令。

## 16.5 比较字符串

接下来的两个示例演示了比较字符串的各种方法。要了解一个字符串如何“大于”或“小于”另一个字符串，请考虑对一系列姓氏进行字母排序的过程。读者无疑会将 "Jones" 放在 "Smith" 之前，因为 "Jones" 的第一个字母在字母表中位于 "Smith" 的第一个字母之前。字母表不仅仅是 26 个字母的集合——它是一个有序的字符列表，每个字母都出现在特定位置。例如，Z 不仅仅是字母表中的一个字母；它具体是字母表中的第 26 个字母。计算机可以按字母顺序对字符进行排序，因为它们在内部表示为数字代码，而这些代码按照字母表顺序排列，因此例如 ‘a’ 小于 ‘b’——请参见附录 C。

### 使用 Equals、CompareTo 和相等运算符 (==) 比较字符串

string 类提供了多种比较字符串的方法。图 16.3 演示了方法 Equals 和 CompareTo 以及相等运算符 (==)。

```
// Fig. 16.3: StringCompare.cs
// Comparing strings

using System;

class StringCompare
{
   static void Main()
   {
      var string1 = "hello";
      var string2 = "good bye";
      var string3 = "Happy Birthday";
      var string4 = "happy birthday";

      // output values of four strings
      Console.WriteLine($"{string1} = \"{string1}\"" +
        $"\nstring2 = \"{string2}\"" +
        $"\nstring3 = \"{string3}\"" +
        $"\nstring4 = \"{string4}\"\n");

      // test for equality using Equals method
      if (string1.Equals("hello"))
      {
        Console.WriteLine("string1 equals \"hello\"");
      }
      else
      {
        Console.WriteLine("string1 does not equal \"hello\"");
      }

      // test for equality with ==
      if (string1 == "hello")
      {
        Console.WriteLine("string1 equals \"hello\"");
      }
      else
      {
        Console.WriteLine("string1 does not equal \"hello\"");
      }

      // test for equality comparing case
      if (string.Equals(string3, string4)) // static method
      {
Console.WriteLine("string3 equals string4");
}
else
{
Console.WriteLine("string3 does not equal string4");
}
}
// test CompareTo
Console.WriteLine(
$"\nstring1.CompareTo(string2) is {string1.CompareTo(string2)}");
Console.WriteLine(
$"string2.CompareTo(string1) is {string2.CompareTo(string1)}");
Console.WriteLine(
$"string1.CompareTo(string1) is {string1.CompareTo(string1)}");
Console.WriteLine(
$"string1.CompareTo(string3) is {string1.CompareTo(string3)}");
Console.WriteLine(
$"string3.CompareTo(string4) is {string3.CompareTo(string4)}");
Console.WriteLine(
$"string4.CompareTo(string3) is {string4.CompareTo(string3)}");
}
```

```
string1 = "hello"
string2 = "good bye"
string3 = "Happy Birthday"
string4 = "happy birthday"

string1 equals "hello"
string3 does not equal string4

string1.CompareTo(string2) is 1
string2.CompareTo(string1) is -1
string3.CompareTo(string1) is 0
string1.CompareTo(string3) is 1
string4.CompareTo(string3) is -1
```

### 图 16.3 | 比较字符串。（第 2 部分，共 2 部分。）

第 21 行的条件使用字符串方法 Equals 比较 string1 和文本字符串 "hello"（参数）以确定它们是否相等。方法 Equals（从 object 继承并在 string 中重写）测试两个字符串是否相等（即检查字符串是否具有相同的内容）。如果对象相等，该方法返回 true，否则返回 false。在此示例中，条件返回 true，因为 string1 引用文本字符串对象 "hello"。方法 Equals 使用不依赖于系统当前选定区域性的单词排序规则。将 "hello" 与 "HELLO" 进行比较将返回 false，因为小写字母与相应的大写字母不同。

第 31 行的条件使用 string 类的重载相等运算符 (==) 比较 string1 和文本字符串 "hello" 是否相等。在 C# 中，相等运算符也比较两个字符串的内容。因此，if 语句中的条件计算结果为 true，因为 string1 和 "hello" 的值相等。

第 41 行测试 string3 和 string4 是否相等，以说明比较确实区分大小写。此处使用静态方法 Equals 比较两个字符串的值。"Happy Birthday" 不等于 "happy birthday"，因此条件失败，并输出消息 "string3 does not equal string4"（第 47 行）。

第 51–60 行使用字符串方法 CompareTo 比较字符串。如果字符串相等，该方法返回 0；如果调用 CompareTo 的字符串小于作为参数传递的字符串，则返回负值；如果调用 CompareTo 的字符串大于作为参数传递的字符串，则返回正值。

请注意，CompareTo 认为 string3 大于 string4。这两个字符串之间的唯一区别是，string3 在某些位置包含两个大写字母，而 string4 在相应位置包含小写字母。该方法使用区分大小写和区域性的排序规则。

### 确定字符串是否以指定字符串开头或结尾

图 16.4 测试字符串是否以给定字符串开头或结尾。方法 StartsWith 确定字符串是否以作为参数传递给该方法的字符串开头。方法 EndsWith 确定字符串是否以作为参数传递给该方法的字符串结尾。

```
// Fig. 16.4: StringStartEnd.cs
// Demonstrating StartsWith and EndsWith methods.
using System;

class StringStartEnd
{
   static void Main()
   {
      string[] strings = { "started", "starting", "ended", "ending" };

      // test every string to see if it starts with "st"
      foreach (var element in strings)
      {
         if (element.StartsWith("st"))
         Console.WriteLine("\"{0}\" starts with \"st\"", element);
      }

      Console.WriteLine();

      // test every string to see if it ends with "ed"
      foreach (var element in strings)
      {
         if (element.EndsWith("ed"))
         Console.WriteLine("\"{0}\" ends with \"ed\"", element);
      }
   }
}
```

