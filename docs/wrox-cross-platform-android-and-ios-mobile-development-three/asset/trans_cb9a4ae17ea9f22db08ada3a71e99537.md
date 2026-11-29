
同名：MyImage.jpg。然后我们使用 PathForResource() 方法提供指向要显示的正确本地化图像的路径。

```
var imageName = NSBundle.MainBundle.PathForResource("MyImage", "jpg");
UIImage image = UIImage.FromFile(imageName);
MyImage.Image = image;
```

图 12-7 显示了结果。

![](img/8f0825854326e68f873b72966000c7ec_299_0.png)

这种方法的缺点是，您必须在每个特定于语言的目录中提供本地化图像 — 否则将导致 ArgumentNullException 引用。PathForResource 仅根据语言设置确定正确的路径；它不会验证图像是否存在。

如果某个图像仅需要为少数支持的语言进行本地化，您可以考虑将图像的路径作为可本地化字符串；例如，将图像放在 en.lproj 文件夹中，并在 Localizable.strings 中引用其完整路径。

```
/* Path to image that isn't usually localized */
"en.lproj/CommonImage.jpg" = "en.lproj/CommonImage.jpg";
```

然后在代码中这样创建图像：

```
var imageName = NSBundle.MainBundle.LocalizedString
("en.lproj/CommonImage.jpg",
"Path to image that isn't usually localized");
UIImage image = UIImage.FromFileUncached(imageName);
MyImage.Image = image;
```

这意味着，对于未为该键赋值的任何语言，都将自动显示英文图像。对于确实需要自定义图像的语言（例如本示例中的日语），请将本地化的 CommonImage.jpg 放在 ja.lproj 文件夹中，并将此键值对添加到 ja.lproj/Localizable.strings：

```
/* Path to image that isn't usually localized */
"en.lproj/CommonImage.jpg" = "ja.lproj/CommonImage.jpg";
```

> 如果在 Localizable.strings 文件中包含图像路径，请务必指示翻译人员如何处理它们，以免他们尝试将字符串作为短语进行翻译。如果您的翻译人员同时还在翻译并提供更新后的图像，请务必事先就正确的尺寸、文件格式、字体、样式和颜色达成一致，以确保本地化图像能够无缝融入您的应用程序。

## 本地化应用图标和名称

本地化应用程序图标并非总是必要的 — 由于在 iPhone 上渲染时尺寸较小，图标很少包含文本 — 但是，您可能仍希望根据用户的语言显示不同的图标。

只需将本地化的应用程序图标放在名为 icon.png 的相关特定于语言的目录中。本地化图标已添加到章节下载中的 Localization02 示例。

应用程序名称通常在 MonoDevelop 项目属性或手动添加的 Info.plist 文件中设置（如第 8 章所述）。可以通过将特别命名的 InfoPlist.strings 文件添加到特定于语言的目录来本地化 Info.plist 文件中的条目。

表 12-2 显示了添加到项目中以提供本地化应用程序名称的两个额外文件。

| ES.LPROJ/INFOPLIST.STRINGS | FR.LPROJ/INFOPLIST.STRINGS |
|---|---|
| "CFBundleDisplayName" = "L10n-es"; | "CFBundleDisplayName" = "L10n-fr"; |

图 12-8 显示了包含 InfoPlist 和图标文件的目录结构以及本地化图标和应用程序名称的最终结果。iPhone OS 会缓存图标图像，因此如果在测试过程中来回切换时不总是看到更新的图像，请完全删除应用程序并重新安装。

## 显示“双字节”字符

“双字节字符集”这一术语常用于指代中文、日文和韩文等文字，因为从历史上看，它们存储大多数字符需要两个字节，而大多数西方语言只需要一个字节。随着 Unicode 及其各种编码（UTF-8 最为常见）的广泛接受，“双字节”区别已变得无关紧要 — iPhone 支持包括日文、韩文和中文在内的多种复杂文字。

不幸的是，MonoDevelop（版本 2.2）似乎不喜欢编辑包含某些这些字符的 .strings 文件。解

![](img/8f0825854326e68f873b72966000c7ec_300_0.png)

决方案是使用 Xcode — 图 12-9 显示了 Xcode 中代码下载的 ja.lproj/Localizable.strings 文件以及 iPhone 模拟器上的输出结果。

![](img/8f0825854326e68f873b72966000c7ec_301_0.png)

图 12-9

## 格式化日期、时间、数字和货币

另一个需要根据用户偏好进行自定义的重要事项是用于显示日期、时间和数字的格式。当数据的格式可能导致完全不同的含义时，这一点尤其关键；例如，显示为 3/12 的日期在美国表示 3 月 12 日，但在许多其他国家表示 12 月 3 日。

由于 MonoTouch C# 代码通常会使用 .NET Framework 类进行字符串和日期/时间处理，这些方法需要尊重用户设置的偏好。System.Globalization 中的 CultureInfo 类是 .NET 中 NSLocale 的“等效物”。CurrentCulture 和 CurrentUICulture 这两个属性告诉我们 .NET Framework 在格式化输出时将使用哪个区域。

