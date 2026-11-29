

## 国际化应用程序

要国际化一个应用程序，你必须能够：

- 检测用户想要查看的语言。
- 检测用户选择的区域设置（也称为 locale）。
- 根据这些设置显示所有文本、数字、日期、图像、颜色等。
- 接受并验证用户使用其首选语言的输入。

iPhone OS 和 .NET SDK 提供了可协助你完成所有这些任务的框架，前提是你构建代码以利用它们。本章重点介绍 MonoTouch 公开/支持的内置 iPhone OS 国际化和本地化功能，并在相关地方提及 .NET `System.Globalization` 类。

## 更改语言和区域设置

你通过“设置” > “通用” > “国际化”屏幕配置 iPhone 的语言和区域信息。

更改 iPhone 的语言会导致操作系统显示主屏幕，所有文本都翻译成所选语言。支持该语言的应用程序也将以该语言显示内容。

> 选择一种语言并不意味着任何特定的区域/locale 设置。

在 iPhone 上启用键盘允许输入不同的语言（及其对应的字符）。

更改 iPhone 的区域格式会影响日期、数字和日历的格式。

在编写使用这些设置的代码之前，图 12-2 向你展示了如何在模拟器上更改它们（真实设备上存在更多不相关的选项）。在更改语言之前先设置区域格式更容易，因为语言更改会导致操作系统重新加载主屏幕（需要一两秒钟）。

在将手机或模拟器更改为你无法阅读的语言之前，请记住这些选项的位置，否则将它们改回母语可能会很棘手。如果你确实忘记了，可以随时在模拟器中使用“重置内容和设置”菜单选项。

![](img/8f0825854326e68f873b72966000c7ec_291_0.png)

## 图 12-2

你在这些屏幕上做出的选择会影响 iPhone 原生类和 .NET 显示内容的方式，两者都使用相同的标准来识别语言和区域。该标准由两部分组成：

- 语言代码：两个字母的 ISO 639-1 代码是识别语言的首选方法。常见示例是 en 表示英语，ja 表示日语，es 表示西班牙语，fr 表示法语，de 表示德语。
- 区域代码：两个字符的 ISO 3166-1 代码，用于识别说某种语言的区域或 locale（例如，US 表示美国，FR 表示法国，ES 表示西班牙）。

这两个值组合起来构成一个 locale。有时区域代码与语言代码相同，例如 fr-FR 表示在法国使用的法语，es-ES 表示在西班牙使用的西班牙语。相比之下，一些 iPhone 用户会使用 fr-CA（在加拿大使用的法语）或 es-US（在美国使用的西班牙语）。英语的常见区域代码包括 en-US、en-GB、en-CA、en-AU 和 en-NZ（分别代表美国、英国、加拿大、澳大利亚和新西兰）。

除了由语言和区域代码定义的 locale 之外，还有一些自定义 locale 标记，例如 zh-Hans（简体中文脚本）和 zh-Hant（繁体中文脚本），它们不与特定区域相关联。

> 前面的文本中的 locale 标识符使用了 .NET 格式，用短语 (-) 分隔语言和区域。iPhone OS 方法改用下划线 (_)。
>
> 本章同时使用这两种格式，因为一些示例使用调用 iPhone 框架的 MonoTouch 方法，而其他示例使用 .NET 类库（在 System.Globalization 命名空间中）。
>
> 两者都遵循语言代码小写、区域代码大写的约定。

## 显示多种语言

不考虑其他语言构建应用程序的开发人员经常将文本“硬编码”到应用程序中——在 iPhone 上，文本可能位于常量或变量中，直接分配给 UIKit 对象

```
var greeting = "Hello world";
MyLabel.Text = "First name:";
```

甚至嵌入在定义视图的 XIB 文件中。图像、音频和视频资源也可能以类似方式“硬编码”。这样的应用程序尚未国际化，因此无法本地化（除非开发人员进入代码并将每个特定于语言的部分替换为另一种语言的等效项）。

国际化过程要求将文本、图像等与代码分离，以便你可以为每个 locale 创建该内容的不同版本。一旦分离了内容，你只需根据用户的语言和 locale 设置加载正确的值即可。

iPhone OS 通过以下功能促进国际化：

