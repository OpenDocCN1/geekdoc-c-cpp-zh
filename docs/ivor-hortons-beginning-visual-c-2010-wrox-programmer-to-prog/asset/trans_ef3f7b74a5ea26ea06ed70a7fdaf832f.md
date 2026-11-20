

```
pDC->IntersectClipRect(xOrg, yOrg, xOrg+p->printWidth, yOrg+p->printLength);
OnDraw(pDC);
pDC->SelectClipRgn(NULL); // Remove the clip rectangle
pDC->SetWindowOrg(OldOrg); // Restore old window origin
}
```

第一步是使用指向 pInfo 所指向对象的 m_lpUserData 成员中存储的 CPrintData 对象的地址来初始化局部指针 p。然后输出你在 CPrintData 对象中存储的文件名。CDC 对象的 SetTextAlign() 成员函数允许你定义后续文本输出的对齐方式，相对于你为 TextOut() 函数中的文本字符串提供的参考点。对齐方式由传递给函数的常量决定。你有三种可能性来指定文本的对齐方式，如下表所示。

| 常量 | 对齐方式 |
| :--- | :--- |
| TA_LEFT | 该点位于文本边界矩形的左侧，因此文本位于指定点的右侧。这是默认对齐方式。 |
| TA_RIGHT | 该点位于文本边界矩形的右侧，因此文本位于指定点的左侧。 |
| TA_CENTER | 该点位于文本边界矩形的中心。 |

你将页面上文件名的 x 坐标定义为页面宽度的一半，y 坐标定义为距页面顶部 20 个单位（即 0.2 英寸）。

将文档文件名作为居中文本输出后，你将页码居中输出到页面底部。你使用 CString 类的 Format() 成员来格式化存储在 CPrintInfo 对象的 m_nCurPage 成员中的页码。该位置距页面底部向上 20 个单位。然后你将文本对齐方式重置为默认设置 TA_LEFT。

SetTextAlign() 函数还允许你通过将第二个标志与对齐标志进行 OR 运算来垂直更改文本位置。第二个标志可以是下表中所示的任何一个。

| 常量 | 对齐方式 |
| :--- | :--- |
| TA_TOP | 将文本边界矩形的顶部与定义文本位置的点对齐。这是默认设置。 |
| TA_BOTTOM | 将文本边界矩形的底部与定义文本位置的点对齐。 |
| TA_BASELINE | 将用于文本的字体基线与定义文本位置的点对齐。 |

OnPrint() 中的下一操作使用我之前讨论过的将文档区域映射到当前页面的方法。你通过调用用于在视图中显示文档的 OnDraw() 函数来在页面上绘制文档。这可能会绘制整个文档，但你可以通过定义剪切矩形来限制页面上显示的内容。剪切矩形在设备上下文中包围一个矩形区域，输出仅在该区域内显示。剪切矩形外的输出将被抑制。还可以定义不规则形状的剪切区域，称为区域。

打印设备上下文中定义的初始默认剪切区域是页面边界。你定义一个与页面居中的 printWidth × printLength 区域对应的剪切矩形。这确保你仅在此区域内绘制，文件名和页码不会被覆盖。

在 OnDraw() 函数调用绘制完当前页面后，你调用 SelectClipRgn() 并传入 NULL 参数以移除剪切矩形。如果不这样做，文档标题在第一页之后的所有页面上都将被抑制，因为它位于剪切矩形之外，而该剪切矩形否则将在打印过程中一直保持有效，直到下次调用 IntersectClipRect() 为止。

你的最后一个操作是再次调用 SetWindowOrg() 以将窗口原点恢复到其原始位置，如前面本章所讨论的。

## 获取文档的打印输出

要获得第一个打印的 Sketcher 文档，你只需构建项目并运行程序（修正任何拼写错误后）。如果你尝试“文件”➤“打印预览”，你应该会看到类似于图 19-9 所示窗口的内容。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1195_0.png)

