

窗体的边缘。此功能使你拖动的控件在与其他控件并排时出现“吸附到位”的效果。Visual Studio 还提供“格式”菜单，其中包含用于修改 GUI 布局的选项。除非在设计视图中选择一个或多个控件，否则“格式”菜单不会在 IDE 中出现。当你选择多个控件时，可以使用“格式”菜单的“对齐”子菜单对它们进行对齐。“格式”菜单还允许你修改控件之间的间距，或将控件居中于窗体上。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_600_0.png)

图 14.16 | 用于对齐控件的吸附线。

## 14.5 标签、文本框和按钮

标签提供文本信息（以及可选图像），并使用类 Label 定义（Control 的派生类）。标签显示用户无法直接修改的文本。可以通过修改标签的 Text 属性以编程方式更改标签的文本。图 14.17 列出了常用的标签属性。

| 常用标签属性 | 说明 |
|---|---|
| Font | 标签上文本的字体。 |
| Text | 标签上的文本。 |
| TextAlign | 标签文本在控件上的对齐方式——水平方向（左、中或右）和垂直方向（顶、中或底）。默认值为顶、左。 |

图 14.17 | 常用标签属性。

文本框（类 TextBox）是一个区域，程序可以在其中显示文本，或者用户可以通过键盘输入文本。密码文本框是一种隐藏用户输入信息的文本框。当用户输入字符时，密码文本框通过显示密码字符来屏蔽用户输入。如果将属性 UseSystemPasswordChar 设置为 true，则文本框将成为密码文本框。用户在登录计算机或网站时通常会遇到这两种类型的文本框——用户名文本框允许用户输入用户名；密码文本框允许用户输入密码。图 14.18 列出了文本框的常用属性和一个常用事件。

| 文本框属性和一个事件 | 说明 |
|---|---|
| **常用属性** | |
| AcceptsReturn | 如果在多行文本框中为 true，则在文本框中按 Enter 键会创建新行。如果为 false（默认值），则按 Enter 键等同于按窗体上的默认按钮。默认按钮是分配给窗体 AcceptButton 属性的按钮。 |
| Multiline | 如果为 true，则文本框可以跨多行。默认值为 false。 |
| ReadOnly | 如果为 true，则文本框具有灰色背景，且其文本不可编辑。默认值为 false。 |
| ScrollBars | 对于多行文本框，此属性指示出现哪些滚动条（None——默认值、Horizontal、Vertical 或 Both）。 |
| Text | 文本框的文本内容。 |
| UseSystemPasswordChar | 当为 true 时，文本框将成为密码文本框，系统指定的字符将屏蔽用户输入的每个字符。 |
| **常用事件** | |
| TextChanged | 当文本框中的文本发生更改时生成（即，当用户添加或删除字符时）。在设计模式下双击文本框控件时，将为该事件生成一个空事件处理程序。 |

图 14.18 | 文本框属性和一个事件。

按钮是用户单击以在程序中触发特定操作或选择选项的控件。正如你将看到的，程序可以使用多种类型的按钮，例如复选框和单选按钮。所有按钮类都派生自类 ButtonBase（命名空间 System.Windows.Forms），该类定义了常用的按钮功能。在本节中，我们讨论类 Button，它通常使用户能够向应用发出命令。图 14.19 列出了类 Button 的常用属性和一个常用事件。

| 按钮属性和一个事件 | 说明 |
|---|---|
| **常用属性** | |
| Text | 指定在按钮表面上显示的文本。 |
| FlatStyle | 修改按钮的外观——Flat（使按钮显示无三维外观）、Popup（使按钮在用户将鼠标指针移到按钮上方之前显示为平面）、Standard（三维）和 System（按钮的外观由操作系统控制）。默认值为 Standard。 |
| **常用事件** | |
| Click | 当用户单击按钮时生成。在设计视图中双击按钮时，将为该事件创建一个空事件处理程序。 |

图 14.19 | 按钮属性和一个事件。

