

## 如何使用文本的 CSS 类

图 10-5 中的表格显示了一些用于处理文本的 Bootstrap CSS 类。此处显示的类包括对齐类和转换类。

对齐类控制元素文本在页面上相对于包含它的元素的显示位置。例如，表格下方示例中的 <p> 元素被编码在跨越六个 Bootstrap 列的 div 标签内。如您所见，第一个 <p> 元素对齐在 div 的右侧，第二个 <p> 元素在 div 中居中，第三个 <p> 元素对齐在 div 的左侧。

转换类控制元素文本的大小写形式。例如，此示例中第一个 span 元素的文本显示为全大写字母，即使 HTML 中的文本是小写字母。同样，第二个 span 元素中的文本显示为每个单词的首字母大写，第三个 span 元素中的文本显示为全小写字母。

## 文本的常用 CSS 类

| Class | Description |
| :--- | :--- |
| text-left | 将文本在父元素内左对齐。 |
| text-right | 将文本在父元素内右对齐。 |
| text-center | 将文本在父元素中居中对齐。 |
| text-lowercase | 将元素中的所有文本转换为小写。 |
| text-uppercase | 将元素中的所有文本转换为大写。 |
| text-capitalize | 将元素中每个单词的首字母大写。 |

## 文本 CSS 类的示例

![](img/5cb033197cf93d63092d2de16fc45438_368_0.png)

```html
<p class="text-right">
    This text is <span class="text-uppercase">right-aligned</span>.
</p>
<p class="text-center">
    <span class="text-capitalize">This text is centered.</span>
</p>
<p class="text-left">
    This text is <span class="text-lowercase">LEFT-ALIGNED</span>.
</p>
```

## 描述

- Bootstrap 的文本类控制文本的对齐和大小写。
- 对齐类（text-left、text-right 和 text-center）控制元素文本在页面上相对于包含它的元素的显示位置。
- 转换类（text-lowercase、text-uppercase 和 text-capitalize）控制元素文本的大小写。

## 如何使用提供上下文的 CSS 类

图 10-6 介绍了 Bootstrap 提供的上下文类。这些类根据元素的上下文为其应用颜色。

此图中的第一个表格显示了用于提供上下文的四个主要 CSS 类。这些类适用于大多数元素。此外，无论您使用什么 Bootstrap 主题，它们的颜色通常都相同。您将在本章后面了解更多有关 Bootstrap 主题的信息。

此图中的第二个表格显示了另外四个上下文类。与第一个表格中的类不同，这些类的用途通常更有限。例如，primary 类主要用于按钮和文本，而 default 类主要用于按钮。此外，这些类的颜色通常取决于您使用的 Bootstrap 主题。

此图中的示例展示了如何使用其中一些上下文类。第一个示例展示了六个按钮应用了六个不同类后的显示效果。请注意，每个类都带有 btn- 前缀，以指示该类正应用于按钮。您可以使用 Visual Studio 的 IntelliSense 功能来查找可以与上下文类一起使用的前缀。

第二个示例展示了如何将其中两个类应用于两个 span 元素中的文本。在这里，text-success 类表示应将 success 类的颜色应用于 span 元素内的文本。相比之下，bg-primary 类表示应将文本的背景更改为 primary 类指定的颜色。

最后一个示例说明，有时可以不带前缀使用上下文类。在这里，info 类被分配给表格的 td 元素。因此，该单元格将使用该类的背景颜色显示。

## 大多数元素可用的四个主要上下文类

| Class | Description | Default color |
|---|---|---|
| success | 指示成功或积极的结果或操作 | 绿色 |
| info | 指示中性信息 | 浅蓝色 |
| warning | 指示可能需要关注的事项 | 黄色 |
| danger | 指示危险或消极的结果或操作 | 红色 |

## 另外四个上下文类

| Class | Used by | Description | Default Color |
|---|---|---|---|
| primary | 按钮, 文本 | 强调元素或信息 | 深蓝色 |
| muted | 文本 | 淡化信息 | 灰色 |
| default | 按钮 | 按钮的默认样式 | 白色背景 |
| active | 多个元素 | 将悬停颜色应用于元素 | |

