
## The Default.aspx file

```
<Fields>
    <asp:BoundField DataField="ProductID" HeaderText="ID"
        ReadOnly="True" />
    <asp:BoundField DataField="Name" HeaderText="Name" />
    <asp:BoundField DataField="UnitPrice" HeaderText="Price"
        DataFormatString="{0:c}" />
    <asp:BoundField DataField="OnHand" HeaderText="On Hand" />
    <asp:BoundField DataField="ShortDescription" HeaderText="Short
        Description" />
    <asp:BoundField DataField="LongDescription" HeaderText="Long
        Description" />
    <asp:BoundField DataField="CategoryID" HeaderText="Category ID" />
</Fields>
<asp:DetailsView>
    <asp:SqlDataSource runat="server" ID="SqlDataSource3"
        ConnectionString="<%$ ConnectionStrings:HawkesConnectionString %>"
        SelectCommand="SELECT [ProductID], [Name], [ShortDescription],
            [LongDescription], [UnitPrice], [OnHand]
            FROM [Products] WHERE ([CategoryID] = @ProductID)">
        <asp:ControlParameter ControlID="grdProducts" Type="String"
            PropertyName="SelectedValue" Name="ProductID" />
    </asp:SqlDataSource>
</asp:DetailsView>
<ContentTemplate>
    <asp:UpdatePanel>
</div>
<div id="views">
    <h2>Most viewed</h2>
    <asp:UpdatePanel ID="pnlViews" runat="server">
        <Triggers>
            <asp:AsyncPostBackTrigger ControlID="grdProducts"
                EventName="SelectedIndexChanged" />
        </Triggers>
        <ContentTemplate>
            <asp:GridView ID="grdViews" runat="server"
                AutoGenerateColumns="false" Width="200">
                <Columns>
                    <asp:BoundField DataField="ProductName" HeaderText="Product" />
                    <asp:BoundField DataField="ViewCount" HeaderText="Views" />
                    <asp:BoundField DataField="CategoryID" HeaderText="CatID" />
                </Columns>
            </asp:GridView>
        </asp:UpdateProgress>
        <div class="spinner"><img src="Images/spinner.gif"
            alt="Please Wait" /></loading...<div>
        </asp:UpdatePanel>
    </ContentTemplate>
</asp:UpdatePanel>
<ContentTemplate>
    <asp:UpdatePanel>
</div>
</form>
```

## The code-behind file

Figure 22-14 presents the code-behind file for the page. This file consists of a private constant, a private helper method, and three event handlers.

The private constant is a string constant named APP_KEY. This will be used as the key value when working with the variable in application state that holds the ProductViewList object. Using a constant in this way, rather than typing out "viewlist" each time you use the key, is a good way to reduce the chance of errors.

The private helper method is called BindViewGrid, and it accepts a list of ProductView objects as a parameter. As its name implies, this method gets the list, sets it as the data source for the GridView control that displays the number of product views, and calls the GridView control's DataBind method. This causes the product view information to show on the page. The BindViewGrid method is called when the page loads, and whenever a user views a product.

The first event handler is the Page_Load event handler. It starts by declaring a ProductViewList object named viewlist. Then, it checks application state to see if it contains an item with the same name as the APP_KEY constant value. If it doesn't, a new object is created from the ProductViewList class, and this object is added to application state. Otherwise, the item in application state is cast as a ProductViewList object and assigned to the viewlist variable. After the viewlist variable is loaded, its Display method is called to send a list of ProductView objects to the BindViewGrid method.

The second event handler handles the SelectedIndexChanged event of the products GridView control, which is fired whenever a user views a product. It starts by declaring a new ProductView object. Then, it loads the object's properties with data about the product that's been selected for viewing.

The ProductID property value comes from the SelectedValue property of the GridView control for the products. This is because the GridView control's DataKeys property is set to ProductID. In contrast, the ProductName property value has to come from the SelectedRow property of the GridView control. The CategoryID value comes from the SelectedValue property of the category drop-down list, and the ViewCount property value is set to a default value of 1.

