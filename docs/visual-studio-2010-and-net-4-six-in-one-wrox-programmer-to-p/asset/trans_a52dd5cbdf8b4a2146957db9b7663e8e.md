

文本缓冲区会跟踪其属性，其中一个属性使用键 OrdinaryClassifier 存储，其背后的实例是自定义分类器。GetClassifier 方法的主体只需查询文本缓冲区的属性以获取此实例，如果找不到，则使用指定的委托实例化它。

```
return buffer.Properties.GetOrCreateSingletonProperty<OrdinaryClassifier>(
 delegate ( return new OrdinaryClassifier(ClassificationRegistry); ));
```

第一次调用 GetOrCreateSingletonProperty 会执行实例化，并立即将分类器实例存储在属性中。任何后续调用都将从属性集合中返回分类器。

> 注意，分类类型注册表实例会传递给分类器的构造函数。

现在，让我们关注负责分类文本跨度的 OrdinaryClassifier 类。该类实现了定义 ClassificationChanged 事件和 GetClassificationSpans 方法的 IClassifier 接口。实现的关键是一个方法，它接受一个不可变的文本跨度（作为 SnapshotSpan 实例），并提供一组 ClassificationSpan 对象，描述可由分类器分类的跨度。

模板的默认实现会在结果列表中创建一个元素，即将整个输入文本跨度声明为具有“普通”分类的跨度：

```
public IList<ClassificationSpan> GetClassificationSpans(SnapshotSpan span)
{
    List<ClassificationSpan> classifications = new List<ClassificationSpan>();
    classifications.Add(new ClassificationSpan(new SnapshotSpan(span.Snapshot,
        new Span(span.Start, span.Length)), _classificationType));
    return classifications;
}
```

“普通”分类由类构造函数中初始化的 _classificationType 字段表示。构造函数使用你在提供程序中传入的分类类型注册表实例。

```
internal OrdinaryClassifier(IClassificationTypeRegistryService registry)
{
    _classificationType = registry.GetClassificationType("ordinary");
}
```

