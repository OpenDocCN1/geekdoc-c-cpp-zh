# The Default.aspx.cs file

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
    viewList.Add(view);
    Application.UnLock();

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

# Description

+   - The code-behind file uses a ProductViewList object stored in application state to display and update the number of times each product has been viewed.