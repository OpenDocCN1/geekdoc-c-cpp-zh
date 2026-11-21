
## Cart页面的aspx文件 (Cart.aspx)

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Cart.aspx.cs"
    Inherits="Cart" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title>Chapter 4: Shopping Cart</title>
    <link href="Styles/Main.css" rel="stylesheet" type="text/css" />
    <link href="Styles/Cart.css" rel="stylesheet" type="text/css" />
</head>
<body>
    <header>
        <img src="Images/banner.jpg" alt="Halloween Store" />
    </header>
    <section>
        <form id="form1" runat="server">
            <h1>Your shopping cart</h1>
            <asp:ListBox ID="lstCart" runat="server"></asp:ListBox>
            <div id="cartButtons">
                <asp:Button ID="btnRemove" runat="server" Text="Remove Item"
                    OnClick="btnRemove_Click" CssClass="button" />
                <br />
                <asp:Button ID="btnEmpty" runat="server" Text="Empty Cart"
                    OnClick="btnEmpty_Click" CssClass="button" />
            </div>
            <div id="shopButtons">
                <asp:Button ID="btnContinue" runat="server"
                    PostBackUrl="~/Order.aspx" Text="Continue Shopping"
                    CssClass="button" />
                <asp:Button ID="btnCheckout" runat="server" Text="Check Out"
                    OnClick="btnCheckout_Click" CssClass="button" />
            </div>
            <p id="message">
                <asp:Label ID="lblMessage" runat="server"
                    EnableViewState="False"></asp:Label>
            </p>
        </form>
    </section>
</body>
</html>
```

## Description

- Cart.aspx页面使用列表框来显示购物车。
- lblMessage服务器控件的EnableViewState属性设置为False，因此C#代码设置的消息在页面回发时会被清除。
- btnContinue按钮使用跨页回发将页面回发到Order.aspx页面。其他按钮回发到Cart页面，其中按钮OnClick属性指定的事件处理程序将被执行。

## Cart页面的C#代码

图4-21展示了Cart页面的代码隐藏文件。此代码首先声明一个类级变量，用于保存购物车的CartItemList对象。然后，每次加载页面时，Page_Load方法调用CartItemList类的GetCart方法，从会话状态中检索购物车并将其存储在此变量中。

如果是首次加载页面，Page_Load方法还会调用DisplayCart方法。该方法首先清除将显示购物车项目的列表框。然后，它使用for循环为购物车列表中的每个项目向列表框添加一项。请注意，此语句使用CartItemList对象的Count属性获取购物车中CartItem对象的数量，并使用CartItem对象的Display方法获取要在列表框控件中显示的字符串。

如果用户单击“Remove Item”按钮，将执行btnRemove_Click方法。该方法首先确保购物车中至少有一个项目，并且购物车列表框中已选中一个项目。如果是，则使用CartItemList对象的RemoveAt方法从购物车中删除选定的项目。然后，调用DisplayCart方法以刷新列表框中的项目。

如果用户单击“Empty Cart”按钮，将执行btnEmpty_Click方法。该方法调用CartItemList对象的Clear方法来清除购物车。然后，它调用列表框Items集合的Clear方法来清除该列表。

请注意，不过，与其使用Clear方法清除列表框，该方法也可以调用DisplayCart方法。同样，btnRemove_Click方法可以使用列表框Items集合的Remove方法来删除选定索引处的项目，而不是调用DisplayCart方法。这只是表明，像这样的方法通常有不止一种编码方式。

还要注意，Cart页面不包含“Continue Shopping”按钮Click事件的方法。这是因为该按钮使用PostBackUrl属性直接回发到Order.aspx页面。因此，如果用户单击“Continue Shopping”按钮，Cart页面不会被执行。

## Cart页面的代码隐藏文件 (Cart.aspx.cs)

```csharp
// using statements go here
public partial class Cart : System.Web.UI.Page
{
    private CartItemList cart;

