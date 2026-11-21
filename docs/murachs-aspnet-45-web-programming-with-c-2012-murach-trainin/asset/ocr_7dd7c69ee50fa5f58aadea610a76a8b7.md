# Common HTML helpers

| Html Helpers | Corresponding HTML |
| :--- | :--- |
| Html.ActionLink | <a href="...">Text</a> |
| Html.BeginForm | <form action="" method="post"> |
| Html.Checkbox[For] | <input type="checkbox" /> |
| Html.DropDownList[For] | <select></select> |
| Html.Hidden[For] | <input type="hidden" /> |
| Html.Label[For] | <label for="" /> |
| Html.Password[For] | <input type="password" /> |
| Html.RadioButton[For] | <input type="radio" /> |
| Html.TextArea[For] | <textarea></textarea> |
| Html.TextBox[For] | <input type="text" /> |

# Controls in the Order/Index.cshtml view

```
@model Ch24ShoppingCartMVC.Models.OrderViewModel
@{
    ViewBag.Title = "Order Page";
    var product = Model.SelectedProduct;
}
@section css {
    <link href="~/Content/Order.css" rel="stylesheet" />
}
<form id="frmDropDown" action="/Order/Index/" method="post">
    <h1>Halloween Store Order Page</h1>
    <label>Please select a product&nbsp;&nbsp;</label>
    <select id="ddlProducts" name="products" class="autoPostBack">
        @foreach (var item in Model.ProductList) {
            <option value="@item.Value" selected="@item.Selected">
                @item.Text</option>
        }
    </select>
</form>
@using (Html.BeginForm("List", "Cart", FormMethod.Post,
    new { id = "frmCart" })) {
    <div id="productData">
        @Html.Label("ProductName", product.Name)
        <label id="lblShortDescription">
            @product.ShortDescription,
        </label>
        <label id="lblLongDescription">@product.LongDescription</label>
        <label id="lblUnitPrice">@product.UnitPrice.ToString("c2")</label>
        <label id="lblQuantity">@product.Quantity&nbsp;</label>
        <input id="txtQuantity" name="txtQuantity" type="text"
            value="@product.Quantity" />
        <input type="hidden" name="hdnId" value="@product.ProductID" />
        <br />
        <input type="submit" id="btnAdd" value="Add to Cart" />
    </div>
}
<img src="~/Content/Images/Products/@product.ImageFile" alt="" />
```

Figure 24-12 How to work with controls