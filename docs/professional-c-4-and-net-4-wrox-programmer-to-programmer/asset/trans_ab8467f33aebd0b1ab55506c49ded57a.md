

## 将主题应用于页面

可以通过声明式或编程式多种方式将主题应用于页面。最简单的声明式方式是通过 <%@ Page Theme 指令，使用 `Theme` 或 `StyleSheetTheme` 属性：

```
<%@ Page Theme="myTheme" ... %>

```

或者：

```
<%@ Page StylesheetTheme="myTheme" ... %>

```

这里 `myTheme` 是为主题定义的名称。

或者，您可以在网站的 `web.config` 文件中使用条目来指定站点中所有页面使用的主题：

```
<configuration>
  <system.web>
    <pages Theme="myTheme" />
  </system.web>
</configuration>

```

同样，这里可以使用 `Theme` 或 `StyleSheetTheme`。您还可以使用 `<location>` 元素针对单个页面或目录覆盖此设置，方式与前一节中用于安全信息的该元素相同。

在编程方式中，您可以在页面的代码隐藏文件中应用主题。只有一个地方允许这样做 — 在 `Page_PreInit()` 事件处理程序中，该处理程序在页面生命周期非常早期触发。在此事件中，您只需将 `Page.Theme` 或 `Page.StyleSheetTheme` 属性设置为要应用的主题名称，例如：

```
protected override void OnInit(EventArgs e)
{
    Page.Theme = "myTheme";
}

```

由于您使用代码来执行此操作，因此可以从多个主题中动态应用主题文件。此技术在“PCSDemoSite 中的主题”部分中使用。

## 定义主题

主题在 ASP.NET 的另一个“特殊”目录中定义 — 在这里是 `App_Themes`。`App_Themes` 目录可以包含任意数量的子目录，每个主题一个，子目录的名称定义主题的名称。

定义主题涉及将主题所需的文件放在主题子目录中。对于 CSS 样式表，您不必担心文件名；主题系统只需查找带有 `.css` 扩展名的文件。同样，`.skin` 文件可以有任何文件名，但建议使用多个 `.skin` 文件，每个要设置皮肤的控件类型一个，并以其设置皮肤的控件命名。

皮肤文件包含服务器控件定义，格式与在标准 ASP.NET 页面中使用的完全相同。区别在于，皮肤文件中的控件永远不会添加到您的页面；它们只是用于提取属性。按钮皮肤的定义（通常放在名为 `Button.skin` 的文件中）可能如下所示：

```
<asp:Button Runat="server" BackColor="#444499" BorderColor="#000000" ForeColor="#ccccff" />

```

此皮肤实际上取自 PCSDemoSite 中的 `DefaultTheme` 主题，负责本章前面您看到的会议室预订页面上按钮的外观。

以这种方式为控件类型创建皮肤时，您不使用 `ID` 属性。

## PCS DemoSite 中的主题

PCSDemoSite 网站包含三个主题，您可以在 /Configuration/Themes/Default.aspx 页面上选择它们 — 前提是您以 RegisteredUser 或 SiteAdministrator 角色成员身份登录。该页面如图 41-6 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1269_0.png)

图 41-6

此处使用的主题是 DefaultTheme，但您可以从此页面选择其他选项。图 41-7 显示了 BareTheme 主题。

![](img/70ec1e507fa16a933b9a183760a019c9_1269_1.png)

图 41-7

此类主题在例如网页的可打印版本中很有用。BareTheme 目录实际上根本不包含任何文件 — 此处使用的唯一文件是根 StyleSheet.css 样式表。

演示站点还包含第三个主题，名为 LuridTheme。这种色彩鲜艳且难以阅读的主题纯粹是为了好玩，但它确实展示了如何使用主题大幅改变网站的外观。更严肃地说，类似此类主题可用于提供高对比度或大文本版本的网站，以供无障碍访问使用。

在 PCSDemoSite 中，当前选定的主题存储在会话状态中，因此在浏览站点时会保留主题。/Configuration/Themes/Default.aspx 的代码隐藏文件如下：

