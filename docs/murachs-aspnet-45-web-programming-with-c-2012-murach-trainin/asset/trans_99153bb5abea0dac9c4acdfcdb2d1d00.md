

## Bats 主题的皮肤文件 (Bats.skin)

```asp
<%-- Named skins --%>
<asp:ImageButton SkinId="questionMark" runat="server" ImageUrl="Images/question.PNG" />

<%-- Default skins --%>
<asp:Button runat="server" CssClass="button" />
<asp:TextBox runat="server" CssClass="entry"/>
<asp:DropDownList runat="server" CssClass="entry"/>

<asp:RequiredFieldValidator runat="server" CssClass="validator"/>
<asp:RangeValidator runat="server" CssClass="validator"/>
<asp:CustomValidator runat="server" CssClass="validator"/>
<asp:RegularExpressionValidator runat="server" CssClass="validator"/>
<asp:ValidationSummary CssClass="validator"/>
```

## Bats 主题的 CSS 文件 (Bats.css)

```css
/* The styles for the skins */
.button {
background-color: white;
font-weight: bold;
border: 2px solid #FF6600;
padding: .5em;
}
.entry {
border: 1px solid black;
}
.validator {
color: #FF6600;
font-weight: bold;
}
/* The style that puts the banner in the header */
banner {
width: 100%;
height: 102px;
background: white url('Images/banner.jpg') no-repeat;
}
/* The style that boldfaces the label in the footer */
#lblDaysUntilHalloween {
font-weight: bold;
}
```

## 描述

- 样式用于应用三个皮肤的所有格式。
- 样式还用于更改每个主题标题中的图像，并格式化页脚中的标签。

## 如何应用主题和皮肤

使用主题时，可以将主题应用于整个应用程序或选定的页面。您还可以将皮肤应用于单个控件。执行此操作的技术在图 10-6 中总结。

通常，您会将自定义主题或样式表主题应用于整个应用程序。为此，您需要使用 web.config 文件中 pages 元素的 theme 或 StyleSheetTheme 属性。

不过，您也可以在设计时或运行时将主题应用于单个页面。要在设计时应用主题，请使用 Page 指令的 Theme 或 StyleSheetTheme 属性。要在运行时应用自定义主题，请使用 Page 对象的 Theme 属性。要在运行时应用样式表主题，请重写页面的样式表主题。

请注意，在运行时应用自定义主题的代码必须在 HTML 元素或 ASP.NET 控件添加到页面之前执行。因为这些元素是在 Init 事件期间添加的，因此主题通常在页面的 PreInit 事件处理程序中应用。

相比之下，在运行时更改页面样式表主题的代码不使用页面的 PreInit 事件。相反，您重写页面的 StyleSheetTheme 属性来获取和设置主题名称。然后，当页面加载时，它会自动调用 StyleSheetTheme 属性来设置样式表主题。

在此图的示例中，在运行时应用主题的代码使用存储在 Session 对象中的主题字符串。这就是在用户选择主题并将主题名称存储在会话对象后，如何更改应用程序主题的方法。当然，如果您想将所选主题保存到未来会话，则需要将其保存到持久数据存储（如数据库或文本文件）中。

此前，您学习了如何在设计时使用 SkinID 属性将命名皮肤应用于服务器控件。现在，此图通过回顾如何执行此操作，并展示如何在运行时使用服务器控件的 SkinID 属性来应用命名皮肤来结束。为此，您可以使用页面的 PreInit 事件来确保在控件添加到页面之前应用此皮肤。这与将自定义主题应用于页面的工作方式相同。

## 如何应用自定义主题

### 应用于应用程序的所有页面

```xml
<system.web>
    <pages theme="Bats"/></pages>
</system.web>
```

### 在设计时应用于单个页面

```asp
<%@ Page Language="C#" Theme="Bats" %>
```

### 在运行时应用于单个页面

```csharp
protected void Page_PreInit(object sender, EventArgs e) {
    Page.Theme = Session["MyTheme"].ToString();
}
```

## 如何应用样式表主题

### 应用于应用程序的所有页面

```xml
<system.web>
    <pages styleSheetTheme="Bats"/></pages>
</system.web>
```

### 在设计时应用于单个页面

```asp
<%@ Page Language="C#" StyleSheetTheme="Bats" %>
```

### 在运行时应用于单个页面

```csharp
public override string StyleSheetTheme {
    get { return Session["MyTheme"].ToString(); }
    set { Session["MyTheme"] = value; }
}
```

## 如何将皮肤应用于控件

### 在设计时

```asp
<asp:Label ID="lblMessage" runat="server" SkinID="Head1" />
```

### 在运行时

```csharp
protected void Page_PreInit(object sender, EventArgs e) {
    lblName.SkinID = Session["MySkinID"].ToString();
}
```

## 描述

- 要将主题应用于应用程序的所有页面，可以编辑 web.config 文件。
- 要在设计时将主题应用于单个页面，可以使用 Page 指令的 Theme 或 StyleSheetTheme 属性。
- 要在运行时将主题应用于单个页面，可以使用页面的 Theme 属性或重写页面的 StyleSheetTheme 属性。
- 要将皮肤应用于控件，可以使用控件的 SkinID 属性或属性。
- 您将自定义主题和皮肤的运行时代码添加到页面 PreInit 事件的事件处理程序中，以便在 HTML 元素和 ASP.NET 控件添加到页面之前执行代码。

## 如何移除主题

图 10-7 显示了在应用主题后如何从应用程序、页面或控件中移除主题。虽然本章未显示，但网站管理员可以设置适用于服务器上所有运行的 Web 应用程序的全局主题。在这种情况下，您可能希望从应用程序的所有页面中移除全局主题。为此，您可以打开应用程序的 web.config 文件，并将 pages 元素的 theme 或 StyleSheetTheme 属性设置为空字符串。

接下来，此图显示了如何从单个页面中移除主题。如果您想要应用与主题格式不同的格式到该页面，可能需要执行此操作。同样，这可以在设计时或运行时通过类似于应用主题的技术来完成。

此图还显示了如何移除（或禁用）应用于控件的主题。默认情况下，所有控件的 EnableTheming 属性均设置为 True，因此应用程序或页面的主题会应用于所有控件。在大多数情况下，这正是您想要的。但是，由于自定义主题中皮肤设置的属性会覆盖控件级别设置的相同属性，因此您可能希望从控件中移除主题，以便应用控件指定的格式。

要从控件中移除主题，可以将控件的 EnableTheming 属性设置为 False。然后，可以使用标准 ASP.NET 格式化技术来格式化控件。例如，此图中的示例将 CssClass 属性设置为不同的类，以便将该类的格式应用于控件。

如果需要在运行时设置 EnableTheming 属性，可以使用页面的 PreInit 事件来确保在 HTML 元素和控件添加到页面之前移除此皮肤。这与将主题应用于页面的工作方式相同。

当然，您也可以通过应用 ID 规则集来覆盖 CSS 文件中设置的类规则集。这是因为 ID 选择器比类选择器更具体。如果您这样做，则不需要进行任何其他设计时或运行时更改。

虽然您也可以通过将控件的 EnableTheming 属性设置为 False 来从控件中移除样式表主题，但您不太可能这样做。这是因为您为单个控件指定的任何属性都会在样式表主题指定的样式之后应用。因此，如果需要覆盖主题设置的属性，可以直接在控件上包含该属性。这是使用样式表主题的主要优势。