代码下载中的第三个示例 — Localization03 — 添加了更多显示标签以展示本地化格式的工作原理。首先，它使用两个标签来显示当前使用的 CultureInfo 设置。这些值通常（但不总是）与您之前了解的 LocaleIdentifier 相同 — .NET 和 iPhone OS 支持的区域设置集并不相同，这就是它们有时会不同的原因（例如，es-US 可以在 iPhone 上选择，但不受 .NET 支持）。

```
MonoCultureLabel.Text =
System.Globalization.CultureInfo.CurrentCulture.ToString();
MonoUICultureLabel.Text =
System.Globalization.CultureInfo.CurrentUICulture.ToString();
```

在验证 .NET Framework 确实反映了 iPhone 的区域设置后，以下代码行显示了输出区域感知日期和时间的最简单方法：

```
DateLabel.Text = "LongDate " + DateTime.Now.ToLongDateString();
DateLabel2.Text = "ShortDate " + DateTime.Now.ToShortDateString();
DateLabel3.Text = "LongTime " + DateTime.Now.ToLongTimeString();
DateLabel4.Text = "ShortTime " + DateTime.Now.ToShortTimeString();
```

许多未经国际化的应用程序使用自定义格式字符串来实现特定输出（例如 ToString("dd-MMM-yyyy")，其输出 03-Mar-2010）。尽管该输出在英语中可能很理想，但可能不符合其他语言用户的预期。使用区域感知的内置格式是实现所有用户都能理解的用户界面的最佳方式。

同样的考虑也适用于显示货币和数字。未经国际化的代码可能使用 "$" + someValue 来显示价格，但许多国家有不同的货币符号，在某些地方习惯将符号放在价格末尾（而不是开头）。小数点和千位分隔符在不同文化中也有所不同 — 例如，有时小数点是逗号，分隔符是空格。这两行代码显示了显示货币和格式化数字的语法：

```
NumberLabel.Text = "Currency " + String.Format("{0:c}", 5432.11);
NumberLabel2.Text = "Thousands " + String.Format("{0:n}", 123456789.01);
```

这些示例的本地化输出如图 12-10 所示。

> 显示不同货币时，请记住，由您的代码负责执行任何转换，以确保显示正确的金额。

![](img/8f0825854326e68f873b72966000c7ec_302_0.png)

图 12-10

## 管理实际应用程序中的 LOCALIZABLE.STRINGS

在类似于章节下载中的示例应用程序中，您只会发现少量对 LocalizedString 的调用，这使得使用所有已用键保持 Localizable.strings 文件更新相对容易。

但是，在大型应用程序中，跟踪所有需要翻译的字符串会更加困难，因为 LocalizedString 的调用会分布在整个代码库中。每次添加、删除或修改可本地化字符串时，都需要记住更新 .strings 文件以反映代码中的更改。提取所有键和注释以创建要发送翻译的基础 .strings 文件可能会变成一项非常耗时的手动任务。

### genstrings

为了帮助 Objective-C 程序员从代码中提取所有可本地化字符串，Apple 提供了一个名为 genstrings 的工具。开发人员使用 genstrings 来解析其源代码以查找对 LocalizedString 方法的调用，提取参数并创建要翻译的 Localizable.strings 文件（或文件）。

不幸的是，genstrings 工具只能解析 C、Objective-C 和 Java 代码，因此无法与 MonoTouch 一起使用。

### ngenstrings

本章下载包含一个名为 ngenstrings 的项目，它执行与 Apple 工具相同的功能，但适用于 MonoTouch 项目。它的工作方式略有不同 — 它不是解析源代码，而是解析由 MonoDevelop 编译的 .NET 程序集 — 但输出是相同的：您可以翻译然后包含在应用程序中的 .strings 文件。

ngenstrings 不仅从代码中提取键和默认值，还提取您在某些 LocalizedString() 方法重载中包含的任何注释。这有助于翻译人员理解每段文本的上下文（假设您的注释良好），并最终提高其翻译质量，从而提高您的本地化应用程序质量。

### 使用 ngenstrings

在章节下载中找到 ngenstrings.exe 和 lib.dll，并将其保存到 Mac 的 Applications 文件夹中。然后，您可以按照以下步骤从国际化应用程序自动生成 .strings 文件：

- 1. 在 Debug 模式下为 iPhone 模拟器编译您的应用程序。（Release 模式也可以，但步骤 3 中指定的文件夹会不同。）

- 2. 使用 MonoDevelop 上下文菜单查找应用程序文件的位置，如图 12-11 所示。该目录将包含一个 /bin/ 文件夹；.NET 程序集位于 /bin/iPhoneSimulator/Debug/。

![](img/8f0825854326e68f873b72966000c7ec_303_0.png)

图 12-11
