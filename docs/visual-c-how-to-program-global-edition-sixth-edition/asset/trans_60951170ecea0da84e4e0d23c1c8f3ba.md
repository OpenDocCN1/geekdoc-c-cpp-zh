

同名时，可使用完全限定类名来区分应用中的类，并防止名称冲突（也称为名称碰撞）。

### 步骤 3：编译类库

要允许其他窗体继承自 VisualInheritanceForm，我们必须将 VisualInheritanceForm 打包为类库并将其编译为 .dll 文件。此类文件称为动态链接库——一种打包类的方式，可从其他应用引用这些类。在解决方案资源管理器中右键单击项目名称并选择“属性”，然后选择“应用程序”选项卡。在“输出类型”下拉列表中，将“Windows 应用程序”更改为“类库”。生成项目即可生成 .dll 文件。首次创建项目时，可在“新建项目”对话框中选择“类库”模板，将项目配置为类库。[注意：类库不能作为独立应用程序执行。图 15.45 中的屏幕截图是在将项目更改为类库之前拍摄的。]

### 步骤 4：向类库添加引用

类编译并存储在类库文件中后，可通过向 Visual Studio 指示类库文件的位置，从任何应用引用该库。要从 VisualInheritanceBaseForm 进行可视继承，首先创建一个新的 Windows 应用。在“解决方案资源管理器”窗口中右键单击“引用”节点，从弹出的菜单中选择“添加引用...”。出现的对话框将包含 .NET Framework 的类库列表。某些类库（如包含 System 命名空间的类库）非常常见，因此 IDE 会将其添加到您的应用中。列表中的类库则不会。

在“引用管理器”对话框中，单击“浏览”，然后单击“浏览...”按钮。生成类库时，Visual C# 会将 .dll 文件放置在项目的 bin\Debug 或 bin\Release 文件夹中，具体取决于 IDE 工具栏中的“解决方案配置”下拉列表是设置为 Debug 还是 Release。在“浏览”选项卡中，您可以导航到包含步骤 3 中创建的类库文件的目录，如图 15.46 所示。选择 .dll 文件并单击“添加”。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_693_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_694_0.png)

图 15.46 | 使用引用管理器对话框浏览 DLL。（第 2 部分，共 2 部分。）

### 步骤 5：使用类——从基窗体派生

打开定义新应用 GUI 的文件，并修改定义类的行，以指示应用的窗体应继承自类 VisualInheritanceBaseForm。类声明行现在应如下所示：

```
public partial class VisualInheritanceTestForm :
    VisualInheritanceBase.VisualInheritanceBaseForm
```

除非在 using 指令中指定命名空间 VisualInheritanceBase，否则必须使用完全限定名 VisualInheritanceBase.VisualInheritanceBaseForm。在设计视图中，新应用的窗体现在应显示从基窗体继承的控件（图 15.47）。我们现在可以向窗体添加更多组件。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_694_1.png)

图 15.47 | 演示可视继承的窗体。

### 类 VisualInheritanceTestForm

类 VisualInheritanceTestForm（图 15.48）是 VisualInheritanceBaseForm 的派生类。输出说明了程序的功能。基类 VisualInheritanceBaseForm（图 15.45）的组件、布局和功能均由 VisualInheritanceTestForm 继承。我们添加了一个文本为“关于此程序”的附加按钮。当用户按下此按钮时，将调用方法 aboutButton_Click（图 15.48，第 19–25 行）。该方法显示另一个提供不同信息文本的 MessageBox（第 21–24 行）。

```
// Fig. 15.48: VisualInheritanceTestForm.cs
// Derived Form using visual inheritance.
using System;
using System.Windows.Forms;

namespace VisualInheritanceTest
{
   // derived class using visual inheritance
   // public partial class VisualInheritanceTestForm :
   VisualInheritanceBase.VisualInheritanceBaseForm
   {
      // constructor
      public VisualInheritanceTestForm()
      {
         InitializeComponent();
      }

      // display MessageBox when Button is clicked
      private void aboutButton_Click(object sender, EventArgs e)
      {
         MessageBox.Show(
            "This program was created by Deitel & Associates.",
            "About This Program", MessageBoxButtons.OK,
            MessageBoxIcon.Information);
      }
   }
}
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_695_0.png)

图 15.48 | 使用可视继承的派生窗体。

如果用户单击“了解更多”按钮，该事件将由基类事件处理程序 learnMoreButton_Click 处理。因为 VisualInheritanceBaseForm 使用 private 访问修饰符声明其控件，所以 VisualInheritanceTestForm 不能以可视或编程方式修改从类 VisualInheritanceBaseForm 继承的控件。IDE 在可视继承控件的左上角显示一个小图标，以指示它们是继承的且不可更改。

## 15.14 用户定义的控件

.NET Framework 允许您创建自定义控件。这些自定义控件出现在用户的工具箱中，可以像添加按钮、标签和其他预定义控件一样添加到窗体、面板或组框中。创建自定义控件的最简单方法是从现有控件（例如标签）派生一个类。如果您想要向现有控件添加功能，而不是用提供所需功能的控件替换它，这很有用。例如，您可以创建一种新类型的标签，其行为与普通标签相同，但外观不同。您可以通过从类 Label 继承并重写方法 OnPaint 来实现此目的。

### 方法 OnPaint

所有控件都有 OnPaint 方法，当组件需要重绘时（例如组件大小调整时），系统会调用该方法。该方法接收一个 PaintEventArgs 对象，其中包含图形信息——属性 Graphics 是用于绘制的图形对象，属性 ClipRectangle 定义控件的矩形边界。每当系统引发 Paint 事件以在屏幕上绘制控件时，控件会捕获该事件并调用其 OnPaint 方法。在执行自定义绘制代码之前，应从重写的 OnPaint 实现中显式调用基类的 OnPaint。在大多数情况下，您希望这样做，以确保原始绘制代码在您在自定义控件类中定义的代码之外执行。

### 创建新控件

要创建由现有控件组成的新控件，请使用类 UserControl。添加到自定义控件的控件称为组件控件。例如，程序员可以创建一个由按钮、标签和文本框组成的 UserControl，每个控件都与某些功能相关联（例如，按钮将标签的文本设置为文本框中包含的文本）。UserControl 充当添加到其中的控件的容器。UserControl 包含组件控件，但不确定这些组件控件的显示方式。要控制每个组件控件的外观，可以处理每个控件的 Paint 事件或重写 OnPaint。Paint 事件处理程序和 OnPaint 都会传递一个 PaintEventArgs 对象，可用于在组件控件上绘制图形（线条、矩形等）。

使用另一种技术，程序员可以通过从类 Control 继承来创建全新的控件。该类不定义任何特定行为；这由您决定。相反，类 Control 处理与所有控件关联的项目，例如事件和大小调整句柄。方法 OnPaint 应包含对基类 OnPaint 方法的调用，该方法会调用 Paint 事件处理程序。您在重写的 OnPaint 方法内添加绘制自定义图形的代码。这种技术提供了最大的灵活性，但也需要最多的规划。所有三种方法均在图 15.49 中总结。

