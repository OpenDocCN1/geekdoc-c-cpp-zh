

## 定义客户端支付应用程序主入口点的代码

```
// CustomerPayment.cpp : main project file.

#include "stdafx.h"
#include "frmPayment.h"
#include "frmCustomer.h"

using namespace CustomerPayment;

[STAThreadAttribute]
int main(array<System::String ^> ^args)
{
    // Enabling Windows XP visual effects before any controls are created
    Application::EnableVisualStyles();
    Application::SetCompatibleTextRenderingDefault(false);

    // Create the main window and run it
    Application::Run(gcnew frmCustomer());
    return 0;
}
```

## 描述

- 创建 Windows 应用程序时，Visual Studio 会自动生成定义应用程序主入口点的 main 方法。main 方法使用 Application 类的 Run 方法显示应用程序的第一个窗体。此方法存储在为应用程序生成的 cpp 文件中。
- 要使此功能正常工作，cpp 文件必须包含要显示的窗体的 #include 指令。生成 cpp 文件时，默认会包含此指令。

## 如何将窗体显示为对话框

设计包含两个或多个窗体的应用程序时，通常需要将窗体显示为对话框。以对话框形式显示的窗体也可称为 *模态窗体*。例如，在图 10-11 中，你可以看到以对话框形式显示的 Payment 窗体。当用户单击 Customer 窗体中的 Select Payment 按钮时，会显示此窗体，Customer 窗体也在此处显示。

创建将以对话框形式显示的窗体时，通常会像本图所示那样设置窗体属性。这些属性设置可防止用户更改窗体大小，或通过除窗体上提供的控件以外的方式关闭窗体。虽然将 ControlBox 属性设置为 False 会从窗体中删除 Maximize 按钮，但用户仍可通过双击标题栏最大化窗体。因此，还应将 MaximizeBox 属性设置为 False。

如果要在对话框的标题栏中包含标准 Close 按钮，也可以这样做。只需将 ControlBox 属性保留为默认设置 True，并将 MaximizeBox 和 MinimizeBox 属性设置为 False。然后，标题栏将如图 10-14 中对话框所示。

要将窗体显示为对话框，请使用 gcnew 关键字创建窗体的新实例。然后，调用窗体对象的 ShowDialog 方法。使用此方法显示窗体时，用户必须响应对话框，随后 ShowDialog 方法之后的代码才能执行。此代码通常会测试用户响应以确定下一步操作。你将在下一个图中了解有关从对话框获取响应的更多信息。

除了模态窗体，应用程序还可以包含 *非模态窗体*。使用非模态窗体时，用户通常可以根据需要在窗体之间来回切换。在大多数情况下，这会为用户提供更广泛的可能操作，这意味着程序必须包含为所有这些操作提供代码。虽然这种类型的窗体适用于某些应用程序，但可能会使应用程序更难以开发。这就是为什么通常使用对话框来控制应用程序流程并限制可能的用户操作。

## 显示为对话框的 Payment 窗体

![](img/d01353d46586237b3644ce924377c2d1_304_0.png)

## 创建自定义对话框的属性

| 属性 | 说明 |
| :--- | :--- |
| FormBorderStyle | 通常设置为 FixedDialog，以防止用户通过拖动边框调整窗体大小。 |
| ControlBox | 通常设置为 False，以便控件框以及 Maximize、Minimize 和 Close 按钮不会出现在窗体的标题栏中。 |
| MaximizeBox | 通常设置为 False，以防止用户通过双击标题栏最大化窗体。 |
| MinimizeBox | 如果 ControlBox 属性设置为 True，可以将其设置为 False 以防止显示 Minimize 按钮。 |

## 创建并显示自定义对话框的代码

```
Form paymentForm = gcnew frmPayment();
paymentForm->ShowDialog();
// execution continues here after the user responds to the dialog box
```

## 描述

- 如果将窗体显示为对话框，用户必须先响应该窗体，然后才能继续使用任何其他窗体。此类窗体有时称为自定义对话框或 *模态窗体*。
- 使用窗体对象的 ShowDialog 方法将窗体显示为对话框。用户响应对话框后，执行将继续执行 ShowDialog 方法之后的语句。

图 10-11 如何将窗体显示为对话框

## 如何在窗体和自定义对话框之间传递数据

图 10-12 显示如何在窗体之间传递数据。特别是，它显示如何从显示自定义对话框的窗体获取用户对该对话框的响应，并显示如何使用对话框的 Tag 属性使数据可供显示该对话框的窗体使用。