## 上下文类的示例

![](img/5cb033197cf93d63092d2de16fc45438_370_0.png)

```html
<asp:Button runat="server" CssClass="btn btn-default" Text="Default" />
<asp:Button runat="server" CssClass="btn btn-primary" Text="Primary" />
<asp:Button runat="server" CssClass="btn btn-success" Text="Success" />
<asp:Button runat="server" CssClass="btn btn-info" Text="Info" />
<asp:Button runat="server" CssClass="btn btn-warning" Text="Warning" />
<asp:Button runat="server" CssClass="btn btn-danger" Text="Danger" />
```

![](img/5cb033197cf93d63092d2de16fc45438_370_1.png)

```html
<span class="text-success">This sentence is SUCCESS.</span>
<span class="bg-primary">This background is PRIMARY.</span>
```

![](img/5cb033197cf93d63092d2de16fc45438_370_2.png)

```html
<tr><td class="info">Info</td><td>Remote Access</td>...</tr>
```

## 描述

- 上下文类通常与指示正在设置样式的元素或组件的前缀组合使用。例如，在上面的示例中，btn- 表示正在设置按钮的样式，text- 表示正在设置文本的样式，bg- 表示正在设置背景的样式。
- 上下文类也可以在不带前缀的情况下与某些元素（如表格单元格）一起使用。
- 您可以在 Visual Studio 中使用 IntelliSense 查看所有可用的前缀和上下文类。

## 如何使用 Bootstrap 组件

到目前为止，您已了解如何将 Bootstrap CSS 类应用于标准 HTML 元素和服务器控件。但是，Bootstrap 还提供其自己的组件。这些组件使用预定义的 HTML 元素和 CSS 类来创建用户界面元素，例如按钮组、导航栏和缩略图。您在第 3 章中见过其中一个组件，即 jumbotron 组件。现在，您将学习如何使用其他 Bootstrap 组件。

## 如何使用 Glyphicons

字形是字符或符号，您可以使用字形来装饰元素或为其添加含义。例如，您可以向按钮或链接添加字形以指示其用途。Bootstrap 包含来自 glyphicons.com 的 Halflings 字符集中的 250 多个字形。它们位于安装 Bootstrap 的 NuGet 包时添加到应用程序中的 fonts 文件夹。由于这些字形免费提供给 Bootstrap 用户，因此每当您使用这些字形时，都被要求包含指向 glyphicons.com 网站的链接。

要使用 glyphicon 组件，您需要包含基础 glyphicon 类以及要使用的单个字形的类。您可以在图 10-7 的前两个示例中看到此工作原理。

需要注意的是，您不能直接将 glyphicon 类编码到其他组件（包括服务器控件）上。例如，在此图的第一个示例中，您可能认为可以将 glyphicon 和 glyphicon-align-position 类编码到每个 LinkButton 控件的 CssClass 属性上。但相反，您必须将这些类编码到作为 LinkButton 控件内容编码的元素（例如 span 元素）上。请注意，span 元素本身不能包含任何内容。

如果使用 glyphicons，您应该知道它们默认没有任何填充。因此，如果您打算将 glyphicon 与文本一起使用，如第二个示例所示，您需要在字形和文本之间添加空格。您可以使用 CSS 实现此目的，也可以在 HTML 中添加不间断空格。

如果查看 glyphicons 的 Bootstrap 文档，您会发现其中包含有关如何使其可访问的信息。如果您使用它们来添加含义（如本图中的第一个示例），这一点尤为重要。在这种情况下，您需要确保包含反映该含义且可供屏幕阅读器读取的内容。另一方面，如果 glyphicon 仅用于装饰，则应通过将 aria-hidden 属性设置为 True 来隐藏它，以免混淆屏幕阅读器。

## 如何使用徽章

徽章组件可让您突出显示元素中的文本。图 10-7 的最后一个示例对此进行了说明。在这里，LinkButton 控件包含带数字 2 的徽章。请注意，徽章的内容是在包含 badge 类的 span 元素中编码的。另请注意，外观

