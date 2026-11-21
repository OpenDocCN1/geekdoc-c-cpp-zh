

## 如何声明和初始化字符串

```
string message1 = "Invalid data entry.";
string message2 = "";
string message3 = null;
```

## 如何连接字符串

```
string firstName = "Bob";    // firstName is "Bob"
string lastName = "Smith";   // lastName is "Smith"
string name = firstName + " " + lastName; // name is "Bob Smith"
```

## 如何连接字符串和数字

```
double price = 14.95;
string priceString = "Price: $" + price; // priceString is "Price: $14.95"
```

## 如何将一个字符串追加到另一个字符串

```
string firstName = "Bob";    // firstName is "Bob"
string lastName = "Smith";   // lastName is "Smith"
string name = firstName + " "; // name is "Bob "
name += lastName;            // name is "Bob Smith"
```

## 如何使用 += 运算符将一个字符串追加到另一个字符串

```
string firstName = "Bob";    // firstName is "Bob"
string lastName = "Smith";   // lastName is "Smith"
string name = firstName + " "; // name is "Bob "
name += lastName;            // name is "Bob Smith"
```

### 描述

- 字符串可以包含字符集中的任何字符，包括字母、数字以及 $、*、& 和 # 等特殊字符。
- 要指定字符串的值，可以将文本用双引号括起来。这称为字符串文本。
- 要向字符串赋 null 值，可以使用 null 关键字。这意味着字符串的值未知。
- 要向字符串赋空字符串值，可以编写一对中间没有任何内容的双引号。这通常表示字符串的值是已知的，但字符串不包含任何字符。
- 要将字符串与另一个字符串或值数据类型连接（或串联），请使用加号。如果将值数据类型串联到字符串，C# 会自动将该值转换为字符串，以便将其用作字符串的一部分。
- 将一个字符串追加到另一个字符串时，即在另一个字符串的末尾添加一个字符串。为此，可以使用赋值语句。
- += 运算符是将字符串表达式追加到字符串变量的快捷方式。

## 如何在字符串中包含特殊字符

图 4-9 展示了可用于在字符串中包含某些类型特殊字符的两种技术。特别是，此图展示了如何包含反斜杠、引号以及换行符、制表符和回车符等控制字符。

可用于在字符串中包含这些字符的一种技术是使用此图中所示的转义序列。虽然这些是您最常用的转义序列，但 C# 还为十六进制和 Unicode 字符提供了其他转义序列。

如果要将字符串文本赋值给字符串，您可能更愿意使用逐字字符串文本，而不是转义序列。要使用逐字字符串文本，请在字符串的开头引号前编写 @ 符号。然后，可以在开头和结束引号之间输入反斜杠、制表符和换行符。例如，可以使用 Enter 键输入一个或多个换行符。然后，逐字字符串文本将跨越两行或多行。

虽然逐字字符串文本适用于包含反斜杠和单引号的文本，但当需要在文本中包含双引号时，会出现一个复杂情况。这是因为双引号用于指示文本的开始和结束。因此，要在逐字字符串文本中包含双引号，必须输入两个双引号。

此时，您可能会想知道何时应该使用转义序列在字符串中包含特殊字符，何时应该使用逐字字符串文本。答案是，每种技术都适用于特定类型的编码情况。例如，逐字字符串文本适用于编码文件位置。另一方面，使用转义序列在字符串中包含换行符和制表符通常更容易。因此，您需要熟悉这两种技术。然后，您可以决定哪种技术最适合给定的情况。

### 常见转义序列

| 键 | 描述 |
|---|---|
| \n | 换行 |
| \t | 制表符 |
| \r | 回车 |
| \\ | 反斜杠 |
| \" | 引号 |

### 使用转义序列的示例

