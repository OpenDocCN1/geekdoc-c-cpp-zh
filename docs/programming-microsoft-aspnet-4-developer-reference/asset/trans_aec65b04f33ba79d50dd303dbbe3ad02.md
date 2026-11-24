

ASP.NET 对象模型。例如，以下代码展示了如何在服务器上检查复选框的状态：

```
void ServerValidation (object source, ServerValidateEventArgs e) {
 e.IsValid = (CheckBox1.Checked == true);
}
```

CustomValidator 控件是您用来验证未标记 [ValidationProperty] 特性的控件的唯一选项——例如，日历和复选框控件。同样，它也是您用来验证多个值和/或通过某种关系链接的多个控件的唯一选项。最后，CustomValidator 也是通过 AJAX 构建远程验证的起点。实现这一点的最简单方法就是使用一些 JavaScript，从绑定的客户端验证器中调用服务器方法。jQuery 库非常适合这项工作。

## RegularExpressionValidator 控件

正则表达式是确保用户输入形成可预测且众所周知的字符序列的有效方法。例如，使用正则表达式可以验证邮政编码、社会安全号码、电子邮件地址、电话号码等的格式。使用 RegularExpressionValidator 控件时，您将 ValidationExpression 属性设置为正则表达式，该表达式将用于验证输入。

```
<asp:RegularExpressionValidator runat="server" id="emailValidator"
 ControlToValidate="email"
 ValidationExpression="[a-zA-Z_0-9.-]+@[a-zA-Z_0-9.-]+\.\w+"
 ErrorMessage="Must be a valid email address." />
```

刚才所示的正则表达式规定，有效的电子邮件地址由两个非零的字母、数字、短划线和点序列组成，中间用 @ 符号分隔，后跟一个点 (.) 和一个字母字符串。（这可能不是电子邮件地址的完美正则表达式，但它确实涵盖了大多数电子邮件地址格式。）

注意：客户端上的正则表达式验证语法与服务器上略有不同。RegularExpressionValidator 控件在客户端使用 JavaScript 正则表达式，在服务器上使用 .NET Framework Regex 对象。请注意，JavaScript 正则表达式语法是 Regex 模型的子集。尽可能使用 JavaScript 支持的正则表达式语法，以便客户端和服务器获得相同的结果。

## RangeValidator 控件

RangeValidator 控件可让您验证给定值是否落在指定范围内。检查中涉及的值的类型是动态指定的，从包括字符串、数字和日期在内的简短列表中选择。以下代码展示了如何使用范围验证器控件：

```
<asp:RangeValidator runat="server" id="hiredDateValidator"
ControlToValidate="hired"
MinimumValue="2000-1-4"
MaximumValue="9999-12-31"
Type="Date"
ErrorMessage="Must be a date after <b>Jan 1, 1999</b>." />
```

关键属性是 MinimumValue 和 MaximumValue，它们共同明确表示区间的下边界和上边界。请注意，如果分配给 MinimumValue 或 MaximumValue 的字符串无法根据 Type 属性的值转换为数字或日期，则会引发异常。

如果类型设置为 Date，但应用程序未设置特定的区域性，则应使用区域性中立格式（例如 yyyy-MM-dd）指定日期。如果不这样做，这些值很可能无法被正确解释。

> 注意 RangeValidator 控件通过检查固定区间内的值，扩展了更基本的 CompareValidator 控件的功能。鉴于此，如果省略了 MinimumValue 或 MaximumValue，RangeValidator 控件可能会引发异常。是否引发异常取决于所选类型及其解释空字符串的固有能力。例如，Date 类型上的空字符串会导致异常。如果要在无界区间（无论是下界无界还是上界无界）上操作，可以使用 CompareValidator 控件上的 GreaterThan（或 LessThan）运算符，或者简单地使用几乎无限的值，例如 9999-12-31。

## RequiredFieldValidator 控件

要捕获用户在输入表单中跳过必填字段的情况，请使用 RequiredFieldValidator 控件显示适当的错误消息：

```
<asp:RequiredFieldValidator runat="server" id="nameValidator"
ControlToValidate="lname"
ErrorMessage="Last name is mandatory" />
```

