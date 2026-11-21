
## The Order.aspx file

```
<div id="order">
    <p id="quantity">
        <asp:Label ID="Label2" runat="server" Text="Quantity:"></asp:Label>
        <asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>
        <asp:RequiredFieldValidator
            ID="RequiredFieldValidator1" runat="server"
            ControlToValidate="txtQuantity" Display="Dynamic"
            ErrorMessage="Quantity is a required field."
            CssClass="validation"></asp:RequiredFieldValidator>
        <asp:RangeValidator ID="RangeValidator1" runat="server"
            ControlToValidate="txtQuantity" Display="Dynamic"
            ErrorMessage="Quantity must range from 1 to 500."
            MaximumValue="500" MinimumValue="1" Type="Integer"
            CssClass="validation"></asp:RangeValidator>
    </p>
    <asp:Button ID="btnAdd" runat="server" Text="Add to Cart"
        OnClick="btnAdd_Click" />
    <asp:Button ID="Button1" runat="server" Text="Go to Cart"
        CausesValidation="False" PostBackUrl="~/Cart.aspx" />
</div>
</asp:Content>
```

## The Order.aspx.cs file

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Data;

public partial class Order : System.Web.UI.Page
{
    protected void btnAdd_Click(object sender, EventArgs e)
    {
        if (Page.IsValid)
        {
            Product selectedProduct = this.GetSelectedProduct();
            CartItemList cart = CartItemList.GetCart();
            CartItem cartItem = cart[selectedProduct.ProductID];
            if (cartItem == null)
            {
                cart.AddItem(selectedProduct, Convert.ToInt32(txtQuantity.Text));
            }
            else
            {
                cartItem.AddQuantity(Convert.ToInt32(txtQuantity.Text));
            }
            Response.Redirect("Cart.aspx");
        }
    }

    private Product GetSelectedProduct()
    {
        DataView productsTable = (DataView)
        SqlDataSource2.Select(DataSourceSelectArguments.Empty);
        DataRowView row = (DataRowView)productsTable[0];
        Product p = new Product();
        p.ProductID = row["ProductID"].ToString();
        p.Name = row["Name"].ToString();
        p.ShortDescription = row["ShortDescription"].ToString();
        p.LongDescription = row["LongDescription"].ToString();
        p.UnitPrice = (decimal)row["UnitPrice"];
        p.ImageFile = row["ImageFile"].ToString();
        return p;
    }
}
```

## Perspective

The DetailsView and FormView controls work well for any application that displays bound data one row at a time. The choice of which one to use depends mostly on how much control you want over the layout of the data. If you want to present a simple list of the fields in a row, the DetailsView control will automatically present data in that format. But if you need more control over the layout of the data, you’ll want to use the FormView control.

## Term

Master/Detail page

## Summary

- The DetailsView control displays the data for a single row of a data source. Although this control supports paging, it is typically used in combination with a list or GridView control that lets the user select the item to be displayed.

- A Master/Detail page is a page that displays a list of items from a database along with the details for one item in the list. The DetailsView control is often used for the detail portion of the page.

- The DetailsView control provides for editing, updating, and inserting rows without requiring any C# code. To implement that, this control provides six different command buttons. But if you want to control the appearance of the buttons, you can use command fields instead of command buttons.

- To provide for data validation, database exceptions, and concurrency errors, you can write event handlers for the events of the DetailsView control.

- To control the appearance of the fields in a DetailsView control, you can use template fields.

- The FormView control is similar to the DetailsView control, but the templates for the FormView control give you more control over how the data is displayed.

## Exercise 15-1 Develop an application that uses a DetailsView control

In this exercise, you'll develop an application that lets the user select a customer from a GridView control and maintain that customer in a DetailsView control. To make that easier, you'll start from an application with a page that contains a GridView control that lists customers and validation summary and label controls that will be used to display error messages.

## Review the starting code for the application

- 1. Open the Ex15CustMaintDetailsView application in the aspnet45_cs directory.
- 2. Review the aspx code for the SQL data source, and notice that it retrieves the Email, LastName, and FirstName columns from the Customers table.
- 3. Display the page in Design view, and notice that only the LastName and FirstName columns are displayed in the GridView control. That's because the Visible property of the Email column has been set to False. This column must be included in the data source, though, because it's the primary key of the Customers table, and it will be used to display the selected customer in a DetailsView control.
- 4. Run the application to see that you can page through the customers, but you can't select a customer.

## Add a select function to the GridView control

- 5. Add a command field to the GridView control that will let the user select a customer.
- 6. Run the application again and click the Select button for any customer. Notice how the formatting for the selected row changes. That's because a SelectedRowStyle element is included for the control.

## Add a default DetailsView control

- 7. Add a DetailsView control at the beginning of the division that contains the validation summary control, and set its width to 350 pixels.
- 8. Create a data source for the DetailsView control that retrieves each of the columns from the Customers table for the customer that's selected in the GridView control. Be sure to generate Insert, Update, and Delete statements and use optimistic concurrency.
- 9. Use the Add Field dialog box to add a command field that lets the user Edit, Delete, and Add rows.
- 10. Run the application, display the last page of customers in the GridView control, and select customer "Barbara White". The data for that customer should be displayed in the DetailsView control.
- 11. Click the Edit button to see that the text boxes that let you edit the data for a customer are all the same size, and the text box for the address is too small to display the full address for this customer.

- 12. Click the Cancel button to exit from Edit mode, and close the browser window.

## Create templates for the DetailsView control

- 13. Use the Fields dialog box to convert each of the bound fields in the DetailsView control to a template field.

- 14. Modify the EditItem template for each field except the Email and State fields so the width of the text box is appropriate for the data, and so the user can't enter more characters than are allowed by the database. (LastName, FirstName, and PhoneNumber: 20 characters; Address: 40 characters; City: 30 characters; and ZipCode: 9 characters.)

- 15. Assign a meaningful name to each text box you just modified. Then, add a required field validator to each of these fields that displays an asterisk to the right of the text box and displays an error message in the validation summary control if a value isn't entered in the field.

- 16. Add another data source to the page below the data source for the DetailsView control. This data source should retrieve the StateCode and StateName columns from the States table and sort the results by the StateName column.

- 17. Replace the text box in the EditItem template for the State field with a drop-down list, and bind the list to the data source you just created so the state name is displayed in the drop-down list and the state code is stored in the list. Then, use the DataBindings dialog box (see chapter 13) to bind the SelectedValue property of the drop-down list to the State field of the Customers table.

- 18. Run the application and click the Edit button in the DetailsView control to make sure you have the controls in the EditItem template formatted properly.

- 19. Copy the text boxes, validation controls, and drop-down list you created for the EditItem templates to the InsertItem templates of the same fields. In addition, add a required field validator to the InsertItem template for the Email field, and modify the text box so it's wider and accommodates a maximum of 25 characters.

- 20. Run the application again and click the New button. The InsertItem template should look just like the EditItem template except the email field is editable.

## Add code to check for database and concurrency errors

- 21. Add event handlers for the ItemUpdated, ItemDeleted, and ItemInserted events of the DetailsView control. The ItemUpdated and ItemDeleted methods should check for both database and concurrency errors, but the ItemInserted method should check only for database errors. Display an appropriate error message in the label at the bottom of the page if an error is detected. Otherwise, bind the GridView control so it reflects the current data. If you need help, refer to figure 15-11.

- 22. Run the application and test it to make sure it works correctly.