```
public partial class _Default : MyPageBase
{
    private void ApplyTheme(string themeName)
    {
        if (Session["SessionTheme"] != null)
        {
            Session.Remove("SessionTheme");
        }
        Session.Add("SessionTheme", themeName);
        Response.Redirect("~/Configuration/Themes", true);
    }

    void applyDefaultTheme_Click(object sender, EventArgs e)
    {
        ApplyTheme("DefaultTheme");
    }

    void applyBareTheme_Click(object sender, EventArgs e)
    {
        ApplyTheme("BareTheme");
    }

    void applyLuridTheme_Click(object sender, EventArgs e)
    {
        ApplyTheme("LuridTheme");
    }
}

```

代码片段 PCSDemoSite/Configuration/Themes/Default.aspx.cs

此处的关键功能在于 ApplyTheme()，它将选定主题的名称放入会话状态中，使用键 SessionTheme。它还会检查此处是否已有条目，如果有，则将其删除。

如前所述，主题必须在 Page_PreInit() 事件处理程序中应用。这无法从所有页面使用的母版页中访问，因此如果您想将选定的主题应用于所有页面，您有两个选择：

- 在要应用主题的所有页面中重写 Page_PreInit() 事件处理程序。
- 为要应用主题的所有页面提供一个通用基类，并在该基类中重写 Page_PreInit() 事件处理程序。

PCSDemoSite 使用第二种选项，在 Code/MyPageBase.cs 中提供了一个通用页面基类：

```
public class MyPageBase : Page
{
    protected override void OnPreInit(EventArgs e)
    {
        // theming
        if (Session["SessionTheme"] != null)
        {
            Page.Theme = Session["SessionTheme"] as string;
        }
        else
        {
            Page.Theme = "DefaultTheme";
        }
        // base call base.OnPreInit(e);
    }
}

```

代码片段 PCSDemoSite/App_Code/MyPageBase.cs

此事件处理程序检查会话状态中的 SessionTheme 条目，如果存在则应用选定的主题；否则使用 DefaultTheme。

还要注意，此类继承自通常的页面基类 Page。这是必要的，因为否则页面将无法作为 ASP.NET 网页正常工作。

为了使此功能正常工作，还需要为所有网页指定此基类。有几种方法可以做到这一点，最明显的是在页面的 <%@ Page %> 指令或页面的代码隐藏中指定。前一种策略适用于简单页面，但会排除页面使用自定义代码隐藏，因为页面将不再使用其自身代码隐藏文件中的代码。另一种替代方案是在代码隐藏文件中更改页面继承的类。默认情况下，新页面继承自 Page，但您可以更改这一点。在前面显示的主题选择页面的代码隐藏文件中，您可能注意到以下代码：

```
public partial class _Default : MyPageBase
{
    ...
}

```

代码片段 PCSDemoSite/Configuration/Themes/Default.aspx.cs

这里将 MyPageBase 指定为 Default 类的基类，因此使用 MyPageBase.cs 中的方法重写。

## WEB PARTS

ASP.NET 包含一组称为 Web 部件的服务器控件，旨在使用户能够个性化网页。您可能在 SharePoint 网站或 My MSN 主页（http://my.msn.com/）上见过此功能。使用 Web 部件时，结果功能如下：

- 用户会看到您提供的默认页面布局。该布局由多个组件 Web 部件组成，每个部件都有标题和内容。
- 用户可以更改页面上 Web 部件的位置。
- 用户可以自定义页面上 Web 部件的外观，或将其从页面中完全删除。
- 用户可以获得一个 Web 部件目录，他们可以将其添加到页面中。
- 用户可以从页面导出 Web 部件，然后将其导入到不同的页面或站点。
- Web 部件之间可以存在连接。例如，一个 Web 部件中显示的内容可能是另一个 Web 部件中显示内容的图形表示。
- 用户所做的任何更改都会在站点访问之间保留。

ASP.NET 提供了一个完整的框架来实现 Web 部件功能，包括管理和编辑控件。

