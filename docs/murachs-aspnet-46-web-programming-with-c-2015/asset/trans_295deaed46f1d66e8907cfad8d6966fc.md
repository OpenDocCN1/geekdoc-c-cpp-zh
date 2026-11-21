

## CheckOut 页面的代码隐藏文件

图 6-16 展示了 CheckOut 页面的代码隐藏文件。关于这段代码首先要注意的是，它包含一个私有 Customer 对象。该对象将存储从 Session 状态或页面中检索到的客户信息，并且文件中的大多数方法都会使用它。

如前所述，Page_Load 事件处理程序首先会测试页面是否为回发。如果不是，则表示这是首次请求页面。在这种情况下，如果 Session 对象中存在 Customer 对象，该方法会从 Session 对象中获取 Customer 对象，并调用 LoadCustomerData 方法将 Customer 对象中的数据加载到 CheckOut 页面的控件中。一旦数据加载到页面的控件中，它就会在 ViewState 中在回发之间保留。这就是为什么你只需在页面首次加载时从 Session 对象中检索客户信息的原因。

在 LoadCustomerData 方法中，你可以看到如何将客户对象中的数据加载到控件中。但请注意，只有在客户对象不为 null 时才会执行此操作。如果对象不为 null，则表示用户输入了 CheckOut 页面的数据，继续购物，然后返回到 CheckOut 页面。

如果用户单击 Check Out 按钮，将执行 btnCheckOut_Click 事件处理程序。它首先检查控件中的数据是否有效。如果有效，该方法会调用 GetCustomerData 方法，从表单上的控件获取数据并将数据保存在客户对象的属性中。之后，它使用 Response.Redirect 方法转到 Confirmation 页面。

在 GetCustomerData 方法中，你可以看到语句如何从控件获取数据并将其保存在客户对象的属性中。当所有数据都存储在客户对象中后，该对象会被添加到 Session 对象。

另一方面，如果用户单击 Cancel Order 按钮，将执行 btnCancel_Click 事件处理程序。该方法从 Session 对象中删除 Cart 和 Customer 对象，并重定向到 Order 页面。

## 用于捕获数据的代码隐藏文件

```csharp
public partial class CheckOut : System.Web.UI.Page
{
    private Customer customer;
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            customer = (Customer)Session["Customer"];
            LoadCustomerData();
        }
    }

    protected void btnCheckOut_Click(object sender, EventArgs e)
    {
        if (IsValid)
        {
            GetCustomerData();
            Response.Redirect("~/Confirmation.aspx");
        }
    }

    protected void btnCancel_Click(object sender, EventArgs e)
    {
        Session.Remove("Cart");
        Session.Remove("Customer");
        Response.Redirect("~/Order.aspx");
    }

    private void LoadCustomerData()
    {
        if (customer != null)
        {
            txtFirstName.Text = customer.FirstName;
            // load data into other text boxes from customer object
            ddlState.SelectedValue = customer.State;
            rblContactVia.SelectedValue = customer.ContactVia;
            cblAboutList.Items[0].Selected = customer.NewProductsInfo;
            cblAboutList.Items[1].Selected = customer.SpecialPromosInfo;
            cblAboutList.Items[2].Selected = customer.NewRevisionsInfo;
            cblAboutList.Items[3].Selected = customer.LocalEventsInfo;
        }
    }

    private void GetCustomerData()
    {
        if (customer == null) customer = new Customer();

        customer.FirstName = txtFirstName.Text;
        // get data from the other text boxes and load into customer object
        customer.State = ddlState.SelectedValue;
        customer.ContactVia = rblContactVia.SelectedValue;
        customer.NewProductsInfo = cblAboutList.Items[0].Selected;
        customer.SpecialPromosInfo = cblAboutList.Items[1].Selected;
        customer.NewRevisionsInfo = cblAboutList.Items[2].Selected;
        customer.LocalEventsInfo = cblAboutList.Items[3].Selected;
        Session["Customer"] = customer;
    }
}
```

## 其他标准服务器控件简介

现在你已经学习了如何使用常用服务器控件，你可能想知道其他控件的作用以及是否需要学习如何使用它们。因此，这里对它们进行了快速介绍。