- 语言特定的 (.lproj) 文件夹：你可以将某些内容（如图像和 .strings 文件，稍后将详细介绍）放在这些文件夹中，当调用以下两种方法时，操作系统将知道在哪里查找它们。文件夹按其内容的两个字符语言代码命名，例如 en.lproj、fr.lproj 和 es.lproj。
- .strings 文件：特殊格式的文本文件，包含单个字符串片段的翻译。每个语言特定文件夹中的默认文件称为 Localizable.strings。
- LocalizedString() 方法：从 .strings 文件加载本地化字符串。
- PathForResource() 方法：解析语言特定文件夹中本地化图像或其他文件类型的路径。

图 12-3 显示了语言特定文件夹和 .strings 文件的结构。以下各节描述了它们的工作原理。

.strings 文件格式是允许注释的键值对集合。“标准”格式的示例显示在清单 12-1 中——请注意键和值都用引号括起来，行以分号结尾。文件中允许使用 C 风格注释，以向翻译人员提供指示或说明，翻译人员应仅编辑加粗的文本。Apple 建议将这些文件保存为 UTF-16 编码（尽管 UTF-8 编码也可用）。

![](img/8f0825854326e68f873b72966000c7ec_293_0.png)

## 清单 12-1：.strings 标准文件格式

```
/* comment to aid translation */
"text to translate (key)" = "translation (value);
/* this text has a newline */
"text with escaped\nnewline" = "translation with escaped\nnewline";
/* this text has quotes */
"text with escaped \"quotes\"" = "translation with escaped \"quotes\"";
/* this text has greater-than and less-than */
"text with angles" = "this text has < angle brackets >";
```

.strings 文件也可以使用属性列表 (.plist) 格式，但仍应具有相同的 .strings 文件扩展名。清单 12-2 以属性列表 XML 格式显示了相同的数据——请注意，使用此格式时，不同字符需要进行“转义”：允许引号和换行符，但大于号/小于号必须进行 XML 实体编码。此类文件使用 UTF-8 编码保存（如 XML 中指定）。

## 清单 12-2：使用 XML plist 格式的 .strings 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<!-- comment to aid translation -->
<key>text to translate (key)</key>
<string>translation (value)</string>
<!-- this text has a newline -->
<key>text with escaped
newline</key>
<string>translation with escaped
newline</string>
<!-- this text has quotes -->
<key>text with escaped "quotes"</key>
<string>translation with escaped "quotes"</string>
<!-- this text has greater-than and less-than -->
<key>text with angles</key>
<string>this text has &lt; angle brackets &gt; </string>
</dict>
</plist>
```

大多数 Apple 提供的示例使用标准格式，但两种格式在 MonoTouch/MonoDevelop 中都能正常工作。使用属性列表编辑器应用程序时，请记住以正确的文件类型（在此例中为 XML）另存为。

> Apple 的 SDK 参考文档明确指出：“在 iPhone OS 中，查找本地化资源时，包接口不会考虑方言或脚本信息；只考虑语言标识符代码。因此，如果你的项目包含同时具有语言和区域标识符的语言特定项目目录，则会忽略这些目录。”
>
> 这意味着你只应为两个字符的语言代码（例如 en、es、fr、ja 等）创建语言特定的目录。虽然 MacOS 支持区域特定的 .lproj 文件夹（例如 fr-CA），但 iPhone OS 不支持。

## 显示翻译后的文本

章节下载中的第一个示例——Localization01——会根据用户设置以不同语言显示一些简单的字符串。

首先将两个标签添加到新 iPhone MonoTouch 项目的 MainWindow，并添加以下两行来设置它们的 Text 属性：

```
LocaleLabel.Text = NSLocale.CurrentLocale.LocaleIdentifier;
LanguageLabel.Text = NSLocale.PreferredLanguages[0];
```

这些方法允许你的代码检索用户的设置：

- NSLocale：提供有关设备上当前语言和 locale 设置信息的类。
- CurrentLocale：提供有关用户选择的区域的信息。LocaleIdentifier 以先前讨论的格式返回代码，例如 en_US。
- PreferredLanguages：提供将按搜索顺序排列的语言代码列表。它是一个两个字母语言代码的数组，第一个元素反映用户的语言选择。

