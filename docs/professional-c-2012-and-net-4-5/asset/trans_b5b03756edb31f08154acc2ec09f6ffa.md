

| 方法 | 说明 |
|---|---|
| GetNextTextElement | 返回指定字符串的第一个文本元素（基字符及所有组合字符） |
| GetTextElementEnumerator | 返回一个 TextElementEnumerator 对象，用于遍历字符串的所有文本元素 |
| ParseCombiningCharacters | 返回引用字符串所有基字符的整数数组 |

**注意** 单个显示字符可以包含多个 Unicode 字符。为解决此问题，在编写面向国际市场的应用程序时，请勿使用 char 数据类型，而应使用 string。字符串可以包含同时具有基字符和组合字符的文本元素，而 char 则不能。

## 文化和区域

世界被划分为多种文化和区域，应用程序必须了解这些文化和区域差异。文化是基于用户语言和文化习惯的一组偏好设置。RFC 1766 (http://www.ietf.org/rfc/rfc1766.txt) 定义了全球通用的文化名称，具体取决于语言以及国家或地区。示例包括 en-AU、en-CA、en-GB 和 en-US，分别对应澳大利亚、加拿大、英国和美国的英语。

System.Globalization 命名空间中最重要的类可能是 CultureInfo。CultureInfo 表示一种文化，并定义与该文化一起使用的日历、数字和日期格式以及字符串排序规则。

RegionInfo 类表示区域设置（例如货币），并指示该区域是否使用公制系统。某些区域可以使用多种语言。以西班牙区域为例，它拥有巴斯克语 (eu-ES)、加泰罗尼亚语 (ca-ES)、西班牙语 (es-ES) 和加利西亚语 (gl-ES) 文化。类似于一个区域拥有多种语言，一种语言也可以在不同地区使用；例如，西班牙语在墨西哥、西班牙、危地马拉、阿根廷和秘鲁等国家使用（仅举几例）。

本章后面将介绍一个示例应用程序，演示文化和区域的这些特性。

## 特定、中性和不变文化

在 .NET Framework 中使用文化时，需要区分三种类型：特定文化、中性文化和不变文化。特定文化与前一节中描述的 RFC 1766 定义的真实存在的文化相关联。特定文化可以映射到中性文化，例如，de-DE（德国的德语）是德语语言的特定文化，de-DE、de-CH、de-AT 是德语（Deutsch）的标准。AT、DE 和 CH 分别是奥地利、德国和瑞士的简称。

![](img/9fdff676649c44eb6299d9627f96c2c3_866_0.png)

翻译应用程序时，通常不需要为每个区域进行翻译；奥地利和德国的德语之间差异不大。与使用特定文化相比，可以使用中性文化来本地化应用程序。

不变文化不依赖于真实文化。在将格式化的数字或日期存储到文件中，或通过网络发送到服务器时，使用不依赖于任何用户设置的文化是最佳选择。

图 28-2 显示了文化类型之间的关系。

**图 28-2**

## CurrentCulture 和 CurrentUICulture

设置文化时，需要区分用于用户界面的文化和用于数字及日期格式的文化。文化与线程相关联，利用这两种文化类型，可以向线程应用两个文化设置。Thread 类具有 CurrentCulture 和 CurrentUICulture 属性。CurrentCulture 属性用于设置格式和排序选项所用的文化，而 CurrentUICulture 属性用于用户界面的语言。

用户可以通过 Windows 控制面板中的“区域和语言”选项更改 CurrentCulture 的默认设置（请参阅图 28-3）。使用此配置，还可以更改该文化的数字格式、时间格式和日期格式的默认值。

CurrentUICulture 不依赖于此配置。CurrentUICulture 设置随操作系统的语言而变化。可以从控制面板的“添加语言”设置中添加其他语言，如图 28-4 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_867_0.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_867_1.png)

这些设置提供了非常好的默认值，在许多情况下，您无需更改默认行为。如果需要更改文化，可以轻松地将线程的两个文化都更改为（例如）西班牙文化，如以下代码片段所示：

```
System.Globalization.CultureInfo ci = new
System.Globalization.CultureInfo("es-ES");
System.Threading.Thread.CurrentThread.CurrentCulture = ci;
System.Threading.Thread.CurrentThread.CurrentUICulture = ci;
```

了解如何设置文化后，以下部分将讨论数字和日期格式，它们受 CurrentCulture 设置的影响。

## 数字格式

System 命名空间中的 Int16、Int32、Int64 等数字结构具有重载的 ToString 方法。该方法可用于根据区域设置创建数字的不同表示形式。对于 Int32 结构，ToString 有以下四个重载版本：

```
public string ToString();
public string ToString(IFormatProvider);
public string ToString(string);
public string ToString(string, IFormatProvider);
```

不带参数的 ToString 返回不带格式选项的字符串。您还可以传递一个字符串和一个实现 IFormatProvider 的类。

该字符串指定表示形式的格式。格式可以是标准数字格式字符串或自定义数字格式字符串。对于标准数字格式，预定义的字符串中，C 指定货币表示法，D 创建十进制输出，E 创建科学计数法输出，F 创建定点输出，G 创建常规输出，N 创建数字输出，X 创建十六进制输出。使用自定义数字格式字符串，可以指定位数、分节符和分组分隔符、百分比表示法等。自定义数字格式字符串 ###,### 表示由分组分隔符分隔的两个 3 位数字块。

NumberFormatInfo、DateTimeFormatInfo 和 CultureInfo 类实现了 IFormatProvider 接口。该接口定义了一个名为 GetFormat 的方法，用于返回格式对象。

NumberFormatInfo 可用于定义数字的自定义格式。使用 NumberFormatInfo 的默认构造函数，将创建一个不依赖于文化（即不变）的对象。通过使用 NumberFormatInfo 的属性，可以更改所有格式选项，例如正号、百分号、数字组分隔符、货币符号等。从静态属性 InvariantInfo 返回一个只读的、不依赖于文化的 NumberFormatInfo 对象。从静态属性 CurrentInfo 返回一个 NumberFormatInfo 对象，其格式值基于当前线程的 CultureInfo。

要创建下一个示例，可以从一个简单的控制台项目开始。在此代码中，第一个示例显示按线程文化格式化的数字（此处：英语 - 美国，即操作系统设置）。第二个示例使用带有 IFormatProvider 参数的 ToString 方法。由于 CultureInfo 实现了 IFormatProvider，因此请使用法语文化创建 CultureInfo 对象。第三个示例更改线程的文化。通过使用 Thread 实例的 CurrentCulture 属性将文化更改为德语（代码文件 NumberAndDateFormatting/Program.cs）：

```
using System;
using System.Globalization;
using System.Threading;

namespace NumberAndDateFormatting
{