Next, this method locks application state so another user can't modify it at the same time. Then, it gets a reference to the ProductViewList item in application state, stores it in a variable named viewlist, adds the viewed product to the viewlist variable, and unlocks application state. Last, the viewlist's Display method is called to sort the list of ProductView objects, and the list is passed to the BindViewGrid method.

The third event handler is called Reset, and as you saw in the aspx code, it is called by both the category drop-down list and the Clear Selection button. It sets the SelectedIndex property of the products GridView control to -1, which clears the selected item in the GridView control. This also clears the data from the DetailsView control, since it gets the parameter value for its select method from the GridView control's SelectedValue property.

## The Default.aspx.cs file

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

public partial class _Default : System.Web.UI.Page
{
    private const string APP_KEY = "viewlist";

    protected void Page_Load(object sender, EventArgs e) {
    ProductViewList viewlist;
    if (Application[APP_KEY] == null) {
    viewlist = new ProductViewList();
    Application.Add(APP_KEY, viewlist);
    }
    else {
    viewlist = (ProductViewList)Application[APP_KEY];
    BindViewGrid(viewlist.Display());
    }
    }

    protected void grdProducts_SelectedIndexChanged(object sender,
    EventArgs e) {
    ProductView view = new ProductView();
    view.ProductID = grdProducts.SelectedValue.ToString();
    view.ProductName = grdProducts.SelectedRow.Cells[2].Text;
    view.CategoryID = ddlCategory.SelectedValue.ToString();
    view.ViewCount = 1;

    Application.Lock();
    ProductViewList viewlist = (ProductViewList)Application[APP_KEY];
    viewlist.Add(view);
    Application.Unlock();

    BindViewGrid(viewlist.Display());
    }

    protected void Reset(object sender, EventArgs e) {
    grdProducts.SelectedIndex = -1;
    }

    private void BindViewGrid(List<ProductView> views) {
    grdViews.DataSource = views;
    grdViews.DataBind();
    }
}
```

## Description

- The code-behind file uses a ProductViewList object stored in application state to display and update the number of times each product has been viewed.

## Perspective

Now that you've completed this chapter, you should be able to use the ASP.NET Ajax server controls to develop Ajax-enabled web applications of your own. Of course, there's a lot more to learn about ASP.NET Ajax than what's presented here. You may also want to take a different approach to using Ajax and learn how to use jQuery to implement Ajax applications. For that, we recommend _Murach's JavaScript and jQuery_.

## Terms

| rich Internet application (RIA) | ASP.NET Ajax client-side framework |
|---|---|
| Asynchronous JavaScript and XML (Ajax) | ASP.NET Ajax server controls |
| XMLHttpRequest (XHR) object | ASP.NET Ajax Control Toolkit |
| ASP.NET Ajax | web service |
| asynchronous postback | proxy |

## Summary

- Asynchronous JavaScript and XML (Ajax) is a framework that allows you to develop rich Internet applications (RIA). These are web applications that provide advanced functionality and quick response times. Unlike other RIA frameworks, Ajax uses just the features that are built into modern browsers.
- With a traditional web request, the browser sends an HTTP request to the web server, receives an HTTP response back, and reloads the page. With an Ajax request, portions of the page can be updated without having to perform a full HTTP request and response cycle, so the page doesn't have to be reloaded.
- Ajax works by using JavaScript and the browser's XMLHttpRequest (XHR) object to send an asynchronous request to the server. The server processes the request and sends back only the data needed to update the page. JavaScript then parses the data in the response and updates the page.
- ASP.NET Ajax is a framework that lets you build RIAs with standard server controls that are combined with Ajax server controls.
- The ASP.NET Ajax client-side framework is a JavaScript library that interacts with the ASP.NET application server through the XHR object. The ASP.NET Ajax server controls are server controls that Ajax-enable a page. The optional ASP.NET Ajax Control Toolkit is a collection of components and server control extensions that add effects, animations, and interactive features to a page.
- The ScriptManager control enables asynchronous postbacks on a page. The UpdatePanel control encloses the standard server controls that are updated during an asynchronous postback.
- The Timer control triggers a periodic asynchronous postback. The UpdateProgress control displays information only while an asynchronous postback is in progress.