    protected void Page_Load(object sender, EventArgs e)
    {
        //retrieve cart object from session state on every post back
        cart = CartItemList.GetCart();

        //on initial page load, add cart items to list control
        if (!IsPostBack)
            this.DisplayCart();
    }

    protected void btnRemove_Click(object sender, EventArgs e)
    {
        //if cart contains items and user has selected an item...
        if (cart.Count > 0) {
            if (lstCart.SelectedIndex > -1) {
                //remove selected item from cart and re-add cart items
                cart.RemoveAt(lstCart.SelectedIndex);
                this.DisplayCart();
            }
            else { //if no item is selected, notify user
                lblMessage.Text = "Please select an item to remove.";
            }
        }
    }

    private void DisplayCart()
    {
        //remove all current items from list control
        lstCart.Items.Clear();

        //loop through cart and add each item's Display value to the control
        for (int i = 0; i < cart.Count; i++) {
            lstCart.Items.Add(this.cart[i].Display());
        }
    }

    protected void btnEmpty_Click(object sender, EventArgs e)
    {
        //if cart has items, clear both cart and list control
        if (cart.Count > 0) {
            cart.Clear();
            lstCart.Items.Clear();
        }
    }

    protected void btnCheckOut_Click(object sender, EventArgs e) {
        lblMessage.Text = "Sorry, that function hasn't been implemented yet.";
    }
}
```

## Perspective

本章的目的是让你开始开发多页Web应用程序。现在，如果本章起到了作用，你应该能够开发自己的多页应用程序。是的，还有很多东西要学，但你已经有了一个良好的开端。

不过，坦率地说，购物车应用程序中的大部分C#代码都很难，即使是像这样一个简单的应用程序也是如此。因此，如果你对C#的经验有限，可能会难以理解部分代码。你可能也会在为新应用程序编写相同类型的代码时遇到困难。

如果是这种情况，我们建议你获取我们最新的C#图书。它将帮助你快速掌握C#语言。它将向你展示如何使用几十个.NET类，例如List<T>类。它将向你展示如何开发面向对象的Windows应用程序。它是一本极佳的工作参考书。而且，它是本书的完美伴侣，本书假设你已经了解C#。

## Terms

- NuGet包
- 类库
- HTTP重定向消息
- 跨页回发
- 自定义属性
- 绝对URL
- 相对URL
- 数据源
- 绑定数据源
- 会话状态
- 会话状态对象
- 会话ID
- Cookie
- 数据传输对象 (DTO)
- LINQ扩展方法
- Lambda表达式

## Summary

- 在ASP.NET网站中，App_Code文件夹用于非页面类，App_Data文件夹用于数据库文件。
- 当你从ASP.NET网站模板而不是空网站模板启动新网站时，会包含许多文件夹和文件。这些可以作为新网站以及其他网站的创意来源。
- 默认情况下，网站的起始页是Default.aspx页面，但你可以将其更改为任何想要的页面。
- 如果你的网站需要使用类库的一部分类，可以将类库程序集添加到网站的Bin文件夹中。
- 在Web窗体的代码隐藏文件中，可以使用Transfer方法转到另一个页面而无需返回浏览器。或者，可以使用Redirect方法向浏览器发送HTTP重定向消息，导致浏览器请求新页面。
- 使用跨页回发时，按钮的PostBackUrl属性指定用户单击按钮时请求的页面。然后，可以使用PreviousPage属性结合FindControl方法或自定义属性来获取前一页的数据。
- 要标识控件应转移到的页面，可以使用绝对URL或相对URL。
- 在ASP.NET网站中，数据源可用于从数据库（如SQL Server数据库）的特定行和列中获取数据。然后，可以将数据源绑定到下拉列表等控件。你也可以使用C#从数据源获取数据。
- ASP.NET使用会话状态为应用程序的每个用户创建会话状态对象。此对象可用于存储在应用程序页面之间使用的数据。
- 要使会话状态工作，ASP.NET会创建一个作为Cookie发送到浏览器的会话ID。然后，浏览器在每次请求时将此ID返回到服务器，以便服务器可以将用户与正确的会话状态对象关联起来。

