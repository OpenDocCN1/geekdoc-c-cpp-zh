

## ServerValidateEventArgs 类的属性

| 属性 | 说明 |
|---|---|
| Value | 要验证的文本字符串。 |
| IsValid | 一个布尔属性，如果值通过验证测试则将其设置为 True，如果失败则设置为 False。 |

## 文本框和自定义验证器的 aspx 代码

```asp
<asp:TextBox ID="txtPrime" runat="server"></asp:TextBox>
<asp:CustomValidator ID="cuvPrime" runat="server" CssClass="text-danger"
ControlToValidate="txtPrime" ValidateEmptyText="true"
ErrorMessage="Number must be a prime number."
OnServerValidate="cuvPrime_ServerValidate"
ClientValidationFunction="cuvPrime_ClientValidate">
</asp:CustomValidator>
```

## 自定义验证的 C# 代码

```csharp
protected void cuvPrime_ServerValidate(object source,
ServerValidateEventArgs args)
{
    args.IsValid = IsPrimeNumber(args.Value);
}
private bool IsPrimeNumber(string value) { ... }
```

## 可选客户端验证的 JavaScript 代码

```javascript
<script>
function cuvPrime_ClientValidate(source, args) {
    args.IsValid = isPrimeNumber(args.Value);
}
function isPrimeNumber(value) { ... }
</script>
```

## 描述

- 你可以使用 *自定义验证器* 来验证你指定的测试的输入数据。
- 你在验证器的 ServerValidate 事件的事件处理程序中编写自定义验证器的验证测试。每当在服务器上执行验证时，都会引发此事件。
- 若要启动 ServerValidate 事件的事件处理程序，可以在设计器中双击自定义验证器控件。然后，你可以使用传递给此事件处理程序的 args 参数的属性来测试输入数据（args.Value）并指示数据是否通过了验证测试（args.IsValid）。
- 如果将 args 参数的 IsValid 属性设置为 False，则浏览器中将显示你为自定义验证器指定的错误消息。
- 你还可以通过编写自定义 JavaScript 函数并在 ClientValidationFunction 属性中标识它来添加可选的客户端验证。此函数还会测试 args.Value 参数中的数据，并将结果设置在 args.IsValid 参数中。
- 自定义验证器提供了一个 ValidateEmptyText 属性，如果你希望即使用户没有输入值也要运行验证测试，可以将其设置为 True。

## 验证技术

现在你已经熟悉验证器，准备学习如何使用验证摘要控件和验证组。

## 如何使用验证摘要控件

验证摘要控件让你汇总页面上的所有错误。摘要可以是简单的消息，例如“页面上有错误”，也可以是包含每个错误信息的更详细的消息。摘要可以直接显示在页面上，也可以显示在单独的消息框中。

图 7-10 显示了如何使用验证摘要控件。使用此控件唯一棘手的部分是知道如何编码验证器的 Text 和 ErrorMessage 属性。例如，要在验证器和验证摘要控件中显示相同的消息，请将 ErrorMessage 属性设置为该消息。

要显示不同的消息，请将 ErrorMessage 属性设置为你希望在摘要控件中显示的消息，并将 Text 属性设置为你希望在验证器中显示的消息。本图中的示例对此进行了说明。在这里，验证控件中每个字段的消息指定字段名称，而验证器中的消息描述错误。请注意，在这种情况下，验证器中的消息被编码为控件的内容，而不是在 Text 属性中。

如果你不想在摘要控件中显示单个错误消息，只需将控件的 HeaderText 属性设置为你想要显示的通用消息。然后，将每个验证器的 ErrorMessage 属性留空。否则，你可以将 HeaderText 属性设置为类似本图中的值，或者将其保留为默认值，以便不显示标题。最后，如果你想在验证摘要控件中显示错误消息，但在验证器中不显示，可以将验证器的 Display 属性设置为 None。

默认情况下，验证摘要控件显示的错误消息将按本图所示的项目符号列表格式化。但是，你可以通过设置 DisplayMode 属性以列表或段落形式显示错误。你还可以通过将 ShowMessageBox 属性设置为 True 并将 ShowSummary 属性设置为 False，在消息框中而不是在网页上显示错误消息。

如果为摘要控件使用默认的项目符号列表，则错误消息将位于 ul 元素内的 li 元素中。正因为如此，你可以使用 CSS 来格式化这些元素。这就是本图中摘要控件的工作原理。

