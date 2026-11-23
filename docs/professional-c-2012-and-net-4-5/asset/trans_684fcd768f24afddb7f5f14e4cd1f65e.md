

```
WeakEventManager<CarDealer, CarInfoEventArgs>.AddHandler(dealer,
"NewCarInfo", michael.NewCarIsHere);
dealer.NewCar("Mercedes");
var sebastian = new Consumer("Sebastian");
WeakEventManager<CarDealer, CarInfoEventArgs>.AddHandler(dealer,
"NewCarInfo", sebastian.NewCarIsHere);
dealer.NewCar("Ferrari");
WeakEventManager<CarDealer, CarInfoEventArgs>.RemoveHandler(dealer,
"NewCarInfo", michael.NewCarIsHere);
dealer.NewCar("Red Bull Racing");
```

## 摘要

本章介绍了委托、lambda表达式和事件的基础知识。你学习了如何声明委托并将方法添加到委托列表；学习了如何使用lambda表达式实现由委托调用的方法；以及学习了声明事件处理程序以响应事件的过程，还学习了如何创建自定义事件并使用引发事件的模式。

作为.NET开发人员，你将广泛使用委托和事件，尤其是在开发Windows应用程序时。事件是.NET开发人员监控应用程序执行期间发生的各种Windows消息的手段。否则，你将不得不监控WndProc函数并捕获WM_LBUTTONDOWN消息，而不是为按钮获取鼠标 +156 事件。

在大型应用程序的设计中使用委托和事件可以减少依赖和层间的耦合。这使你能够开发具有更高可重用性的组件。

Lambda表达式是委托的C#语言特性。使用它们，你可以减少需要编写的代码量。Lambda表达式不仅用于委托，如你在第11章“语言集成查询”中将看到的那样。

下一章介绍字符串和正则表达式的用法。

## 字符串和正则表达式

### 本章内容

- 构建字符串
- 格式化表达式
- 使用正则表达式

### 本章WROX代码下载

本章的wrox.com代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314425 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- Encoder.cs
- Encoder2.cs
- FormattableVector.cs
- RegularExpressionPlayground.cs
- StringEncoder.cs

字符串自本书开始就一直被使用，但你可能没有意识到，C#中string关键字实际所指的映射是System.String .NET基类。System.String是一个非常强大且多功能的类，但绝非.NET中唯一的字符串相关类。本章首先回顾System.String的特性，然后探讨使用其他一些.NET类（特别是System.Text和System.Text.RegularExpressions命名空间中的类）可以对字符串做的一些巧妙操作。本章涵盖以下领域：

- 构建字符串 — 如果你正在对字符串进行重复修改 — 例如，在显示字符串或将其传递给其他方法或应用程序之前构建一个长字符串 — String类可能效率很低。当你遇到这种情况时，另一个类System.Text.StringBuilder更合适，因为它正是为这种场景设计的。
- 格式化表达式 — 本章将更深入地探讨在过去几章中Console.WriteLine()方法所使用的格式化表达式。这些格式化表达式使用两个有用的接口IFormatProvider和IFormattable进行处理。通过在你自己的类上实现这些接口，你可以定义自己的格式化序列，以便Console.WriteLine()和类似的类以你指定的方式显示你的类的值。
- 正则表达式 — .NET还提供了非常复杂的类，用于处理需要识别或提取满足某些相当复杂条件的子字符串的情况；例如，查找字符串中重复字符或字符集的所有出现；查找所有以“s”开头且至少包含一个“n”的单词；或符合员工ID或社会安全号码格式的字符串。虽然你可以使用String类编写方法来执行这种处理，但编写此类方法很麻烦。相反，一些类（特别是System.Text.RegularExpressions中的类）旨在执行这种处理。

### 检查System.String

在深入探讨其他字符串类之前，本节简要回顾String类本身中可用的一些方法。

System.String是一个专门设计用于存储字符串并允许对字符串进行大量操作的类。此外，由于这种数据类型的重要性，C#有自己的关键字和相关语法，使得使用此类操作字符串变得特别容易。

你可以使用运算符重载来连接字符串：

