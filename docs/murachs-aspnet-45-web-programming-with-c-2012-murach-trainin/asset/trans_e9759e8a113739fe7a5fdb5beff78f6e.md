

## 常见验证器属性和特性

| 属性 | 说明 |
|---|---|
| ControlToValidate | 要验证的控件的 ID。 |
| Display | 确定如何显示错误消息。Static 是默认值，并在页面布局中为消息分配空间。Dynamic 仅在发生错误时分配空间。None 仅在验证摘要控件中显示错误。 |
| Text | 在验证器中显示的消息。 |
| ErrorMessage | 验证失败时在验证摘要控件中显示的消息。如果未设置 Text 属性，此消息也会在验证器中显示。 |
| Enabled | 指示验证控件是否启用。 |
| EnableClientScript | 指示是否在客户端执行验证。 |
| SetFocusOnError | 指示如果控件无效，是否将焦点移动到该控件。 |
| ValidationGroup | 指示验证控件属于哪个组。 |

### 比较验证器的“行为”类别（属性窗口中）

![](img/5851b0288f4f8850a77a096ee3768af3_256_0.png)

### 说明

- 属性窗口中的“外观”类别提供 Display、ErrorMessage 和 Text 属性。
- “行为”类别提供使控件正常工作所需的属性。

## 如何提供非侵入式验证

在第 2 章中，您了解了非侵入式验证。使用时，客户端上的验证使用 jQuery，这是一个 JavaScript 库。使用 jQuery 的好处是，它减少了必须生成的 JavaScript 量，并利用 jQuery 功能（例如跨浏览器兼容性）。

尽管在启动新网站时默认启用非侵入式验证，但到目前为止您学习的所有应用程序都已将其关闭。但现在，图 7-3 显示了实现非侵入式验证的最简单方法。即，为其安装 NuGet 包。

使用本图中的过程安装 jQuery 验证的 NuGet 包后，您会发现解决方案资源管理器中添加了多个文件夹和文件。首先，一个 dll 文件已添加到 Bin 文件夹，其中包含 AspNet.ScriptManager.jQuery 程序集，该程序集会自动将 jQuery 库注册到 ScriptManager 为“jquery”。此注册告诉 ASP.NET 在哪里可以找到 jQuery 文件。

其次，添加了一个 Scripts 文件夹，其中包含三个 JavaScript 文件和一个 jQuery 的映射文件。第三，添加了一个 packages.config 文件。NuGet 基础结构使用此文件来跟踪已安装包的版本。

既然您知道了实现非侵入式验证的最简单方法，我们建议您为所有生产应用程序都这样做。但是，对于本书中的大多数应用程序，非侵入式验证已关闭，以便将解决方案资源管理器中的文件夹和文件数量保持在最低限度。

### “管理 NuGet 包”对话框

![](img/5851b0288f4f8850a77a096ee3768af3_258_0.png)

### 如何安装 jQuery 验证的 NuGet 包

- 右键单击项目，然后选择“管理 NuGet 包”。
- 在出现的对话框的左侧面板中，选择“联机”→“NuGet 官方包源”。接下来，使用右上角的框搜索 AspNet.ScriptManager.jQuery。然后，单击“安装”按钮。

### 安装 NuGet 包后的解决方案资源管理器

![](img/5851b0288f4f8850a77a096ee3768af3_258_1.png)

### 说明

- 从“空网站”模板启动新网站时，默认启用非侵入式验证。
- 提供非侵入式验证的最简单方法是为其安装 NuGet 包。这会将包含 jQuery 文件的 Scripts 文件夹添加到项目中，以及引用 jQuery 文件和管理验证的文件。

## 如何使用验证器

在接下来的主题中，您将学习在开发应用程序时如何使用验证器。

### 如何使用必填字段验证器

图 7-4 显示了如何使用必填字段验证器。此验证器检查用户是否在输入控件中输入了值。如果用户未输入值，则会显示验证器的错误消息。

本图中的三个示例说明了如何使用必填字段验证器。在第一个示例中，此验证器用于检查文本框中的必填项。为此，将其 ControlToValidate 属性设置为文本框的 ID 属性。然后，如果用户未在文本框中输入任何内容，则会显示 ErrorMessage 属性中的文本。