| 代码 | 结果 |
|---|---|
| string code = "JSPS";<br>decimal price = 49.50m;<br>string result =<br> "Code: " + code + "\n" +<br> "Price: $" + price + "\n"; | Code: JSPS<br>Price: $49.50 |
| string names = "Joe\tSmith\rKate\tLewis\r"; | Joe Smith<br>Kate Lewis |
| string path = "c:\\c#\\.net\\files"; | c:\c#.net\files |
| string message =<br> "Type \"x\" to exit"; | Type "x" to exit |

### 使用逐字字符串文本的示例

| 代码 | 结果 |
|---|---|
| string names = @"Joe Smith<br>Kate Lewis"; | Joe Smith<br>Kate Lewis |
| string path = @"c:\c#.net\files"; | c:\c#.net\files |
| string message =<br> @"Type "x" to exit"; | Type "x" to exit |

### 描述

- 在字符串中，可以使用转义序列来包含某些类型的特殊字符。
- 要编写逐字字符串文本，可以编写 @ 符号，后跟一个开头双引号，后跟字符串，后跟一个结束双引号。在字符串中，可以输入反斜杠、制表符、换行符和其他特殊字符，而无需使用转义序列。但是，要在逐字字符串文本中输入双引号，必须输入两个双引号。

## 如何转换数据类型

在第 3 章中，您了解了类的用法，类为从类实例化的对象提供属性和方法。现在，您将了解 *结构*，结构与类类似。然后，您将学习如何使用这些结构和类将数据从一种类型转换为另一种类型。

### 定义数据类型的 .NET 结构和类

图 4-10 总结了定义数据类型的结构和类，以及可用于处理这些结构和类的 C# 关键字。例如，要处理 Decimal 结构，请使用 decimal 关键字。要处理 Int32 结构，请使用 int 关键字。要处理 String 类，请使用 string 关键字。

当将变量声明为结构支持的数据类型之一时，该变量是 *值类型*。这意味着该变量存储其自己的数据。例如，如果将变量声明为 decimal 类型，则该变量存储 decimal 值。此外，如果将该变量赋值给另一个 decimal 变量，则新变量将存储该值的单独副本。

相比之下，当将变量声明为类支持的数据类型之一时，将从类创建一个对象。然后，该变量存储对对象的引用，而不是对象本身。因此，对象数据类型称为 *引用类型*。

在此图中，.NET Framework 定义的两个引用类型是 string 和 object。因此，当将变量声明为 string 时，该变量持有对 String 对象的引用，该对象包含字符串的数据。结果，两个或多个变量可以引用同一个 String 对象。

除了 String 类之外，.NET Framework 还提供了一个泛型 Object 类。可以使用从此类创建的变量来持有对任何类型对象的引用。您将在第 14 章中了解有关使用 Object 类的更多信息。

### 定义值类型的常见 .NET 结构

| 结构 | C# 关键字 | 值类型持有的内容 |
| :--- | :--- | :--- |
| Byte | byte | 8 位无符号整数 |
| Int16 | short | 16 位有符号整数 |
| Int32 | int | 32 位有符号整数 |
| Int64 | long | 64 位有符号整数 |
| Single | float | 单精度浮点数 |
| Double | double | 双精度浮点数 |
| Decimal | decimal | 96 位 decimal 值 |
| Boolean | bool | true 或 false 值 |
| Char | char | 单个字符 |

### 定义引用类型的常见 .NET 类

| 类名 | C# 关键字 | 引用类型持有的内容 |
| :--- | :--- | :--- |
| String | string | 对 String 对象的引用 |
| Object | object | 对任何类型对象的引用 |

### 描述

- .NET Framework 中的每个内置数据类型都由结构或类支持。使用 C# 关键字引用数据类型时，实际上是在使用关联结构或类的别名。
- 结构定义值类型，该类型存储其自己的数据。
- 类定义引用类型。引用类型不存储数据本身。相反，它存储对存储数据的内存区域的引用。
- 此图中显示的所有结构和类都位于 .NET Framework 的 System 命名空间中。

### 注意

- .NET Framework 还为图 4-1 中列出的其他内置数据类型提供了结构。