```
string message1 = "Hello"; // returns "Hello"
message1 += " There"; // returns "Hello There"
string message2 = message1 + "!"; // returns "Hello There!"
```

C#还允许使用类似索引器的语法提取特定字符：

```
string message = "Hello";
char char4 = message[4]; // returns 'o'. Note the string is zero-indexed
```

这使你能够执行替换字符、删除空白和更改大小写等常见任务。下表介绍了关键方法。

| 方法 | 描述 |
| :--- | :--- |
| Compare | 比较字符串内容，在评估某些字符之间的等效性时考虑区域性（语言环境）。 |
| CompareOrdinal | 与Compare相同，但不考虑区域性。 |
| Concat | 将单独的字符串实例合并为单个实例。 |
| CopyTo | 将从所选索引开始的特定数量的字符复制到全新的数组实例中。 |
| Format | 格式化包含各种值和格式说明符的字符串，用于指定每个值应如何格式化。 |
| IndexOf | 在字符串中定位给定子字符串或字符的第一个出现位置。 |
| IndexOfAny | 在字符串中定位一组字符中任意一个字符的第一个出现位置。 |
| Insert | 在指定索引处将一个字符串实例插入到另一个字符串实例中。 |
| Join | 通过组合字符串数组构建新字符串。 |
| LastIndexOf | 与IndexOf相同，但查找最后一个出现位置。 |
| LastIndexOfAny | 与IndexOfAny相同，但查找最后一个出现位置。 |
| PadLeft | 通过在字符串左侧添加指定的重复字符来填充字符串。 |
| PadRight | 通过在字符串右侧添加指定的重复字符来填充字符串。 |
| Replace | 将字符串中给定字符或子字符串的出现替换为另一个字符或子字符串。 |
| Split | 将字符串拆分为子字符串数组；在出现给定字符的任何位置进行拆分。 |
| Substring | 检索从字符串中指定位置开始的子字符串。 |
| ToLower | 将字符串转换为小写。 |
| ToUpper | 将字符串转换为大写。 |
| Trim | 删除前导和尾随空白。 |

> 注意 请注意，此表并不全面；它旨在让你了解字符串提供的功能。

### 构建字符串

如你所见，String是一个功能极其强大的类，实现了大量非常有用的方法。但是，String类有一个缺点，使得对给定字符串进行重复修改时效率非常低 — 它实际上是一个不可变数据类型，这意味着在初始化字符串对象后，该字符串对象永远不会改变。那些看似修改字符串内容的方法和运算符实际上会创建新字符串，在必要时复制旧字符串的内容。例如，请考虑以下代码：

```
string greetingText = "Hello from all the guys at Wrox Press. ";
greetingText += "We do hope you enjoy this book as much as we enjoyed writing it.";
```

当此代码执行时，首先创建一个System.String类型的对象并将其初始化为保存文本“Hello from all the guys at Wrox Press .”（注意句点后的空格）。发生这种情况时，.NET运行时在字符串中分配刚好足够容纳此文本的内存（39个字符），并将变量greetingText设置为引用此字符串实例。

在下一行中，从语法上看，似乎正在向字符串添加更多文本，但实际上并非如此。相反，会创建一个新的字符串实例，分配刚好足够存储组合文本的内存 — 总共103个字符。原始文本“Hello from all the people at Wrox Press.”将被复制到这个新字符串实例中，并附加上额外文本“We do hope you enjoy this book as much as we enjoyed writing it.”。然后，更新变量greetingText中存储的地址，因此该变量正确指向新的字符串对象。旧的字符串对象现在未被引用 — 没有变量引用它 — 因此下次垃圾回收器运行以清理应用程序中任何未使用的对象时，它将被移除。

单独来看，这似乎不算太糟，但假设你想通过将字符串中每个字符的ASCII值加1来创建一个非常简单的加密方案。这将把字符串更改为“Ifmmp xpsme bmm uif nvst bu Xspy Qsfgu. XF ep ipqf spv fokpzs uijt cppl bt nvdi bt xf fokpzfe xsjujoh ju.”。实现此目的有几种方法，但最简单的（如果你限制自己使用String类）几乎可以肯定也是最高效的方法是使用String.Replace()方法，它