但是，如果你选择不同的显示模式，则可能很难找出为摘要控件生成了哪些 HTML 元素。这是因为这些元素是在客户端检测到错误时由 JavaScript 或 jQuery 生成的，这意味着你无法通过查看页面的源代码来找出这些元素是什么。在这种情况下，你可能希望使用控件的一些外观属性进行格式化，例如 BorderColor、BorderStyle 和 BorderWidth 属性。

## 验证摘要控件的属性

| 属性 | 说明 |
|---|---|
| DisplayMode | 指定验证器的错误消息的显示方式。选项为 BulletList（默认值）、List 和 SingleParagraph。 |
| HeaderText | 在错误消息列表之前显示的文本。 |
| ShowSummary | 一个布尔值，用于确定是否在网页上显示验证摘要。默认值为 True。 |
| ShowMessageBox | 一个布尔值，用于确定是否在消息框中显示验证摘要。默认值为 False。 |

## 验证摘要控件和两个验证器的 aspx 代码

```asp
<asp:ValidationSummary ID="ValidationSummary1" runat="server"
CssClass="summary text-danger"
HeaderText="Please correct these entries:" />
<h3>Contact information</h3>
<label for="txtEmail1">Email address: </label>
<asp:TextBox ID="txtEmail1" runat="server"></asp:TextBox>
<asp:RequiredFieldValidator ID="rfvEmail1" runat="server"
ControlToValidate="txtEmail1" CssClass="text-danger"
Display="Dynamic" ErrorMessage="Email address">Email is required
</asp:RequiredFieldValidator><br />
<label for="txtEmail2">Email Re-entry: </label>
<asp:TextBox ID="txtEmail2" runat="server"></asp:TextBox>
<asp:CompareValidator ID="cvEmail2" runat="server"
ControlToValidate="txtEmail2" CssClass="text-danger"
ControlToCompare="txtEmail1" Display="Dynamic"
ErrorMessage="Email re-entry">Must match first email
</asp:CompareValidator>
```

## 错误消息在网页上的显示方式

![](img/5cb033197cf93d63092d2de16fc45438_286_0.png)

## 描述

- 验证摘要控件显示页面验证器生成的错误消息摘要。这些消息可以在表单或消息框中显示。
- 摘要控件中的错误消息来自页面验证器的 ErrorMessage 属性。如果你想在验证器中显示不同的消息，请设置验证器的 Text 属性，或将文本编码为控件的内容。
- 如果你想在验证摘要中显示消息，但在验证器中不显示，可以将验证器的 Display 属性设置为 None。

## 如何使用验证组

ASP.NET 的验证组功能让你对验证控件进行分组，并指定在页面回发时应验证哪个组。图 7-11 提供了一个简单示例，展示了如何使用这些组。

为了说明，本图中的网页提供了选择西海岸或东海岸城市的功能。如果用户从西海岸下拉列表中选择城市，并单击该控件下方的“提交”按钮，则只应执行该下拉列表的验证器。同样，如果用户从东海岸下拉列表中选择城市，并单击该控件下方的“提交”按钮，则只应执行该下拉列表的验证器。要实现这种验证，可以为每个下拉列表和按钮使用不同的验证组。

本图中的第一个示例显示了西海岸下拉列表及其分配给名为 West 的验证组的验证器。然后，第二个示例显示了一个提交页面的按钮。在这里，该按钮将 West 指定为其验证组。因此，当用户回发表单时，只会验证西海岸下拉列表。要使此功能正常工作，按钮的 CausesValidation 属性必须设置为 True，但这是按钮的默认值。

第三个示例展示了如何在 C# 代码中根据单击哪个“提交”按钮来调用用于验证第二个下拉列表的 West 验证器或 East 验证器。要实现此功能，每个按钮都包含一个 CommandName 属性。然后，当发生 OnCommand 事件时，C# 代码会检查该属性的值以查看单击了哪个按钮，并以验证组的名称作为参数执行 Page 类的 Validate 方法。这会导致组中每个验证器的 Validate 方法被执行。在这种情况下，这是一个单一验证器，但可以将一个或多个控件的其他验证器分配给同一组。

如果你使用验证组，应该知道，任何没有 ValidationGroup 属性的验证控件都被视为默认组的一部分。此组中的验证器仅在使用导致验证但未指定验证组的按钮或其他控件回发页面时，或在未指定验证组的情况下调用 Page.Validate 方法时才会执行。由于这可能使验证组难以使用，因此它们的应用有限。