第二个和第三个示例显示了如何使用必填字段验证器的 InitialValue 属性来检查用户是否更改了控件的初始值。要使其正常工作，此属性必须设置为正在验证的字段的初始值。

在第二个示例中，此技术与文本框一起使用。在这里，文本框的初始值指示日期输入的格式。如果用户未更改此值，验证测试将失败。不过，这不如您期望的那样好用，因为用户必须在输入新值之前删除字段中的初始值，这不如在空文本框中输入值那么容易。

第三个示例将 InitialValue 属性与列表框一起使用。在这里，将 InitialValue 属性设置为 None，即列表中第一个项的值。这样，如果用户未选择另一项，验证测试将失败。您也可以将此技术用于下拉列表或单选按钮列表。

### 必填字段验证器的一个属性

| 属性 | 说明 |
|---|---|
| InitialValue | 被验证控件的初始值。如果未更改此值，验证将失败。默认值为空字符串。 |

### 检查必填项的验证器

```
<asp:TextBox ID="txtName" runat="server" />&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator1" runat="server"
ControlToValidate="txtName"
ErrorMessage="You must enter a name." >
</asp:RequiredFieldValidator>
```

### 检查初始值是否更改的验证器

```
<asp:TextBox ID="txtBirthDate" runat="server"></asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator2" runat="server"
ControlToValidate="txtBirthDate"
InitialValue="mm/dd/yyyy"
ErrorMessage="You must enter a birthdate.">
</asp:RequiredFieldValidator>
```

### 强制从列表框中选择选项的必填字段验证器

```
<asp:ListBox ID="lstCardType" runat="server">
<asp:ListItem Selected="True" Value="None">Select a credit card</asp:ListItem>
<asp:ListItem Value="Visa">Visa</asp:ListItem>
<asp:ListItem Value="MC">Master Card</asp:ListItem>
<asp:ListItem Value="AmEx">American Express</asp:ListItem>
</asp:ListBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator3" runat="server"
ControlToValidate="lstCardType"
InitialValue="None"
ErrorMessage="You must select a credit card type.">
</asp:RequiredFieldValidator>
```

### 说明

- 必填字段验证器检查用户是否在输入控件中输入了数据。它通常与文本框控件一起使用，但也可以与列表控件一起使用。
- 如果设置必填字段验证器的 InitialValue 属性，则应将正在验证的字段的起始值设置为相同的值。此技术可用于显示应用于输入的格式。

### 如何使用比较验证器

图 7-5 显示了如何使用比较验证器。此验证器允许您将输入控件中输入的值与常量值或另一个控件的值进行比较。您还可以使用比较验证器来确保值是特定数据类型。

要定义比较验证器，请使用本图中显示的四个属性。要将输入数据与常量值进行比较，请在 ValueToCompare 属性中指定该值。然后，设置 Operator 属性以指示要执行的比较类型，并将 Type 属性设置为要比较的数据类型。

第一个示例说明了此工作原理。在这里，对文本框中输入的值进行测试，以确保它是大于零的整数。然后，如果用户输入的值不是整数，或者用户输入的整数不大于零，将显示错误消息。

要仅测试数据类型，请将 Type 属性设置为要测试的数据类型，并将 Operator 属性设置为 DataTypeCheck。第二个示例说明了这一点。在这里，对文本框中输入的值进行测试，以确保它是整数。

第三个示例显示了如何将输入控件的值与另一个控件的值进行比较。为此，您设置 Operator 和 Type 属性，就像将输入值与常量进行比较时一样。但是，您不是设置 ValueToCompare 属性，而是将 ControlToCompare 属性设置为要比较其值的控件的 ID。此示例测试一个文本框中输入的日期是否在另一个文本框中输入的日期之后。

使用比较验证器时，您应该知道，如果用户未在控件中输入值，则该控件将通过其比较验证器的测试。因此，如果您想确保用户在控件中输入值，则必须将必填字段验证器与比较验证器一起使用。

您还应该意识到，如果将控件的值与另一个控件的值进行比较，如果用户未在另一个控件中输入值，或者另一个控件的值无法转换为正确的类型，则验证测试将通过。为避免该问题，您需要确保另一个控件也得到正确验证。

