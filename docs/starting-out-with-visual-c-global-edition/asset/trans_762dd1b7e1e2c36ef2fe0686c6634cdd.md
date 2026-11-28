
通常，字段在类声明的顶部声明，位于任何方法之前。图 3-28 显示了在窗体类中编写字段声明的位置。当你准备编写字段声明时，可以在类的左大括号 ({) 之后插入一些空行，并在该空间中编写字段声明。

### 图 3-28 插入字段声明的位置

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_186_0.png)

让我们来看一个字段声明的示例。假设以下语句出现在类声明中，但不在任何方法内。该语句声明一个名为 number 的 int 字段，并将其初始化为值 0：

```
private int number = 0;
```

字段声明的编写方式与其他变量声明类似，只是访问修饰符通常出现在数据类型之前。在此示例中，关键字 private 是访问修饰符。访问修饰符指定类成员可以由类外部的代码以何种方式访问。当你在字段声明中使用 private 访问修饰符时，该字段不能被类外部的代码访问。它只能由类内部的方法访问。

将字段设为 private 是一种良好的编程实践，因为 private 字段对类外部的代码是隐藏的。这可以防止类外部的代码更改类字段的值，并有助于防止错误潜入你的程序。你将在第 10 章中了解更多相关内容。在此之前，如果你在类中声明字段，应该养成将它们设为 private 的习惯。

> **注意：** 你将在本书后面了解其他访问修饰符。如果你在字段声明中不编写访问修饰符，C# 会自动将字段设为 private。编写 private 访问修饰符仍然是个好主意，因为这可以让阅读代码的任何人清楚地知道该字段确实是 private 的。

在前面的字段声明示例中，number 字段被初始化为值 0。如果字段是数值数据类型（如 int、double 或 decimal）的变量，且你没有显式地为其赋予值，则它默认会被初始化为 0。但是，显式初始化字段始终是个好主意，即使你希望它以值 0 开始。这可以清楚地指示任何阅读代码的人字段的起始值。

> **警告！** 如果你不初始化 string 字段，它将以名为 null 的特殊值开始。如果你尝试使用设置为 null 的字符串，将会发生错误。

在窗体中，字段对于存储必须在窗体的事件处理程序之间共享的数据片段非常有用。例如，在本书学生示例程序的 Chap03 文件夹中（可在 www.pearsonglobaleditions.com/Gaddis 下载），你将找到一个名为 Field Demo 的项目。图 3-29 显示了应用程序的窗体，以及 Button 控件的名称。

### 图 3-29 Field Demo 窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_187_0.png)

程序 3-5 显示了 Form1 代码。请注意，在第 16 行，一个名为 name 的 string 变量被声明为字段，并初始化为值 "Charles"。接下来，查看按钮事件处理程序：

- 在 showNameButton_Click 事件处理程序中，第 25 行显示一个消息框，显示 name 变量的值。
- 在 chrisButton_Click 事件处理程序中，第 30 行将 name 变量的值更改为 "Chris"。
- 在 carmenButton_Click 事件处理程序中，第 35 行将 name 变量的值更改为 "Carmen"。

如你所见，Form1 类中的所有事件处理程序都可以访问 name 变量。如果你运行应用程序并单击 Show Name 按钮，将出现一个显示 Charles 的消息框，这是 name 字段的初始值。如果你单击 Change Name to Chris 按钮，然后单击 Show Name 按钮，将出现一个显示 Chris 的消息框。如果你单击 Change Name to Carmen 按钮，然后单击 Show Name 按钮，将出现一个显示 Carmen 的消息框。

### 程序 3-5 Field Demo 应用程序的 Form1 代码

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Field_Demo
{
    public partial class Form1 : Form
    {
        // Declare a private field to hold a name.
        private string name = "Charles";

        public Form1()
        {
            InitializeComponent();
        }

        private void showNameButton_Click(object sender, EventArgs e)
        {
            MessageBox.Show(name);
        }

        private void chrisButton_Click(object sender, EventArgs e)
        {
            name = "Chris";
        }

        private void carmenButton_Click(object sender, EventArgs e)
        {
            name = "Carmen";
        }
    }
}
```

## 窗体类中字段的生存期

当你在窗体类中声明字段时，字段的生存期是窗体存在的时间。这意味着只要窗体存在，字段就会存在于内存中。这与局部变量的生存期不同，局部变量仅在声明它的方法执行期间存在。局部变量在内存中来来去去，但窗体的字段会一直存在，只要窗体存在。

你可以在 Field Demo 应用程序中看到这一点。当 Form1 窗体创建时，name 字段会在内存中创建，并且只要 Form1 存在，它就会继续存在。当某个事件处理程序将值存储在字段中时，该值会保留在字段中，直到它再次被更改（可能由另一个事件处理程序更改）。因此，字段为你提供了一种存储值的方法，这些值在特定方法结束时不得消失。

## 预防措施

虽然字段使在类的方法之间共享数据变得容易，但你应该谨慎使用它们。过度使用字段会使调试类的代码变得困难，尤其是当类有许多方法时。如果字段中存储了错误的值，你将不得不追踪类中访问该字段的每条语句，以确定错误值来自哪里。在大多数情况下，字段应仅用于必须在多个方法之间共享，并且在方法不执行时必须继续存在于内存中的数据。

## 常量字段

常量字段是类中任何语句都无法更改的字段。如果编译器发现尝试更改常量字段值的语句，将会发生错误。常量字段使用 const 关键字声明，并初始化为一个值。以下是一个示例：

```
private const decimal INTEREST_RATE = 0.075m;
```

该语句声明一个名为 INTEREST_RATE 的常量 decimal 字段，并将其初始化为值 0.075。常量字段通常用于表示类中许多方法所需的不变值。例如，假设银行程序使用常量字段来表示利率。如果利率在多个方法中使用，创建一个常量字段比在每个方法中创建一个局部命名常量更容易。这也简化了代码的维护。如果利率更改，只需更改常量字段的声明，而不是多个局部声明。

> 注意：由于常量字段的值不能被类中的其他语句更改，因此你不必担心与过度使用常规非常量字段相关的许多潜在调试问题。

在教程 3-5 中，你将创建一个应用程序，该应用程序使用窗体类中的字段来保存数据，并使用常量字段来表示不变的值。

## 教程 3-5：创建零钱计数器应用程序

VideoNote 教程 3-5：创建零钱计数器应用程序

在本教程中，你将创建零钱计数器应用程序。该应用程序显示四枚硬币的图像，面值分别为 5 美分、10 美分、25 美分和 50 美分。每次用户单击硬币图像时，该硬币的值会被添加到总计中，并显示总计。图 3-30 显示了应用程序的窗体，以及所有控件的名称。

### 图 3-30 零钱计数器窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_189_0.png)

- **步骤 1：** 启动 Visual Studio 并开始一个名为 Sale Price Calculator 的新 Windows 窗体应用程序项目。
- **步骤 2：** 按图 3-30 所示设置应用程序的窗体。请注意，窗体的 Text 属性设置为 Change Counter。图中显示了控件的名称。在将每个控件放置到窗体上时，请参阅表 3-15 以了解相关属性设置。
