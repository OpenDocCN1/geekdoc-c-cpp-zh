
## 取消 Closing 事件的对话框代码

```
private void frmCustomer_FormClosing(object sender, FormClosingEventArgs e)
{
    if (isDataSaved == false)
    {
        string message =
            "This contains unsaved data.\\n\\n" +
            "Do you want to save it?";

        DialogResult button =
            MessageBox.Show(message, "Customer",
            MessageBoxButtons.YesNoCancel,
            MessageBoxIcon.Warning);

        if (button == DialogResult.Yes)
        {
            if (IsValidData())
                this.SaveData();
            else
                e.Cancel = true;
        }
        if (button == DialogResult.Cancel)
        {
            e.Cancel = true;
        }
    }
}
```

### 上述代码显示的对话框

![](img/02fb839fef7d0d6dbcc9389ed7c298da_326_0.png)

### 描述

- 窗体 FormClosing 事件的事件处理程序接收一个名为 e 的参数，该参数由 FormClosingEventArgs 类创建。该参数的 Cancel 属性允许您指定是否应取消该事件。要取消该事件，请将此属性设置为 true。

## Payment 应用程序

本章通过介绍一个包含两个窗体的项目的操作、属性设置和代码来结束，这两个窗体使用了本章介绍的控件和编码技术。通过研究此应用程序的代码，您将更好地了解如何在自己的应用程序中使用这些控件和技术。

### 操作

图 10-15 显示了 Payment 应用程序的工作方式。首先，此应用程序显示 Customer 窗体。在此窗体上，用户必须从 Customer Name 组合框中选择一个客户。然后，用户必须单击 Select Payment 按钮以显示 Payment 对话框并为所选客户指定付款信息。

在 Payment 对话框中，用户可以选择为客户的信用卡收费，然后输入所需信息。或者，用户可以选择直接向客户开票。在任何一种情况下，用户还可以指示所选方法是否应设置为默认计费方法。

要完成 Payment 窗体，用户单击 OK 按钮。然后，控件返回到 Customer 窗体，付款信息将显示在该窗体上。要保存付款信息，用户单击 Save 按钮。

### Customer 窗体

![](img/02fb839fef7d0d6dbcc9389ed7c298da_328_0.png)

### Payment 对话框的两个版本

![](img/02fb839fef7d0d6dbcc9389ed7c298da_328_1.png)

### 描述

- Customer 窗体中的 Customer Name 组合框允许用户选择客户。
- Customer 窗体中的 Select Payment 按钮显示 Payment 对话框，该对话框允许用户为客户指定付款信息。
- 如果选择了 Credit Card 选项，用户必须选择信用卡类型，输入卡号，并选择到期月份和年份。
- 如果选择了 Bill Customer 选项，Credit Card Type、Card Number 和 Expiration Date 控件将被禁用。
- 用户还可以指示所选计费方法是否为默认方法。
- 当用户单击 Payment 窗体上的 OK 按钮时，控件返回到 Customer 窗体，付款信息将显示在 Payment Method 标签中。

### 注意

- 此应用程序不会实际保存用户输入的数据。但是，在生产应用程序中，数据将保存到数据库或文件中。

### 属性设置

图 10-16 介绍了 Customer 和 Payment 窗体及其控件的属性设置。在 Customer 窗体中，显示付款信息的标签的 AutoSize 属性已设置为 false。这允许您使用窗体设计器调整标签大小。此外，组合框的 DropDownStyle 属性已设置为 DropDownList，因此用户必须从列表中选择一项。

在 Payment 窗体中，属性已设置为使窗体看起来和表现得像对话框。此外，窗体的 CancelButton 属性已设置为 Cancel 按钮，这会导致该按钮的 DialogResult 属性设置为 Cancel。最后，与 Customer 窗体上的组合框一样，此窗体上组合框的 DropDownStyle 属性已设置为 DropDownList，因此用户必须从列表中选择一项。

### Customer 窗体的代码

图 10-17 介绍了 Customer 窗体的代码。在 Visual Studio 为窗体生成的代码之后，声明了一个名为 isDataSaved 的布尔变量并将其设置为 true。该变量指示窗体中当前显示的数据是否已保存。每当 Customer Name 组合框或 Payment 标签中的数据更改时，它都会设置为 false。为此，组合框的 SelectedIndexChanged 事件和标签的 TextChanged 事件均已连接到 DataChanged 方法。

加载 Customer 窗体时，Load 事件的事件处理程序会将两个名称添加到 Customer Name 组合框中。当然，在生产应用程序中，组合框将包含更多名称，并且它们将从文件或数据库加载。但是，为了本章的目的，两个名称就足够了。

当用户单击 Select Payment 按钮时，该按钮的 Click 事件处理程序会将 Payment 窗体显示为对话框。然后，如果用户在该对话框中单击 OK 按钮，付款数据将显示在 Customer 窗体的 Payment Method 标签中。如您所见，此数据存储在 Payment 窗体的 Tag 属性中。

如果用户单击 Save 按钮，该按钮的 Click 事件处理程序会调用本清单第 2 页中显示的 IsValidData 方法。该方法检查用户是否已选择客户并输入了付款。如果是，Save 按钮的 Click 事件的事件处理程序会调用 SaveData 方法。该方法将 Customer Name 组合框的 SelectedIndex 属性设置为 –1，以便不选择任何客户，并清除 Payment Method 标签。然后，它将 isDataSaved 变量设置为 true，并将焦点移动到组合框。在生产应用程序中，此数据将保存到文件或数据库中。

当用户尝试关闭 Customer 窗体时，将执行最后一个方法。这是您在图 10-14 中看到的相同方法，因此您不应该在理解其工作原理时遇到任何困难。

### Customer 窗体的属性设置

| 默认名称 | 属性 | 设置 |
| :--- | :--- | :--- |
| Form1 | Name | frmCustomer |
| | Text | Customer |
| | CancelButton | btnExit |
| comboBox1 | Name | cboNames |
| | DropDownStyle | DropDownList |
| label3 | Name | lblPayment |
| | BorderStyle | Fixed3D |
| | AutoSize | False |
| | Text | "" |
| button1 | Name | btnSave |
| button2 | Name | btnExit |
| button3 | Name | btnSelectPayment |

### Payment 窗体的属性设置

| 默认名称 | 属性 | 设置 |
| :--- | :--- | :--- |
| Form2 | Name | frmPayment |
| | Text | Payment |
| | AcceptButton | btnOK |
| | CancelButton | btnCancel |
| | ControlBox | False |
| | MaximizeBox | False |
| | FormBorderStyle | FixedDialog |
| groupBox1 | Text | 计费 |
| radioButton1 | Name | rdoCreditCard |
| | Checked | True |
| radioButton2 | Name | rdoBillCustomer |
| listBox1 | Name | lstCreditCardType |
| textBox1 | Name | txtCardNumber |
| comboBox1 | Name | cboExpirationMonth |
| | DropDownStyle | DropDownList |
| comboBox2 | Name | cboExpirationYear |
| | DropDownStyle | DropDownList |
| checkBox1 | Name | chkDefault |
| | Checked | True |
| button1 | Name | btnOK |
| button2 | Name | btnCancel |
| | DialogResult | Cancel |

### 描述

除了上面显示的属性外，您还需要设置文本和对齐属性，以便窗体看起来像图 10-15 中所示的窗体。

图 10-16 Customer 和 Payment 窗体的属性设置
