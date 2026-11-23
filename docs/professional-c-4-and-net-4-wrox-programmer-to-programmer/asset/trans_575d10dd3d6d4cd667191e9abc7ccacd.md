

代码；在这种情况下，特性可以放在源代码的任何位置，但需要以 assembly 或 module 关键字为前缀：

```
[assembly: SomeAssemblyAttribute(Parameters)]
(module: SomeAssemblyTarget(Parameters))
```

使用自定义特性的有效目标元素时，可以使用按位 OR 运算符组合这些值。例如，如果要指示 FieldName 特性可以同时应用于属性和字段，则应编写：

```
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Field,
 AllowMultiple=false,
 Inherited=false)]
public class FieldNameAttribute: Attribute
```

还可以使用 AttributeTargets.All 来指示特性可以应用于所有类型的程序元素。AttributeUsage 特性还包含另外两个参数，AllowMultiple 和 Inherited。这些参数使用 <ParameterName>=<ParameterValue> 语法指定，而不仅仅是为这些参数提供值。这些参数是可选的——如果需要，可以省略它们。

AllowMultiple 参数指示特性是否可以多次应用于同一项。此处将其设置为 false 表示，如果编译器看到类似以下内容，应引发错误：

```
[FieldName("SocialSecurityNumber")]
[FieldName("NationalInsuranceNumber")]
public string SocialSecurityNumber
{
 // etc.
```

如果将 Inherited 参数设置为 true，则应用于类或接口的特性也会自动应用于所有派生类或接口。如果将特性应用于方法或属性，它也会自动应用于该方法或属性的任何重写，以此类推。

## 指定特性参数

本节将探讨如何指定自定义特性所采用的参数。其工作原理是，当编译器遇到如下语句时，

```
[FieldName("SocialSecurityNumber")]
public string SocialSecurityNumber
{
 // etc.
```

编译器会检查传递给特性的参数（即字符串），并查找接受这些参数的特性构造函数。如果编译器找到合适的构造函数，则会将指定的元数据发出到程序集。如果编译器找不到合适的构造函数，则会发生编译错误。如本章后面所述，反射涉及从程序集读取元数据（特性）并实例化它们所代表的特性类。因此，编译器必须确保存在合适的构造函数，以便允许运行时实例化指定的特性。

在示例中，你为 FieldNameAttribute 提供了一个构造函数，该构造函数接受一个字符串参数。因此，在将 FieldName 特性应用于属性时，必须提供一个字符串作为参数，如前面的示例代码所示。

如果要允许为特性提供不同类型的参数，可以提供不同的构造函数重载，但通常做法是只提供一个构造函数，并使用属性来定义任何其他可选参数，如下文所述。

## 指定可选特性参数

如对 `AttributeUsage` 特性所示，存在一种替代语法，可用于向特性添加可选参数。该语法涉及指定可选参数的名称和值。它通过特性类中的公共属性或字段实现。例如，假设你按如下方式修改了 `SocialSecurityNumber` 属性的定义：

```
[FieldName("SocialSecurityNumber", Comment="This is the primary key field")]
public string SocialSecurityNumber
{
    // etc.
}
```

在这种情况下，编译器会识别第二个参数的 `<ParameterName>=<ParameterValue>` 语法，并不会尝试将此参数与 `FieldNameAttribute` 构造函数匹配。相反，它会查找同名的公共属性或字段（尽管公共字段不被视为良好的编程实践，因此通常你会使用属性），以便用来设置此参数的值。如果要使前面的代码正常工作，则需要向 `FieldNameAttribute` 添加一些代码：

```
[AttributeUsage(AttributeTargets.Property,
 AllowMultiple=false,
 Inherited=false)]
public class FieldNameAttribute: Attribute
{
    private string comment;
    public string Comment
    {
        get
        {
            return comment;
        }
        set
        {
            comment = value;
        }
    }
} // etc
```

## 自定义特性示例：WhatsNewAttributes

本节将开始开发本章开头提到的示例。`WhatsNewAttributes` 提供一个特性，用于指示程序元素上次修改的时间。这是一个比许多其他示例更雄心勃勃的代码示例，因为它由三个独立的程序集组成：

- WhatsNewAttributes 程序集，包含特性的定义
- VectorClass 程序集，包含已应用特性的代码
- LookupWhatsNew 程序集，包含显示已更改项目详细信息的项目

其中，只有 LookupWhatsNew 是你迄今所用类型的控制台应用程序。其余两个程序集是库——它们各自包含类定义，但没有程序入口点。对于 VectorClass 程序集，这意味着已从 VectorCollection 示例中删除了入口点和测试框架类，只保留了 Vector 类。这些类将在本章后面介绍。

通过命令行编译三个相关程序集比较棘手。虽然提供了分别编译所有这些源文件的命令，但你可能更愿意将代码示例（可从 Wrox 网站 www.wrox.com 下载）作为组合的 Visual Studio 解决方案进行编辑，如第 16 章 "Visual Studio 2010" 中所述。下载包含所需的 Visual Studio 2010 解决方案文件。

## WhatsNewAttributes 库程序集

本节从核心 WhatsNewAttributes 程序集入手。源代码包含在文件 WhatsNewAttributes.cs 中，该文件位于本章示例代码的 WhatsNewAttributes 解决方案的 WhatsNewAttributes 项目中。执行此操作的语法非常简单。在命令行中，向编译器提供标志 /target:library。要编译 WhatsNewAttributes，请键入以下内容：

```
csc /target:library WhatsNewAttributes.cs
```

WhatsNewAttributes.cs 文件定义了两个特性类，LastModifiedAttribute 和 SupportsWhatsNewAttribute。特性 LastModifiedAttribute 是用于标记项上次修改时间的特性。它接受两个必需参数（传递给构造函数的参数）：修改日期和包含更改描述的字符串。还有一个名为 issues 的可选参数（为此存在公共属性），可用于描述项的任何未决问题。

在实际中，你可能希望此特性应用于任何内容。为保持代码简单，此处将其用途限制为类和方法。你将允许它多次应用于同一项（AllowMultiple=true），因为某项可能会被修改多次，每次修改都需要用单独的特性实例进行标记。

SupportsWhatsNew 是一个较小的类，表示不接受任何参数的特性。此特性的理念是，它是一个程序集特性，用于标记你正在通过 LastModifiedAttribute 维护文档的程序集。这样一来，稍后检查此程序集的程序就会知道，它正在读取的程序集是你实际使用自动化文档流程的程序集。以下是示例此部分的完整源代码：

```
using System;

namespace WhatsNewAttributes
{
    [AttributeUsage(
       AttributeTargets.Class | AttributeTargets.Method,
       AllowMultiple=true, Inherited=false)]
    public class LastModifiedAttribute : Attribute
    {
        private readonly DateTime _dateModified;
        private readonly string _changes;

        public LastModifiedAttribute(string dateModified, string changes)
        {
            dateModified = DateTime.Parse(dateModified);
            changes = changes;
        }

        public DateTime DateModified
        {
            get { return dateModified; }
        }

        public string Changes
        {
            get { return changes; }
        }

        public string Issues { get; set; }

```

