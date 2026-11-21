

## 如何使用 MessageBox 类

虽然您可以使用前两个主题中学到的技术创建自定义对话框，但使用 MessageBox 类显示某些类型的对话框也很常见。例如，在第 7 章中，您学习了如何使用 MessageBox 类显示带有错误消息和确定按钮的简单对话框。现在，您将学习如何使用 MessageBox 类显示更复杂的对话框，并学习如何获取用户对这些对话框的响应。

### 如何显示对话框并获取用户响应

图 10-13 展示了如何显示对话框并获取用户的响应。要显示对话框，您使用此图顶部所示的 Show 方法。如您所见，您可以为此方法指定最多五个参数。第一个参数是您要显示的文本消息。虽然这是唯一必需的参数，但您通常也会编写第二个参数，它在对话框的标题栏中显示标题。

您可以使用第三个参数控制对话框中显示的按钮。您可以使用第四个参数控制对话框中显示的图标。您可以使用第五个参数控制用户按 Enter 键时激活的默认按钮。要指定这些参数，您使用此图中汇总的前三个枚举中的常量。

与 ShowDialog 方法类似，MessageBox 类的 Show 方法返回一个值，指示用户如何响应对话框。返回的值是 DialogResult 枚举的成员之一。这些成员表示对话框中可以显示的按钮，当用户单击按钮时，返回值会自动设置为相应的成员。

此图中的第一个示例展示了如何编写指定所有五个参数的 Show 方法。在这里，第三个参数指示对话框中应仅包含是和否按钮，第五个参数指示第二个按钮（在此例中为否）应为默认按钮。

第二个示例展示了如何使用 Show 方法返回的 DialogResult 值来确定用户在对话框中单击了哪个按钮。在这里，if 语句测试 Show 方法返回的 DialogResult 值是否等于 DialogResult.Yes。如果是，则表示用户单击了是按钮，if 语句中的代码将被执行。

### MessageBox 类 Show 方法的语法

```
MessageBox.Show(text[, caption[, buttons[, icon[, defaultButton]]]]);
```

### 与 MessageBox 类配合使用的枚举

| 枚举 | 成员 |
|---|---|
| MessageBoxButtons | OK, OKCancel, YesNo, YesNoCancel, AbortRetryIgnore |
| MessageBoxIcon | None, Information, Error, Warning, Exclamation, Question, Asterisk, Hand, Stop |
| MessageBoxDefaultButton | Button1, Button2, Button3 |
| DialogResult | OK, Cancel, Yes, No, Abort, Retry, Ignore |

### 显示对话框并获取用户响应的语句

```
DialogResult button =
MessageBox.Show(
"Are you sure you want to save this data?",
"Payment",
MessageBoxButtons.YesNo,
MessageBoxIcon.Question,
MessageBoxDefaultButton.Button2);
```

### 显示的对话框

![](img/71238040e6ebdb807ff663de9d2d2b61_338_0.png)

### 检查用户响应的语句

```
if (button == DialogResult.Yes)
{
    SaveData();
    isDataSaved = true;
}
```

### 说明

- 您可以使用 MessageBox 类的 Show 方法向用户显示消息并接受用户的响应。
- 您使用上面列出的前三个枚举来指定对话框中将出现的按钮和图标以及被视为默认值的按钮。
- 如果省略 buttons 参数，默认情况下显示 OK 按钮。如果省略 icon 参数，默认情况下不显示图标。如果省略默认按钮参数，则第一个按钮为默认按钮。
- Show 方法返回一个与 DialogResult 枚举的成员之一对应的 DialogResult 值。您可以使用此值来确定用户单击了哪个按钮。

## 如何使用 FormClosing 事件

图 10-14 展示了如何使用对话框取消窗体的 FormClosing 事件。当用户尝试关闭包含未保存数据的窗体时，常使用此技术。

首先，重要的是要了解，FormClosing 事件在用户尝试关闭窗体但窗体实际关闭之前执行。如果用户单击窗体上调用窗体 Close 方法的按钮，则会发生此事件。如果用户单击窗体右上角的关闭按钮，也会发生此事件。

此图展示了窗体 FormClosing 事件的事件处理程序。此事件处理程序接收两个参数。您可以使用名为 e 的第二个参数的 Cancel 属性来确定是否关闭窗体。默认情况下，此属性设置为 false，这意味着 FormClosing 事件不会被取消，窗体将被关闭。如果您不想关闭窗体，可以将此属性设置为 true 以取消 FormClosing 事件。

此处所示的事件处理程序首先检查名为 isDataSaved 的类变量，以确定窗体是否包含未保存的数据。如果不包含，则不执行其他处理并关闭窗体。但是，如果窗体包含未保存的数据，则会显示一个对话框，询问用户是否应保存数据。如您所见，此对话框包含是、否和取消按钮以及警告图标。由于此对话框的代码未指定默认按钮，因此第一个按钮为默认按钮。

显示对话框后，使用 if 语句检查用户的响应并执行相应操作。例如，如果用户单击取消按钮，则将 e 参数的 Cancel 属性设置为 true。这将取消 FormClosing 事件并将用户返回到窗体。如果用户单击是按钮，代码将检查窗体是否包含有效数据。如果包含，则调用 SaveData 方法保存数据并关闭窗体。如果不包含，则将名为 e 的参数的 Cancel 属性设置为 true 并取消 FormClosing 事件。另一方面，如果用户单击否按钮，则不执行任何代码。结果，窗体在不保存数据的情况下关闭。

### 取消关闭事件的对话框代码

```
private void frmCustomer_FormClosing(object sender, FormClosingEventArgs e)
{
    if (isDataSaved == false)
    {
        string message =
            "This form contains unsaved data.\n\n" +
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

### 以上述代码显示的对话框

![](img/71238040e6ebdb807ff663de9d2d2b61_340_0.png)

### 说明

- 窗体 FormClosing 事件的事件处理程序接收一个名为 e 的参数，该参数由 FormClosingEventArgs 类创建。此参数的 Cancel 属性允许您指定是否应取消事件。要取消事件，请将此属性设置为 true。

## Payment 应用程序

本章通过介绍包含两个窗体的项目的操作、属性设置和代码来结束，这两个窗体使用了本章中介绍的控件和编码技术。通过研究此应用程序的代码，您将更好地了解如何在自己的应用程序中使用这些控件和技术。

### 操作

图 10-15 展示了 Payment 应用程序的工作原理。首先，此应用程序显示 Customer 窗体。在此窗体上，用户必须从客户名称组合框中选择一个客户。然后，用户必须单击选择付款按钮以显示付款对话框并为所选客户指定付款信息。

在付款对话框中，用户可以选择为客户的信用卡收费，然后输入所需信息。或者，用户可以选择直接向客户开票。无论哪种情况，用户还可以指示所选方法是否应设置为默认计费方法。

要完成付款窗体，用户单击确定按钮。然后，控制权返回到 Customer 窗体，付款信息将显示在该窗体上。要保存付款信息，用户单击保存按钮。