## 何时以及如何使用其他标准服务器控件

图 6-17 顶部的表格总结了一些你可能感兴趣的其他标准服务器控件。特别是，Wizard 和 MultiView 控件让你可以设置多个步骤或视图，以在单个 Web 表单中获取用户输入。例如，你可以使用一个 Wizard 控件设置 CheckOut 流程的所有步骤，如下图所示。这样做的一个好处是，你可以在单个代码隐藏文件中获取所有步骤或视图的数据。

你可以通过为每个步骤使用 HTML div 元素，然后使用 jQuery 在步骤之间移动来获得相同的结果。使用这种方法，所有数据都由单个 Web 表单收集，就像使用 Wizard 控件一样。

同样，ASP.NET Calendar 控件是一个有用的控件。但 jQuery UI DatePicker 小部件效果更好。

这里的意思是，如果你是一名专业的 ASP.NET 开发人员，你还应该知道如何使用 jQuery、如何使用 jQuery UI（用户界面）小部件以及有哪些 jQuery 插件可用。然后，你可以决定如何最好地实现想要的结果。例如，Wizard 和 MultiView 等控件可用于快速原型化应用程序。然后，当原型按你想要的方式工作时，你可以使用 jQuery 重新实现它。

要了解这些及其他服务器控件的更多信息，可以在 Internet 上搜索。例如，如果你想了解如何创建一个在应用程序执行时可以更改的表格，可以了解 Table 控件。此控件提供一种由列和单元格组成的容器。如果你需要创建一个通用容器，可以改用 Panel 控件。你可以向此控件添加静态文本（例如 Literal 控件生成的文本）以及其他控件。

## 你可能想使用的其他标准服务器控件

| 名称 | 说明 |
| :--- | :--- |
| Calendar | 显示一个日历，让用户可以选择日期。 |
| Wizard | 让你在单个 Web 表单中构建流程的步骤。 |
| MultiView | 充当 View 控件的容器，并让你在单个 Web 表单中提供两个或多个视图。 |
| View | 充当其他控件和 HTML 的容器。 |
| Table | 让你使用服务器端代码处理 HTML 表格、行和单元格。 |
| Panel | 充当其他控件和 HTML 的容器，这些内容可以作为一个组显示或隐藏。 |
| Literal | 将 HTML 或其他文本直接发送到浏览器。 |

## 你应该了解的 jQuery UI 小部件

| 控件 | 说明 |
| :--- | :--- |
| DatePicker | 一个可以从文本框切换或内联显示的日历。 |
| Accordion | 可折叠的内容面板，单击标题即可显示。 |
| Tabs | 一组选项卡，单击选项卡时一次显示一个选项卡的内容。 |
| Dialog | 一个可调整大小且可拖动的模式对话框。 |

## 你应该了解的一些常见 jQuery 插件类型

| 控件 | 说明 |
| :--- | :--- |
| Lightbox | 可用于打开缩略图的较大版本，然后让用户使用下一张和上一张按钮浏览图像集。 |
| Carousel | 显示一个或多个图像，并让用户使用下一张和上一张按钮浏览图像集。 |
| Slideshow | 从一组图像中自动一次显示一张图像。 |

## 说明

- ASP.NET Calendar 控件显示一个日历，让用户可以选择日期，但 jQuery UI 控件效果更好。
- Wizard 和 MultiView 控件让你在单个表单中提供多个不同的步骤或视图，但你可以通过使用由 jQuery 操作的 HTML div 标记来获得相同的结果。
- 如果你是 ASP.NET 开发人员，你应该知道如何使用 jQuery、jQuery UI 小部件和 jQuery 插件。然后，你可以决定是要使用 ASP.NET 控件还是 jQuery 来获得想要的结果。
- Table 和 Panel 控件让你在代码中处理 HTML 表格和 div 标记。
- Literal 控件让你将字符串文本添加到发送到浏览器的 HTML 中。
- 要了解有关使用任何 ASP.NET 服务器控件的更多信息，可以在 Internet 上搜索信息和示例，这些信息和示例非常丰富。