你可以完全免费获得打印预览功能。框架使用你为普通多页打印操作提供的代码在打印预览窗口中生成页面图像。你在打印预览窗口中看到的内容应该与打印页面上显示的内容完全相同。

## CLR Sketcher 中的序列化和打印

如你所知，序列化是将对象写入流的过程，而反序列化则是相反的过程：从流中重建对象。.NET Framework 提供了多种不同的方式来序列化和反序列化你的 C++/CLI 类对象。XML 序列化将对象序列化为符合特定 XML 架构的 XML 流。你还可以将对象序列化为符合简单对象访问协议 (SOAP) 规范的 XML 流，这称为 SOAP 序列化。讨论 XML 和 SOAP 超出了本书的范围，并非因为它困难——它不困难——而是因为要充分涵盖它需要的篇幅超出了本书所能包含的范围。因此，我将向你展示如何使用 .NET Framework 提供的第三种、也许也是最简单的序列化形式：二进制序列化。

你还将探讨如何从 CLR Sketcher 打印草图。在窗体设计器的帮助下，这将变得很容易。

### 了解二进制序列化

在深入探讨序列化草图的具体细节之前，让我们先概述一下类对象二进制序列化所涉及的内容。要使类对象的二进制序列化成为可能，你必须使你的类可序列化。你可以通过用 Serializable 特性标记 ref 类或值类来使其可序列化，如下所示：

```
[Serializable]
public ref class MyClass
{
    // Class definition...
};
```

当然，在实际操作中，情况可能稍微复杂一些。为了让序列化与 MyClass 配合工作，所有类字段也必须可序列化，而且通常存在一些默认不可序列化的字段，或者没有必要序列化的字段（因为存储的数据在反序列化时将无效），或者出于安全原因你不希望序列化的字段。在这种情况下，需要采取特殊措施来处理不可序列化的类成员。

### 处理不可序列化的字段

当类中存在不可序列化的成员时，你可以用 NonSerialized 特性标记它们，以防止它们被序列化。例如：

```
[Serializable]
public ref class MyClass
{
    public:
    [NonSerialized] int value;
    // Rest of the class definition...
}
```

在这里，序列化过程不会尝试序列化 MyClass 对象的 value 成员。为了使其编译通过，你需要为 System::Runtime::Serialization 命名空间添加 using 声明。

虽然将数据成员标记为不可序列化可以避免序列化过程因无法序列化的类型而失败，但除非在反序列化重建对象时可以欣然省略未序列化的数据，否则这并不能解决序列化对象的问题。你通常希望针对未序列化的字段采取一些特殊操作。

你使用 OnSerializing 特性来标记在对象序列化开始时希望被调用的类函数。你还可以通过用 OnSerialized 特性标记来标识在对象序列化后要调用的函数。这为你处理未序列化的字段提供了机会。例如：

```
[Serializable]
public ref class MyClass
{
    public:
    [NonSerialized]
    ProblemType^ anoObject;

    [OnSerializing]
    void FixNonSerializedData(StreamingContext context)
    {
        // Code to do what is necessary for anoObject before serialization...
    }

    [OnSerialized]
    void PostSerialization(StreamingContext context)
    {
        // Code to do what is necessary after serialization...
    }
} // Rest of the class definition...
```

当 MyClass 对象被序列化时，FixNonSerializedData() 函数将在对象序列化之前被调用，这里的代码将处理 anoObject 未被序列化的问题，或许是通过允许序列化一些其他数据，以便在 MyClass 对象被反序列化时能够重建 anoObject。PostSerialization() 函数将在 MyClass 对象被序列化后被调用。你用 OnSerializing 或 OnSerialized 特性标记的函数必须具有 void 返回类型和 StreamingContext 类型的参数。在调用函数时传递给该函数的 StreamingContext 对象是一个包含源和目标信息的结构体，但在 CLR Sketcher 中你不需要使用它。

