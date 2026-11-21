

## 用于处理命令字段的字段对话框

![](img/5cb033197cf93d63092d2de16fc45438_526_0.png)

## CommandField 元素的属性

| 属性 | 说明 |
|---|---|
| ButtonType | 指定命令字段中显示的按钮类型。有效选项为 Button、Link 或 Image。 |
| CausesValidation | 指定用户单击按钮时是否应执行验证。 |
| ValidationGroup | 指定 CausesValidation 为 True 时要验证的组的名称。 |

## 显示按钮并设置其显示文本或图像的属性

| 按钮 | 显示 | 文本 | 图像 |
|---|---|---|---|
| Cancel | ShowCancelButton | CancelText | CancelImage |
| Delete | ShowDeleteButton | DeleteText | DeleteImage |
| Edit | ShowEditButton | EditText | EditImage |
| Select | ShowSelectButton | SelectText | SelectImage |
| Update | n/a | UpdateText | UpdateImage |

## 定义两个命令字段的代码

```
<asp:CommandField ButtonType="Button" ShowEditButton="True" />
<asp:CommandField ButtonType="Button" ShowDeleteButton="True"
CausesValidation="False" />
```

## 描述

- 命令字段添加按钮，允许用户编辑、删除或选择数据。
- CommandField 元素还提供插入按钮，但 GridView 控件不直接支持插入操作。

## 如何使用 GridView 控件引发的事件

虽然 GridView 控件自动提供许多功能，但您仍需编写一些代码来处理数据验证、数据库异常和并发错误等问题。如图 14-11 所示，此代码大多以事件处理程序的形式存在，用于响应 GridView 控件引发的一个或多个事件。

如果查看本图表中的事件列表，您会发现其中几个事件成对出现：一个事件在执行操作前引发，另一个事件在操作完成后引发。例如，当用户单击 GridView 行中的 Delete 按钮时，会引发两个事件。RowDeleting 事件在行被删除前引发，RowDeleted 事件在行删除后引发。

处理操作前事件最常见的原因是提供数据验证。例如，当用户单击 Update 按钮时，可以处理 RowUpdating 事件以确保用户输入了正确的数据。如果不是，可以将 e 参数的 Cancel 属性设置为 True 以取消更新。

相比之下，操作后事件让您有机会确保数据库操作已成功完成。在大多数应用程序中，应测试两个条件。首先，应通过检查 e 参数的 Exception 属性来检查是否有数据库异常。如果该属性引用有效对象，则表示发生了异常，您可以使用适当的错误消息通知用户。

其次，如果使用乐观并发，应检查是否发生了并发冲突。为此，可以检查 e 参数的 AffectedRows 属性。如果该属性为零，表示没有行被更改，则很可能发生了并发错误，您可以使用适当的错误消息通知用户。

使用乐观并发时，请记住，Update 或 Delete 语句中的 Where 子句尝试查找具有与最初检索行时相同值的行。如果找不到该行，则表示另一用户已更新其中一个列或删除了该行，因此更新或删除操作永远不会执行，没有行受到影响。

尝试更新行时，最常见的异常之一是由尝试将 null 值存储在不允许 null 值的数据库列中引起的。当用户未在要更新的某个列中输入值时，会发生这种情况。在这种情况下，可以显示适当的错误消息，并将 e 参数的 ExceptionHandled 属性设置为 True 以禁止对异常的进一步处理。还可以将 KeepInEditMode 属性设置为 True 以使 GridView 控件保持在编辑模式。本图中的事件处理程序对此进行了说明。

您可能使用的另一个事件是 RowDataBound 事件，当行绑定到 GridView 控件时发生。此事件通常用于根据单元格的值设置行中单元格的格式。例如，如果单元格的值小于零，则可以为其分配不同的背景颜色。为此，可以使用传递给事件处理程序的 e 参数的 Row 属性来获取当前行。然后，可以使用带索引的 Cell 属性获取行中的单元格。最后，可以根据需要设置单元格的属性。

## GridView 控件引发的事件

| 事件 | 引发时机 |
|---|---|
| RowCancelingEdit | 单击编辑模式下行的 Cancel 按钮时。 |
| RowDataBound | 行的数据绑定完成时。 |
| RowDeleted | 行已被删除时。 |
| RowDeleting | 行即将被删除时。 |
| RowEditing | 行即将被编辑时。 |
| RowUpdated | 行已被更新时。 |
| RowUpdating | 行即将被更新时。 |
| SelectedIndexChanged | 行已被选中时。 |
| SelectedIndexChanging | 行即将被选中时。 |

## RowUpdated 事件的事件处理程序

```
protected void GridView1_RowUpdated(object sender,
GridViewUpdatedEventArgs e)
{
    if (e.Exception != null)
    {
        lblError.Text = "A database error has occurred. " +
        "Message: " + e.Exception.Message;
        e.ExceptionHandled = true;
        e.KeepInEditMode = true;
    }
    else if (e.AffectedRows == 0)
    {
        lblError.Text = "Another user may have updated that category. " +
        "Please try again.";
    }
}
```

## 描述

- GridView 控件在更新数据时会引发各种可处理的事件。
- RowUpdating 和 RowDeleting 事件常用于数据验证。可以通过将 e 参数的 Cancel 属性设置为 True 来取消更新或删除操作。
- 可以处理 RowUpdated 和 RowDeleted 事件以确保行已成功更新或删除。
- 要确定是否发生了 SQL 异常，请检查 e 参数的 Exception 属性。如果发生了异常，最可能的原因是某个不接受 null 值的列的值为 null。要禁止异常，可以将 ExceptionHandled 属性设置为 True。要使控件保持在编辑模式，可以将 KeepInEditMode 属性设置为 True。
- 要确定更新或删除了多少行，请检查 e 参数的 AffectedRows 属性。如果该属性为零且未抛出异常，最可能的原因是并发错误。

## 如何在 GridView 控件中插入行

您可能已经注意到，虽然 GridView 控件允许您更新和删除行，但它没有提供插入新行的功能。不过，当您将 GridView 控件与 FormView 或 DetailsView 控件配合使用时，可以使用最少的代码提供插入操作。您将在第 15 章中学习如何执行此操作。另一种替代方案是创建一个页面，使用图 14-12 中描述的技术向 GridView 控件插入数据。

要提供插入功能，必须首先创建一组输入控件（例如文本框），用户可在其中输入要插入行的数据。接下来，必须提供一个用户可单击以启动插入的按钮。然后，在此按钮的 Click 事件处理程序中，可以将插入参数值设置为用户输入的值，并调用数据源的 Insert 方法来添加新行。

本图中的代码对此进行了说明。在此，如果插入成功，则清除文本框的内容。但如果抛出异常，则会显示错误消息。该消息指示已发生异常，并使用 Exception 对象的 Message 属性显示存储在 Exception 对象中的消息。

请注意，在此示例中，Click 事件处理程序首先检查 IsValid 属性，以确保输入控件的验证控件执行的验证成功。另请注意，Categories 表中的每个列都会生成一个参数。但是，如果表包含标识列，则不会为该列生成参数。这很合理，因为在插入行时，此列的值由数据库设置。

