

## 客户维护窗体的代码

图 20-12 显示了客户维护窗体的代码。由于此窗体不包含 Load 事件处理程序，因此首次显示窗体时不会显示任何数据。然后，用户必须输入客户 ID 并单击“获取客户”按钮以检索客户数据，或单击“添加”按钮以添加新客户。

“获取客户”按钮的 Click 事件处理程序首先调用名为 Validator 的类中的 IsPresent 和 IsInt32 方法，以检查用户是否输入了客户 ID 以及客户 ID 是否为整数。此类包含与您在第 12 章中看到的 Validator 类中的方法类似的方法。

如果客户 ID 是整数，则将此值传递给名为 GetCustomer 的方法。该方法调用 CustomerDB 类的 GetCustomer 方法以获取指定 ID 的客户。然后，由此方法返回的 Customer 对象存储在名为 customer 的类变量中。

请注意，调用 CustomerDB 类的 GetCustomer 方法的语句位于 try-catch 语句中。这是因为，如果在执行此方法期间发生 SQL Server 错误，则异常会被抛出到调用方法。然后，此方法必须捕获异常。您将看到此应用程序调用的所有数据库类方法都使用了相同的技术。

执行 GetCustomer 方法后，事件处理程序检查 Customer 对象是否包含 null 值。如果是，则会显示一条消息，指示未找到客户，并调用名为 ClearControls 的方法。该方法向窗体上的文本框分配空字符串，禁用“修改”和“删除”按钮，并激活客户 ID 文本框，以便用户可以输入另一个 ID。

如果 Customer 对象不包含 null 值，则会调用名为 DisplayCustomer 的方法，以在窗体上的文本框中显示 Customer 对象的属性。该方法还启用“修改”和“删除”按钮，以便用户可以修改或删除所选客户。（首次显示窗体时，这些按钮处于禁用状态，并且每次清除窗体时它们都会被禁用。）

```csharp
public partial class frmCustomerMaintenance : Form
{
    private Customer customer;

    private void btnGetCustomer_Click(object sender, EventArgs e)
    {
        if (Validator.IsPresent(txtCustomerID) &&
            Validator.IsInt32(txtCustomerID))
        {
            int customerID = Convert.ToInt32(txtCustomerID.Text);
            this.GetCustomer(customerID);
            if (customer == null)
            {
                MessageBox.Show("No customer found with this ID. " +
                    "Please try again.", "Customer Not Found");
                this.ClearControls();
            }
            else
                this.DisplayCustomer();
        }
    }

    private void GetCustomer(int customerID)
    {
        try
        {
            customer = CustomerDB.GetCustomer(customerID);
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message, ex.GetType().ToString());
        }
    }

    private void ClearControls()
    {
        txtCustomerID.Text = "";
        txtName.Text = "";
        txtAddress.Text = "";
        txtCity.Text = "";
        txtState.Text = "";
        txtZipCode.Text = "";
        btnModify.Enabled = false;
        btnDelete.Enabled = false;
        txtCustomerID.Focus();
    }
}
```

如果用户单击“添加”按钮，则该按钮的 Click 事件处理程序将以对话框形式显示“添加/修改客户”窗体。但首先，它将此窗体的公共 addCustomer 字段设置为 true，以便窗体知道正在添加新客户。如果客户添加成功，则从“添加/修改客户”窗体中检索新客户。然后，新客户的数据显示在窗体上，并启用“修改”和“删除”按钮。

“修改”按钮的 Click 事件处理程序类似。但是，它将“添加/修改客户”窗体的 addCustomer 字段设置为 false，以指示正在修改客户。此外，它将公共 customer 字段设置为当前 Customer 对象。这样，窗体可以显示此数据，而无需再次从数据库中检索。

如果客户修改成功，则从“添加/修改客户”窗体中检索更新后的客户，并在窗体上显示客户的新数据。但是，如果发生并发错误，则将“添加/修改客户”窗体的结果设置为 DialogResult.Retry。然后，调用 GetCustomer 方法以再次检索客户。

如果找到客户，则表示并发错误是由另一用户修改客户引起的。在这种情况下，该客户的更新数据将显示在窗体上。但是，如果未找到客户，则表示另一用户删除了客户。然后，调用 ClearControls 方法以清除窗体上的文本框，禁用“修改”和“删除”按钮，并激活客户 ID 文本框。