如你所见，分类器非常简单。尚未提及的另一个细节是 ClassificationChanged 事件。当某个文本跨度之外的更改可能改变该文本跨度内的分类时，会引发此事件。一个很好的例子是当你输入 /* 注释块标记（/*）时。此标记之后的所有文本都可能改变分类，因为之前的语言元素（如关键字和标识符）可能变成注释。由于此示例很简单，此处未处理该事件。

## 分类格式

分类器模式的最后一个元素是分类格式，它定义当相应文本在编辑器视图中呈现时，某个分类应如何格式化。此类型在 ClassificationFormat.cs 文件中声明，如清单 6-7 所示。

![](img/82380937858cf194794c233587bd3c1e_308_0.png)

```
LISTING 6-7: ClassificationFormat.cs

using System.ComponentModel.Composition;
using System.Windows.Media;
using Microsoft.VisualStudio.Text.Classification;
using Microsoft.VisualStudio.Utilities;

namespace FileAssocClassifier
{
    #region Format definition
    /// <summary>
    /// Defines an editor format for the OrdinaryClassification type that has a
    /// purple background and is underlined.
    /// </summary>
    [Export(typeof(EditorFormatDefinition))]
    [ClassificationType(ClassificationTypeNames = "ordinary")]
    [Name("OrdinaryText")]
    [UserVisible(true)] // this should be visible to the end user
    [Order(Before = Priority.Default)] // set the priority to be after the default classifiers
    internal sealed class OrdinaryFormat : ClassificationFormatDefinition
    {
        /// <summary>
        /// Defines the visual format for the "ordinary" classification type
        /// </summary>
        public OrdinaryFormat()
        {
            this.DisplayName = "Ordinary Text"; // human readable version of the name
            this.BackgroundColor = Colors.BlueViolet;
            this.TextDecorations = System.Windows.TextDecorations.Underline;
        }
    }
    #endregion //Format definition
}
```

从本章之前看到的代码片段中，可能很明显，带有 EditorFormatDefinition 类型的 Export 特性将类标记为定义分类格式的类。基类提供可设置的属性，以更改相应分类的默认编辑器格式。

实例构造函数只是将背景颜色设置为蓝紫色，并为字体添加下划线。如果你检查 ClassificationFormatDefinition 类，会发现其他有趣的属性，例如 BackgroundBrush、BackgroundOpacity、FontTypeFace、TextEffects 等。

除了 Export 特性之外，你还可以看到其他对定义分类格式行为很重要的元数据特性。让我们来看看它们。

ClassificationType 特性将格式定义与分类绑定。在此示例中，这意味着该格式仅分配给“普通”分类。Name 特性分配一个可用于引用格式定义的名称。DisplayName 特性定义格式的名称，该名称可在 IDE 的多个位置显示。UserVisible 特性允许在“字体和颜色”选项卡的选项对话框中显示该格式，并允许用户更改以编程方式设置的格式。

没有什么能阻止一个文本跨度同时拥有多个分类。这是正常的，因为多个分类器在同一文本上工作。编辑器会按特定顺序使用相应的分类格式。Order 元数据特性用于定义格式在此链中的位置。在此示例中，它被设置为使该格式覆盖编辑器的默认格式。

由于格式定义的 UserVisible 特性设置为 true，你可以在“字体和颜色”对话框中找到并覆盖该定义，如图 6-36 所示。

![](img/82380937858cf194794c233587bd3c1e_309_0.png)

### 图 6-36: 分类器格式定义可被覆盖

现在，当你创建新文本文件并输入一些文本时，你可以看到以编程方式设置的颜色（黑色前景和蓝紫色背景）已根据“字体和颜色”对话框设置更改，如图 6-37 所示。

![](img/82380937858cf194794c233587bd3c1e_310_0.png)

图 6-37: 分类颜色已更改

## 尝试分类

现在，你应该已对分类器有基本了解。让我们修改代码，使分类器能够识别已知文件扩展名，并在编辑器中突出显示它们。为了使此示例稍微复杂一些，让我们为具有文本和非文本内容的扩展名使用单独的格式。

首先，让我们定义分类类型。因为你想处理两个分类格式，所以至少需要两个分类类型。清单 6-8 显示了如何修改 ClassificationType.cs 文件。

```
LISTING 6-8: The modified ClassificationType.cs file
using System.ComponentModel.Composition;
using Microsoft.VisualStudio.Text.Classification;
using Microsoft.VisualStudio.Utilities;
namespace FileAssocClassifier
{
internal static class TextTypeFileAssocClassificationDefinition
{
[Export(typeof(ClassificationTypeDefinition))]
[Name("textTypeFileAssoc")]
internal static ClassificationTypeDefinition ClassificationType = null;
}

internal static class NonTextTypeFileAssocClassificationDefinition
{
    [Export(typeof(ClassificationTypeDefinition))]
    [Name("nonTextTypeFileAssoc")]
    internal static ClassificationTypeDefinition ClassificationType = null;
}
```

> 代码文件 [ClassificationType.cs] 可在 Wrox.com 下载

如你所见，此处未做任何特殊操作。仅删除了“普通”类型定义，并为文本和非文本类型的文件关联创建了两个新定义。要为这些类型创建不同的视觉外观，应指定两个分类格式，如清单 6-9 所示。

### 清单 6-9: 修改后的 ClassificationFormat.cs 文件

![](img/82380937858cf194794c233587bd3c1e_311_0.png)

```
using System.ComponentModel.Composition;
using System.Windows.Media;
using Microsoft.VisualStudio.Text.Classification;
using Microsoft.VisualStudio.Utilities;

namespace FileAssocClassifier
{
    [Export(typeof(EditorFormatDefinition))]
    [ClassificationType(ClassificationTypeNames = "textTypeFileAssoc")]
    [Name("TextContentFormat")]
    [DisplayName("Text Content")]
    [UserVisible(true)]
    [Order(Before = Priority.Default)]
    internal sealed class TextContentFormat : ClassificationFormatDefinition
    {
        public TextContentFormat()
        {
            this.ForegroundColor = Colors.DarkGreen;
        }
    }

    [Export(typeof(EditorFormatDefinition))]
    [ClassificationType(ClassificationTypeNames = "nonTextTypeFileAssoc")]
    [Name("NonTextContentFormat")]
    [DisplayName("Non Text Content")]
    [UserVisible(true)]
    [Order(Before = Priority.Default)]
    internal sealed class NonTextContentFormat : ClassificationFormatDefinition
    {
        public NonTextContentFormat()
        {
            this.ForegroundColor = Colors.DarkRed;
        }
    }
}
```

