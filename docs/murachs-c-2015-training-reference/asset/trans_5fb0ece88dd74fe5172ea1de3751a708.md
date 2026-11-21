

## 产品维护应用程序的代码

图 12-13 至 12-15 显示了产品维护窗体、新建产品窗体和 Validator 类的代码。由于你在图 12-3 中已看到 Product 类的代码，此处不再重复。此外，因为你不需要知道 ProductDB 类的实现方式即可理解本应用程序的工作原理，我也不会展示该类的代码。不过，如果你感兴趣，可以在第 21 章和第 22 章中找到该类的三种不同实现。

如图 12-13 所示，产品维护窗体的代码首先声明一个名为 products 的 List<> 类型类变量。接着，在窗体的 Load 事件处理程序中，调用 ProductDB 类的 GetProducts 方法，使用 Products 文件中的数据创建 Product 对象并填充此列表。然后，调用 FillProductListBox 方法。该方法使用 foreach 循环，将每个产品的 GetDisplayText 方法返回的字符串添加到列表框中。请注意，向该方法传递了一个制表符字符，因此产品的显示效果如图 12-11 所示。

如果用户单击“添加产品”按钮，将创建新建产品窗体的实例，并调用该窗体的 GetNewProduct 方法。如果该方法返回的 Product 对象不是 null，则将产品添加到 products 列表中。然后，调用 ProductDB 类的 SaveProducts 方法来更新 Products 文件，并调用 FillProductListBox 方法刷新列表框，以便包含新产品。

如果用户在列表中选择一个产品并单击“删除产品”按钮，将显示一个确认对话框。然后，如果用户确认删除，将从 products 列表中移除该产品，更新 Products 文件，并刷新列表框。

新建产品窗体的代码如图 12-14 所示。它声明一个名为 product 的私有 Product 对象。然后，从产品维护窗体调用的 GetNewProduct 方法首先以对话框形式显示新建产品窗体。如果用户在此对话框中单击“保存”按钮，将调用 IsValidData 方法来验证数据。该方法对窗体上的每个文本框调用 Validator 类的 IsPresent 方法。此外，它还为价格文本框调用 IsDecimal 方法。

如果所有值都有效，将使用用户输入的值创建一个新的 Product 对象，关闭对话框，并将 Product 对象返回到产品维护窗体。相比之下，如果用户单击“取消”按钮，将关闭对话框，并将初始化为 null 的 product 变量返回到产品维护窗体。

如图 12-15 所示，Validator 类的代码应该不会让你感到意外。事实上，你在图 12-10 中已经见过类似的代码。唯一的区别是，此版本的 Validator 类既包含 IsDecimal 方法，也包含 IsPresent 方法。请注意，由于产品维护应用程序不使用 IsInt32 或 IsWithinRange 方法，我已从本图中省略了这些方法。

### 产品维护窗体的代码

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

### 新建产品窗体的代码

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

### Validator 类的代码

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

### 注意

- 此处未显示 IsInt32 和 IsWithinRange 方法的代码，因为产品维护应用程序不使用这些方法。

## 创建类的更多技能

除了你在本章中已经学习的创建类的技能之外，你还应该了解一些可能不时会用到的其他技能。你现在将学习这些技能。

### 如何编写自动实现的属性

如果你回头看图 12-7 中的 Code 属性，你会发现 get 和 set 访问器只是返回实例变量的值，并将 value 参数赋给实例变量。在这种情况下，你可以将属性编码为自动实现的属性，如图 12-16 所示。自动实现的属性为编写简单属性提供了一种简写形式。例如，本图中第一个示例的自动实现属性等同于图 12-7 中显示的 Code 属性。

使用自动实现的属性时，你应该知道编译器会为你创建一个私有实例变量。正因为如此，该属性只能通过 get 和 set 访问器访问。你还应该知道，可以通过省略 set 关键字来创建只读自动实现的属性，如本图中第二个示例所示。但是，你不能创建只写自动实现的属性。

第二个示例还表明，你可以为自动实现的属性分配初始值。这对于只读属性尤其有用，因为其值无法以其他方式设置。

本图中的第三个和第四个示例显示了设置和获取第一个示例中自动实现属性值的语句。如果你将这些语句与图 12-7 中设置和获取属性值的语句进行比较，你会发现它们是相同的。