只要您使用的是高级浏览器，并且每个验证器都启用了客户端脚本（这是默认设置），无效输入就会显示错误消息，而无需执行回发。

> 重要 仅通过 Tab 键在控件之间切换并不是引发错误的条件；只有在您输入空格或页面回发时字段为空白时，验证器才会介入。

如何确定某个字段是否真正为空？在许多情况下，空字符串就足够了，但这并非一条硬性规则。InitialValue 属性指定输入控件的初始值。仅当控件在失去焦点时的值等于 InitialValue 时，验证才会失败。默认情况下，InitialValue 初始化为空字符串。

## 特殊功能

在 Web 表单上放置验证控件的主要原因是捕获用户输入中的错误和不一致之处。但是，您如何显示错误消息？您是否对客户端验证感兴趣，如果感兴趣，又该如何设置？最后，如果您希望在单击给定按钮时仅验证一部分控件，该怎么办？验证控件的一些特殊功能为所有这些问题提供了有效的答案。

## 服务器端验证

验证控件是服务器端控件；随后，它们在服务器上启动并给出响应。所有回发控件（例如，按钮、自动回发控件和注册为回发控件的控件）在执行其回发操作之前都会验证页面的状态。例如，Button 控件的处理方式如下。Web 窗体页面生命周期最终会调用 RaisePostBackEvent 方法，以强制单击的提交按钮执行其单击处理程序：

```
// Code excerpted from the source code of the System.Web.UI.WebControls.Button
protected virtual void RaisePostBackEvent(string eventArgument) {
    base.ValidateEvent(this.UniqueID, eventArgument);
    if (this.CausesValidation) {
        this.Page.Validate(this.ValidationGroup);
    }
    this.OnClick(EventArgs.Empty);
    this.OnCommand(new CommandEventArgs(this.CommandName, this.CommandArgument));
}
```

Page 类上的 Validate 方法只是遍历指定验证组中注册的验证器并返回响应。该响应只需更新验证控件（包括验证摘要）的状态即可。然后，此响应将合并到页面响应中并输出给用户。

如果您只需要知道页面状态是否有效，请调用 IsValid 布尔属性。请注意，在验证发生之前不能调用 Page.IsValid。应始终在调用 Page.Validate 之后查询它——无论是您自己编码的显式调用，还是回发控件在其事件处理程序中执行的隐式调用。请注意，如前面的代码片段所示，如果回发控件的 CausesValidation 属性设置为 false，则它们不会执行任何验证。

> 注意 Page 类上的 Validate 方法在回发阶段始终会被调用，无论回发控件的功能如何——提交按钮的回发机制与链接按钮或自动回发控件不同。一般来说，您在代码隐藏类中更可能需要调用 IsValid 而不是 Validate。事实上，在验证发生后，您可能需要在执行其他操作之前检查验证是否成功。

## 显示错误信息

ErrorMessage 属性决定每个验证控件在发生错误时将显示的静态消息。您需要知道，如果同时设置了 Text 属性，它将优先于 ErrorMessage。Text 旨在显示在验证控件所在位置的内联位置；ErrorMessage 旨在显示在验证摘要中。（关于使用 Text 和 ErrorMessage 的策略将在下一节“ValidationSummary 控件”中进一步讨论。）由于所有验证控件都是标签，因此显示任何消息都不需要其他支持或辅助控件。消息将显示在验证控件的正文中，随后显示在验证控件实际放置的任何位置。错误消息以 HTML 形式显示，因此可以包含任何 HTML 格式属性。

以客户端模式工作的验证器可以静态或动态地为消息创建 <span> 标签。您可以通过使用验证器的 Display 属性来控制此设置。当显示模式设置为 Static（默认值）时，<span> 元素将获得以下样式：

```
style="visibility:hidden;"
```

当 CSS visibility 样式属性设置为 Hidden 时，会导致浏览器不显示该元素但为其保留空间。如果 Display 属性包含 Dynamic，则样式字符串将更改为以下内容：

```
style="display:none;"
```

当 CSS display 属性设置为 none 时，它只是隐藏该元素，只有在显示时才会在页面上占用空间。当有多个验证器关联到同一个输入控件时，Display 属性的值变得至关重要。（参见图 9-4。）

