

代码中的另一处显示了这些行：//

```
// button1
```

//

```

```
this.button1.Location = new System.Drawing.Point(106, 38); this.button1.Name = "button1";
```

```
this.button1.Size = new System.Drawing.Size(75, 23); this.button1.TabIndex = 0;
```

```
this.button1.Text = "button1";
```

this.button1.UseVisualStyleBackColor = true; 这段代码设置了多个属性（包括 Location 和 Size）。按钮控件通过以下代码行放置在窗体上（在 Form1 部分下）：

```
this.Controls.Add(this.button1);
```

要向窗体添加控件，需要遵循四个步骤：（1）声明控件，（2）构造控件，（3）设置控件属性，以及（4）将控件添加到窗体。如果有事件，还需要连接事件处理程序。目前，我们让 IDE 处理这些任务——稍后，在第 10 章中，我们将看到如何使用代码添加控件。现在，回到我们的 Widget 示例。打开该示例。

## 向类添加属性的另一种方式

我们提到有两种方法可以向类添加属性。这里将介绍第二种方法，即创建访问器方法。这种方法背后的理由是允许验证和/或修改属性，从而让您对属性拥有完全控制权。Visual C# 控件使用此类方法来获取和设置属性。

要使用方法建立每个属性，首先确定属性名称（Name）和类型（type）。使用一个私有变量名（与 Name 不同，因为使用了小写字母）来表示属性的本地值。然后在类的边界内键入类似以下的行：private type name;

```csharp
public type Name
{
  get
  {
    return nameLocal;
  }
  set
  {
    nameLocal = value;
  }
}
```

此代码中有两个方法：一个 get 方法（称为 getter 方法）用于确定当前属性值，一个 set 方法（称为 setter 方法）用于建立新的属性值。set 方法中的关键字 value 用于建立属性值。

使用此类方法，对象（objectName）的属性通过以下方式访问：property = objectName.Name；

并使用以下方式设置：

```csharp
objectName.Name = property;
```

注意用户不能直接访问表示属性值的变量。

此技术的用法最好通过示例来说明。对于我们的 Widget 类，WidgetColor 属性可以使用以下方式建立：private string widgetColor;

```csharp
public string WidgetColor
{
  get
  {
    return widgetColor;
```

```csharp
}
set
{
    widgetColor = value;
}
}
```

在此片段中，widgetColor 现在是表示 Widget 颜色的局部变量。此变量不能直接访问。get 方法用于确定 widget 颜色，而 set 方法用于提供颜色值。

对于我们 Widget 类中的 WidgetSize 属性，可以使用：private int widgetSize;

```csharp
public int WidgetSize
{
    get
    {
        return widgetSize;
    }
    set
    {
        widgetSize = value;
    }
}
```

转到 Widget.cs 文件，删除属性变量声明并添加访问器方法。文件应显示为：class Widget

```csharp
{
    private string widgetColor;
    public string WidgetColor
    {
        get
        {
            return widgetColor;
        }
        set
        {
            widgetColor = value;
        }
    }
}
```

private int widgetSize;

```csharp
public int WidgetSize
{
    get
    {
        return widgetSize;
    }
    set
    {
        widgetSize = value;
    }
}
```

现在，返回到 **WidgetExample.cs** 文件并运行项目。您将在输出窗口中看到相同的结果。按原样编写，这段新代码相对于直接读取和写入属性值没有优势。使用方法而非公共变量的真正优势在于，属性值可以被验证和修改。让我们看看如何进行此类验证。

## 验证类属性

类属性的验证在 set 方法中完成（get 方法可用于在返回值之前修改属性）。在此方法中，我们可以检查用户提供的值，看其是否符合验证标准（在范围内、为正数、非零等）。

对于我们的 Widget 示例，假设只有三种颜色可能：红色、白色或蓝色，且大小必须在 5 到 40 之间。返回示例并打开 Widget.cs 的代码窗口。按以下方式修改访问器方法（更改部分已着色）：private string widgetColor;

```csharp
public string WidgetColor
{
    get
    {
        return widgetColor;
    }
    set
    {
        switch (value.ToUpper())
        {
            case "RED":
                widgetColor = value;
                break;
            case "WHITE":
                widgetColor = value;
                break;
            case "BLUE":
                widgetColor = value;
                break;
            default:
                System.Windows.Forms.MessageBox.Show("Bad widget color!"); return;
        }
        widgetColor = value;
    }
}
private int widgetSize;
public int WidgetSize
{
    get
    {
```

```csharp
    return widgetSize;
}
set
{
    if (value >= 5 & value <= 40) {
        widgetSize = value;
    }
    else
    {
        System.Windows.Forms.MessageBox.Show("Bad widget size!"); }
}
}
```

注意验证的工作方式——如果选择了错误的值，将出现一个消息框。

返回到 WidgetExample.cs 代码并进行着色更改（使用错误的颜色）：private void frmWidget_Load(object sender, EventArgs e) {

```csharp
Widget myWidget;
myWidget = new Widget();
myWidget.WidgetColor = "green";
myWidget.WidgetSize = 15;
txtWidget.Text = "Color is " + myWidget.WidgetColor; txtWidget.Text += "\nSize is " +
myWidget.WidgetSize.ToString(); }
```

重新运行应用程序，应会出现宣布错误颜色属性的消息框：

![](img/da3db8c23c9184c7b36b2733f0aad18a_282_0.png)

将颜色属性重置为正确值，将大小属性更改为错误值，并确保其验证也正常工作。

我们建议，除非是非常简单的类，否则始终使用访问器方法来设置和获取属性。这种方法虽然稍微复杂一些，但能为您的应用程序提供最大的灵活性。使用访问器方法，您还可以将属性设置为只读和只写。有关如何执行此操作的信息，请查阅 Visual C# 在线帮助系统。

## 向类添加构造函数

一旦声明了对象，就必须使用 **构造函数** 来创建它。构造函数是一个与类同名的方法，它提供了一种初始化对象的方式。每个类都自动包含一个隐式默认构造函数。

我们可以添加自己的默认构造函数来建立初始对象属性。为我们的 **Widget** 类建立初始属性的一种方法是：**public Widget()**

```csharp
{
    widgetColor = "red";
    widgetSize = 12;
}
```

这行得通，但属性不会在刚才编写的验证代码中进行检查。要验证初始属性，请改用以下代码：**public Widget()**

```csharp
{
    this.WidgetColor = "red";
    this.WidgetSize = 12;
}
```

其中关键字 **this** 指的是当前对象。在声明 **Widget** 类示例的左花括号之后键入上述代码。然后，返回到 **WidgetExample.cs** 代码，删除设置颜色和大小的两行，然后重新运行应用程序。您应该看到（在文本框中）颜色现在是红色，大小是 12。

您还可以定义 **重载构造函数**。此类构造函数名称相同，但参数列表不同，从而提供多种初始化对象的方式。我们将在内置 Visual C# 对象中看到重载构造函数。在我们的 Widget 示例中，假设我们希望允许用户在创建对象的同时指定初始颜色和大小。执行此任务的构造函数是：**public Widget(string c, int s)**

```csharp
{
    this.WidgetColor = c;
    this.WidgetSize = s;
}
```

在 Widget.cs 代码中，将上述代码键入默认构造函数 Widget() 下方。

返回到 WidgetExample.cs 代码并修改构造函数行，使其如下面着色所示：

```csharp
private void frmWidget_Load(object sender, EventArgs e) {
    Widget myWidget;
    myWidget = new Widget("blue", 22);
    txtWidget.Text = "Color is " + myWidget.WidgetColor; txtWidget.Text += "\r\nSize is " +
    myWidget.WidgetSize.ToString(); }
```