图 14.20 使用了一个文本框、一个按钮和一个标签。用户在密码框中输入文本并单击按钮，导致文本输入显示在标签中。通常，我们不会显示此文本——密码文本框的目的是隐藏用户正在输入的文本。当用户单击“显示我”按钮时，此应用会检索用户在密码文本框中输入的文本，并在标签中显示它。

```csharp
// Fig. 14.20: LabelTextBoxButtonTestForm.cs
// Using a TextBox, Label and Button to display
// the hidden text in a password TextBox.
// using System;
using System.Windows.Forms;

namespace LabelTextBoxButtonTest
{
   // Form that creates a password TextBox and
   // a Label to display TextBox contents
   public partial class LabelTextBoxButtonTestForm : Form
   {
      // default constructor
      public LabelTextBoxButtonTestForm()
      {
         InitializeComponent();
      } // end constructor

      // display user input in Label
      private void displayPasswordButton_Click(object sender, EventArgs e)
      {
         // display the text that the user typed
         displayPasswordLabel.Text = inputPasswordTextBox.Text;
      } // end method displayPasswordButton_Click
   } // end class LabelTextBoxButtonTestForm
} // end namespace LabelTextBoxButtonTest
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_602_0.png)

图 14.20 | 使用文本框、标签和按钮显示密码文本框中的隐藏文本。

首先，通过将控件（文本框、按钮和标签）拖动到窗体上来创建 GUI。控件定位后，在“属性”窗口中将它们的名称从默认值 textBox1、button1 和 label1 更改为更具描述性的 displayPasswordLabel、displayPasswordButton 和 inputPasswordTextBox。“属性”窗口中的 (Name) 属性使我们能够更改控件的变量名。Visual Studio 会创建所需代码，并将其放置在文件 LabelTextBoxButtonTestForm.Designer.cs 的部分类中方法 InitializeComponent 内。

我们将 displayPasswordButton 的 Text 属性设置为“显示我”，并清除 displayPasswordLabel 的 Text，以便程序开始执行时它为空白。displayPasswordLabel 的 BorderStyle 属性设置为 Fixed3D，使我们的标签具有三维外观。我们还将其 TextAlign 属性更改为 MiddleLeft，以便标签的文本在其顶部和底部之间居中显示。inputPasswordTextBox 的密码字符由用户的系统设置确定，前提是将 UseSystemPasswordChar 设置为 true。

我们通过在设计模式下双击此控件来为 displayPasswordButton 创建事件处理程序。我们向事件处理程序的主体添加了第 23 行。当用户在运行中的应用中单击“显示我”按钮时，第 23 行会获取用户在 inputPasswordTextBox 中输入的文本，并将该文本显示在 displayPasswordLabel 中。

## 14.6 组框和面板

组框和面板用于在 GUI 上排列控件。组框和面板通常用于对 GUI 中具有相似功能的多个控件或相关的多个控件进行分组。当移动组框或面板时，其中的所有控件都会一起移动。此外，组框和面板还可以一次显示或隐藏一组控件。当你修改容器的 Visible 属性时，它会切换其中所有控件的可见性。

这两者的主要区别在于：组框可以显示标题（即文本）且不包含滚动条，而面板可以包含滚动条且不包含标题。组框默认具有细边框；面板可以通过更改其 BorderStyle 属性来设置边框。图 14.21–14.22 分别列出了组框和面板的常用属性。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_603_0.png)

| 组框属性 | 说明 |
|---|---|
| Controls | 组框包含的控件集合。 |
| Text | 指定在组框顶部显示的标题文本。 |

图 14.21 | 组框属性。

| 面板属性 | 说明 |
|---|---|
| AutoScroll | 指示当面板太小无法显示其所有控件时是否出现滚动条。默认值为 false。 |
| BorderStyle | 设置面板的边框。默认值为 None；其他选项为 Fixed3D 和 FixedSingle。 |
| Controls | 面板包含的控件集合。 |

图 14.22 | 面板属性。

