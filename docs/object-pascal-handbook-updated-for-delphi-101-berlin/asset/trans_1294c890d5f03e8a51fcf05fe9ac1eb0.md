

until nBegin = 0;
end;

如果将此函数应用于 AJAX 调用的结果，并提供进一步的处理方法，您将得到两个嵌套的匿名方法调用，如 AnonAjax 应用程序项目中的第二个按钮所示：

```
procedure TFormAnonAjax.btnLinksClick(Sender: TObject);
begin
  AjaxCall (edUrl.Text,
    procedure (aResponseContent: TStringStream)
    begin
      ExtractLinks(aResponseContent.DataString,
        procedure (const aUrl: string)
        begin
          Memo1.Lines.Add (aUrl + ' in ' + edUrl.Text);
        end);
      end;
    end);
end;
```

在这种情况下，Memo 控件将接收一组链接，而不是返回页面的 HTML。上述链接提取例程的一个变体是图像提取例程。ExtractImages 函数会获取返回的 HTML 文件中 img 标签的源（src），并调用另一个 TLinkCallback 兼容的匿名方法（有关函数详细信息，请参阅源代码）。

现在您可以设想打开一个 HTML 页面（使用 AjaxCall 函数），提取图像链接，然后再次使用 AjaxCall 来获取实际图像。这意味着使用三重嵌套闭包，在一些 Object Pascal 程序员可能难以读懂的代码结构中（需要一段时间才能习惯！），但这无疑非常强大且富有表现力：

```
procedure TFormAnonAjax.btnImagesClick(Sender: TObject);
var
  nHit: Integer;
begin
  nHit := 0;
  AjaxCall (edUrl.Text,
    procedure (aResponseContent: TStringStream)
    begin
      ExtractImages(aResponseContent.DataString,
        procedure (const aUrl: string)
        begin
          Inc (nHit);
          Memo1.Lines.Add (IntToStr (nHit) + '.' +
            aUrl + ' in ' + edUrl.Text);
          if nHit = 1 then // load the first
            AjaxCall (aUrl,
              procedure (aResponseContent: TStringStream)
              begin
                // load image of the current type only
                Image1.Picture.Graphic.
                  LoadFromStream(aResponseContent);
                end;
                end;
                end;
                end;
                end;
                end;
              end;
            end);
          end;
        end;
      end;
    end);
end;
```

> **注意** 这段代码片段是我 2008 年 9 月的一篇博客文章“匿名，匿名，匿名”的主题，吸引了一些评论，如您在 http://blog.marcocantu.com/blog/anonymous_3.html 上所见：

除了图形仅在加载与图像组件中已有文件相同格式的文件时才能工作这一事实外，代码及其结果都令人印象深刻。

特别要注意编号序列，它基于对 nHit 局部变量的捕获。如果您快速连续按两次按钮，会发生什么？每个匿名方法都会得到 nHit 计数器的不同副本，并且它们可能会在列表中按乱序显示，第二个线程可能在第一个线程之前开始生成其输出。

## 16：反射与特性

传统上，Pascal 等强类型、静态类型语言的编译器在运行时提供的可用类型信息很少或没有。所有关于数据类型的信息仅在编译阶段可见。

Object Pascal 的第一个版本打破了这一传统，为使用特定编译器指令 published 标记的属性和其他类成员提供了运行时信息。该功能适用于使用特定设置 ($M+) 编译的类，它是 VCL 中 DFM 文件（以及 FireMonkey 库中的 FMX 文件）背后的流式传输机制的基础，也是您使用窗体和其他可视设计器的方式。当此功能在 Delphi 1 中首次提供时，这是一个完全新的想法，后来其他开发工具采用并以多种方式扩展了它。

首先，对类型系统进行了扩展（仅 Object Pascal 提供），以考虑 COM 中的方法发现和动态调用。Object Pascal 仍通过调度 ID、将方法应用于变体以及其他 COM 相关功能来支持这一点。最终，Object Pascal 中的 COM 支持扩展了其自身风格的运行时类型信息，但这远超语言书籍的范围。

托管环境（如 Java 和 .NET）的出现带来了一种非常广泛的运行时类型信息形式，编译器将详细的 RTTI 绑定到可执行模块，并可供使用这些模块的程序发现。这有揭示程序某些内部结构和增加模块大小的缺点，但它带来了新的编程模型，这些模型结合了动态语言的某些灵活性以及强类型语言的坚固结构和速度。

无论您是否喜欢（这确实是该功能引入时激烈辩论的主题），Object Pascal 正在朝着同一方向缓慢发展，采用广泛形式的 RTTI 标志着朝着该方向迈出了非常重要的一步。正如我们将看到的，您可以选择退出 RTTI，但如果不退出，您可以在应用程序中利用一些额外的功能。

该主题远非简单，因此我将分步进行。首先，我们将关注编译器内置的新扩展 RTTI 以及可用于探索它的 rtti 单元的新类。其次，我将介绍新的 TValue 结构和动态调用。第三，我将介绍自定义特性，这是一项与 .NET 对应物相平行的功能，可让您扩展编译器生成的 RTTI 信息。仅在本章的最后部分，我才会尝试回到扩展 RTTI 背后的原因，并探讨其使用的实际示例。

### 扩展 RTTI

Object Pascal 编译器默认会生成大量扩展 RTTI 信息。此运行时信息包括所有类型，包括类和所有其他用户定义的类型以及编译器预定义的核心数据类型，涵盖 published 字段以及 public 字段，甚至 protected 和 private 元素。这是为了能够深入任何对象的内部结构所必需的。

### 第一个示例

在查看编译器生成的信息以及访问这些信息的各种技术之前，让我直接进入结论，向您展示使用 RTTI 可以做什么。特定示例非常简化，也可以使用旧版 RTTI 编写，但它应该能让您了解我在说什么（还要考虑到并非所有 Object Pascal 开发人员都明确使用过传统 RTTI）。

假设您有一个带有按钮的窗体，如 RttiIntro 应用程序项目所示。您可以编写以下代码来读取控件的 Text 属性值：

```
uses
  Rtti;

procedure TFormRttiIntro.btnInfoClick(Sender: TObject);
var
  context: TRttiContext;
begin
  Show (context.
    GetType(TButton).
    GetProperty('Text').
    GetValue(Sender).ToString);
end;
```

该代码使用 TRttiContext 记录来引用 TButton 类型的信息，从该类型信息到属性的 RTTI 数据，再利用该属性数据引用属性的实际值，并将其转换为字符串。如果您想知道这是如何工作的，请继续阅读。我在这里要说明的是，这种方法现在不仅可以用于动态访问属性，还可以用于读取字段的值，包括 private 字段。

我们还可以更改属性的值，如 RttiIntro 应用程序项目中的第二个按钮所示：

```
procedure TFormRttiIntro.btnChangeClick(Sender: TObject);
var
  context: TRttiContext;
  aProp: TRttiProperty;
begin
  aProp := context.GetType(TButton).GetProperty('Text');
  aProp.SetValue(btnChange, stringOfChar (
    '*', random (10) + 1));
end;
```

此代码将 Text 替换为随机数量的星号。与上面的代码不同，它有一个指向属性 RTTI 信息的临时局部变量。既然您已经了解了我们正在做什么，让我们从头开始，检查编译器生成的扩展 RTTI 信息。

