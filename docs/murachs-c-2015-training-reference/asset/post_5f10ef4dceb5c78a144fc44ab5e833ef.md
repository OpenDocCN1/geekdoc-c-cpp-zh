
## The code for the Product Maintenance application

Figures 12-13 through 12-15 show the code for the Product Maintenance form, the New Product form, and the Validator class. Since you saw the code for the Product class in figure 12-3, I won’t repeat it here. Also, because you don’t need to know how the ProductDB class is implemented to understand how this application works, I won’t present the code for that class either. If you’re interested, however, you’ll find three different implementations of this class in chapters 21 and 22.

The code for the Product Maintenance form, shown in figure 12-13, begins by declaring a class variable named products of the List<> type. Next, in the Load event handler for the form, the GetProducts method of the ProductDB class is called to fill this list with Product objects created from the data in the Products file. Then, the FillProductListBox method is called. This method uses a foreach loop to add the string returned by each product’s GetDisplayText method to the list box. Notice that a tab character is passed to this method so the products appear as shown in figure 12-11.

If the user clicks the Add Product button, an instance of the New Product form is created, and the GetNewProduct method of that form is called. If the Product object returned by this method isn’t null, the product is added to the products list. Then, the SaveProducts method of the ProductDB class is called to update the Products file, and the FillProductListBox method is called to refresh the list box so the new product is included.

If the user selects a product in the list and clicks the Delete Product button, a confirmation dialog box is displayed. Then, if the user confirms the deletion, the product is removed from the products list, the Products file is updated, and the list box is refreshed.

The code for the New Product form is shown in figure 12-14. It declares a private Product object named product. Then, the GetNewProduct method that’s called from the Product Maintenance form starts by displaying the New Product form as a dialog box. If the user clicks the Save button in this dialog box, the IsValidData method is called to validate the data. This method calls the IsPresent method of the Validator class for each text box on the form. In addition, it calls the IsDecimal method for the Price text box.

If all of the values are valid, a new Product object is created with the values entered by the user, the dialog box is closed, and the Product object is returned to the Product Maintenance form. In contrast, if the user clicks the Cancel button, the dialog box is closed and the product variable, which is initialized to null, is returned to the Product Maintenance form.

The code for the Validator class, shown in figure 12-15, should present no surprises. In fact, you saw code similar to this code back in figure 12-10. The only difference is that this version of the Validator class includes an IsDecimal method as well as an IsPresent method. Note that because the Product Maintenance application doesn’t use the IsInt32 or IsWithinRange methods, I omitted those methods from this figure.

### The code for the Product Maintenance form

```
public partial class frmProductMain : Form
{
    public frmProductMain()
    {
        InitializeComponent();
    }

    private List<Product> products = null;

    private void frmProductMain_Load(object sender, EventArgs e)
    {
        products = ProductDB.GetProducts();
        FillProductListBox();
    }

    private void FillProductListBox()
    {
        lstProducts.Items.Clear();
        foreach (Product p in products)
        {
            lstProducts.Items.Add(p.GetDisplayText("\t"));
        }
    }

    private void btnAdd_Click(object sender, EventArgs e)
    {
        frmNewProduct newProductForm = new frmNewProduct();
        Product product = newProductForm.GetNewProduct();
        if (product != null)
        {
            products.Add(product);
            ProductDB.SaveProducts(products);
            FillProductListBox();
        }
    }

    private void btnDelete_Click(object sender, EventArgs e)
    {
        int i = lstProducts.SelectedIndex;
        if (i != -1)
        {
            Product product = products[i];
            string message = "Are you sure you want to delete "
                + product.Description + "?";
            DialogResult button =
                MessageBox.Show(message, "Confirm Delete",
                MessageBoxButtons.YesNo);
            if (button == DialogResult.Yes)
            {
                products.Remove(product);
                ProductDB.SaveProducts(products);
                FillProductListBox();
            }
        }
    }

    private void btnExit_Click(object sender, EventArgs e)
    {
        this.Close();
    }
}
```

### The code for the New Product form

```
public partial class frmNewProduct : Form
{
    public frmNewProduct()
    {
        InitializeComponent();
    }

    private Product product = null;

    public Product GetNewProduct()
    {
        this.ShowDialog();
        return product;
    }

    private void btnSave_Click(object sender, EventArgs e)
    {
        if (IsValidData())
        {
            product = new Product(txtCode.Text,
                txtDescription.Text, Convert.ToDecimal(txtPrice.Text));
            this.Close();
        }
    }

    private bool IsValidData()
    {
        return Validator.IsPresent(txtCode) &&
            Validator.IsPresent(txtDescription) &&
            Validator.IsPresent(txtPrice) &&
            Validator.IsDecimal(txtPrice);
    }

    private void btnCancel_Click(object sender, EventArgs e)
    {
        this.Close();
    }
}
```

### The code for the Validator class

```
public static class Validator
{
    private static string title = "Entry Error";

    public static string Title
    {
        get
        {
            return title;
        }
        set
        {
            title = value;
        }
    }

    public static bool IsPresent(TextBox textBox)
    {
        if (textBox.Text == "")
        {
            MessageBox.Show(textBox.Tag + " is a required field.", Title);
            textBox.Focus();
            return false;
        }

        return true;
    }

    public static bool IsDecimal(TextBox textBox)
    {
        decimal number = 0m;
        if (Decimal.TryParse(textBox.Text, out number))
        {
            return true;
        }
        else
        {
            MessageBox.Show(textBox.Tag + " must be a decimal value.", Title);
            textBox.Focus();
            return false;
        }
    }
}
```

### Note

- The code for the IsInt32 and IsWithinRange methods isn't shown here because these methods aren't used by the Product Maintenance application.

## More skills for creating a class

In addition to the skills you've already learned in this chapter for creating classes, you should know about some other skills that you may want to use from time to time. You'll learn about those skills now.

### How to code auto-implemented properties

If you look back at the Code property in figure 12-7, you'll see that the get and set accessors simply return the value of an instance variable and assign the value parameter to the instance variable. When that's the case, you can code the property as an auto-implemented property as shown in figure 12-16. Auto-implemented properties provide a shorthand for coding simple properties. The auto-implemented property in the first example in this figure, for example, is equivalent to the Code property shown in figure 12-7.

When you use an auto-implemented property, you should know that the compiler creates a private instance variable for you. Because of that, this property is only accessible through the get and set accessors. You should also know that you can create a read-only auto-implemented property by omitting the set keyword as shown in the second example in this figure. However, you can't create write-only auto-implemented properties.

The second example also shows that you can assign an initial value to an auto-implemented property. That's particularly useful for a read-only property, since its value can't be set in any other way.

The third and fourth examples in this figure show statements that set and get the value of the auto-implemented property in the first example. If you compare these statements with the statements in figure 12-7 that set and get the value of a property, you'll see that they're identical.