将窗体显示为对话框时，ShowDialog 方法将返回一个值，该值指示用户如何响应对话框。此结果由窗体的 DialogResult 属性的值确定，该值可以设置为此图中显示的 DialogResult 枚举的任何成员。例如，此处显示的第一条语句将 DialogResult 属性设置为 Windows::Forms::DialogResult::OK。一旦设置此属性，控件将返回到主窗体。

设置对话框结果的另一种方法是设置对话框中按钮的 DialogResult 属性。然后，当用户单击该按钮时，窗体的 DialogResult 属性将设置为按钮的 DialogResult 属性。例如，如果将图 10-11 中所示 Payment 窗体的 Cancel 按钮的 DialogResult 属性设置为 Cancel，则当用户单击该按钮并关闭对话框时，将返回该值。在这种情况下，除非需要进行其他处理，否则该按钮的 Click 事件不需要代码。

还可以通过设置窗体的 CancelButton 属性将按钮的 DialogResult 属性设置为 Cancel。然后，当用户单击该按钮时，将返回 DialogResult 枚举的 Cancel 成员。同样，除非需要进行其他处理，否则该按钮的 Click 事件不需要代码。

设置 DialogResult 属性并将控件返回到显示对话框的窗体后，该窗体可以使用 DialogResult 枚举来确定用户如何响应。要了解此过程的工作原理，请查看此图中的第三个示例。此处，第一条语句创建 Payment 窗体的实例。然后，第二条语句使用 ShowDialog 方法显示该窗体，并将该方法的结果存储在名为 selectedButton 的 DialogResult 变量中。接下来，使用 if 语句测试结果是否等于 Windows::Forms::DialogResult::OK。

在对话框和另一个窗体之间传递数据的另一种方法是使用对话框的 Tag 属性。例如，此图中的第二条语句将对话框的 Tag 属性设置为名为 msg 的变量。请注意，必须在控件返回到主窗体之前设置此属性。

控件返回到主窗体后，可以按第三个示例中的最后一条语句所示获取存储在 Tag 属性中的数据。此处，将标签的 Text 属性设置为存储在对话框 Tag 属性中的值。请注意，由于 Tag 属性持有对象类型，因此必须先将对象转换为字符串类型，然后才能将其分配给 Text 属性。

## 适用于对话框的枚举

| 枚举 | 成员 |
|---|---|
| DialogResult | OK, Cancel, Yes, No, Abort, Retry, Ignore, None |

## Tag 属性

| 属性 | 说明 |
|---|---|
| Tag | 获取或设置与窗体或控件关联的数据。Tag 属性持有对象类型的引用，这意味着它可以持有任何类型的数据。 |

## 设置窗体 DialogResult 属性的语句

```
this->DialogResult = Windows::Forms::DialogResult::OK;
```

## 设置窗体 Tag 属性的语句

```
this->Tag = msg;
```

## 使用对话框结果和 Tag 属性的代码

```
Form^ paymentForm = gcnew frmPayment();
Windows::Forms::DialogResult selectedButton = paymentForm->ShowDialog();
if (selectedButton == Windows::Forms::DialogResult::OK)
    lblPayment->Text = paymentForm->Tag->ToString();
```

## 如何使用 DialogResult 枚举

- DialogResult 枚举提供表示对话框可返回值的成员。ShowDialog 方法返回此枚举的成员。
- 通过设置自定义对话框的 DialogResult 属性来指定其结果值。或者，可以设置对话框中按钮的 DialogResult 属性。然后，当用户单击该按钮时，窗体的 DialogResult 属性将相应设置。
- 如果将窗体的 CancelButton 属性设置为该窗体上的按钮，则该按钮的 DialogResult 属性会自动设置为 Cancel。
- 设置对话框的 DialogResult 属性后，窗体将关闭，控件将返回到显示该窗体的窗体。如果在未设置 DialogResult 属性的情况下关闭对话框，则将 Cancel 值返回到主窗体。

## 如何使用 Tag 属性

- Tag 属性提供了一种在多窗体应用程序中在窗体之间传递数据的便捷方式。对话框可以在将控件返回到主窗体之前设置其 Tag 属性。然后，主窗体可以从此属性获取数据并根据需要使用它。
- 由于 Tag 属性是对象类型，必须显式将其转换为适当类型以检索其包含的数据，或使用 ToString 方法将数据转换为字符串。

## 注意

- 还可以使用公共变量在窗体之间传递数据。你将在第 12 章中学习如何执行此操作。