```csharp
private void DisplayCustomer()
{
    txtName.Text = customer.Name;
    txtAddress.Text = customer.Address;
    txtCity.Text = customer.City;
    txtState.Text = customer.State;
    txtZipCode.Text = customer.ZipCode;
    btnModify.Enabled = true;
    btnDelete.Enabled = true;
}

private void btnAdd_Click(object sender, EventArgs e)
{
    frmAddModifyCustomer addCustomerForm = new frmAddModifyCustomer();
    addCustomerForm.addCustomer = true;
    DialogResult result = addCustomerForm.ShowDialog();
    if (result == DialogResult.OK)
    {
        customer = addCustomerForm.customer;
        txtCustomerID.Text = customer.CustomerID.ToString();
        this.DisplayCustomer();
    }
}

private void btnModify_Click(object sender, EventArgs e)
{
    frmAddModifyCustomer modifyCustomerForm = new frmAddModifyCustomer();
    modifyCustomerForm.addCustomer = false;
    modifyCustomerForm.customer = customer;
    DialogResult result = modifyCustomerForm.ShowDialog();
    if (result == DialogResult.OK)
    {
        customer = modifyCustomerForm.customer;
        this.DisplayCustomer();
    }
    else if (result == DialogResult.Retry)
    {
        this.GetCustomer(customer.CustomerID);
        if (customer != null)
        {
            this.DisplayCustomer();
        }
        else
        {
            this.ClearControls();
        }
    }
}
```

如果用户单击“删除”按钮，则该按钮的 Click 事件处理程序首先显示一个对话框以确认删除操作。如果确认操作，则调用 CustomerDB 类的 DeleteCustomer 方法来删除客户。如果该方法返回 false，则会显示一条错误消息，指示客户已被更新或删除，并再次检索客户。然后，如果找到客户，则显示客户的更新数据。否则，清除窗体。如果客户成功删除，也会清除窗体。

```csharp
private void btnDelete_Click(object sender, EventArgs e)
{
    DialogResult result = MessageBox.Show("Delete " + customer.Name + "?",
        "Confirm Delete", MessageBoxButtons.YesNo,
        MessageBoxIcon.Question);
    if (result == DialogResult.Yes)
    {
        try
        {
            if (!CustomerDB.DeleteCustomer(customer))
            {
                MessageBox.Show("Another user has updated or deleted " +
                    "that customer.", "Database Error");
                this.GetCustomer(customer.CustomerID);
                if (customer != null)
                    this.DisplayCustomer();
                else
                    this.ClearControls();
            }
            else
                this.ClearControls();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message, ex.GetType().ToString());
        }
    }
}

private void btnExit_Click(object sender, EventArgs e)
{
    this.Close();
}
```

## 添加/修改客户窗体的代码

图 20-13 显示了添加/修改客户窗体的代码。此窗体首先声明了客户维护窗体也使用的两个公共字段。

首次加载窗体时，Load 事件处理程序首先调用 LoadStateComboBox 方法。该方法使用 StateDB 类的 GetStates 方法获取包含 State 对象的泛型列表。然后，它将窗体上的 State 组合框绑定到此列表。

如果正在添加新客户，则 Load 事件处理程序继续将窗体的 Text 属性设置为“添加客户”，并初始化 State 组合框，使未选择任何州。否则，它将窗体的 Text 属性设置为“修改客户”并调用 DisplayCustomerData 方法。该方法在窗体上显示客户的当前数据。之后，用户可以输入新客户的数据或修改现有客户的数据。

如果用户单击“接受”按钮，则该按钮的 Click 事件处理程序首先调用 IsValidData 方法。该方法为每个文本框调用 Validator 类的 IsPresent 方法，以确定其是否包含数据。它还为 State 组合框调用 IsPresent 方法，以确保已选择一个州。

如果数据有效，则事件处理程序继续检查是正在添加客户还是修改客户。如果正在添加客户，则将 customer 字段设置为新的 Customer 对象并调用 PutCustomerData 方法。该方法将 Customer 对象的属性设置为用户在窗体上输入的值。

接下来，事件处理程序执行 CustomerDB 类的 AddCustomer 方法，并将由此方法返回的新客户 ID 分配给 Customer 对象的 CustomerID 属性。然后，如果未发生 SQL Server 错误，则将窗体的 DialogResult 属性设置为 DialogResult.OK，这会导致窗体关闭并将控件返回到客户维护窗体。否则，将捕获异常并显示错误消息。

如果正在修改客户，则此事件处理程序首先创建一个新 Customer 对象并将其存储在 newCustomer 变量中。然后，它将该对象的 CustomerID 属性设置为当前 Customer 对象的 CustomerID 属性（因为客户 ID 不可更改），并调用 PutCustomerData 方法来设置其余属性。接下来，它调用 CustomerDB 类的 UpdateCustomer 方法，并将旧 Customer 对象和新 Customer 对象都传递给它。如果发生并发错误，则返回 false 值。在这种情况下，将显示错误消息，并将窗体的 DialogResult 属性设置为 DialogResult.Retry。否则，将新 Customer 对象分配给原始 Customer 对象，并将 DialogResult 属性设置为 DialogResult.OK。无论哪种情况，都会关闭窗体。

