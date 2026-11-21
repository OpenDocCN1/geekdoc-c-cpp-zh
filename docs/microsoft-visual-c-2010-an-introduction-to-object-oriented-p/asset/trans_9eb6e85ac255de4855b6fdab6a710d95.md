

图 13-10 中的类包含将保存 Student 的 ID 号和平均绩点（GPA）的字段。图中第一个带阴影的语句定义了第三个 Student 类属性——一个名为 Changed 的事件。事件的声明看起来像字段，但它不是 int 或 double，而是一个 ChangedEventHandler。

Student 类事件（Changed）看起来像普通字段。但是，你不能像对普通数据字段那样轻松地为事件赋值。你只能对事件执行两个操作：可以使用 += 运算符将新委托组合到事件上，也可以使用 -= 运算符从事件中移除委托。例如，要将 StudentChanged 添加到名为 stu 的 Student 对象的 Changed 事件，你可以编写以下内容：

```
stu.Changed += new ChangedEventHandler(StudentChanged);
```

在 Student 类中，每个 set 访问器将值分配给相应的类实例字段。但是，当 idNum 或 gpa 发生变化时，Student 类中名为 OnChanged() 的方法也会被调用，并使用 EventArgs.Empty 作为参数。OnChanged() 方法使用两个参数调用 Changed()：对被更改的 Student 对象的引用和空的 EventArgs 对象。调用 Changed() 也称为触发事件。

事件通常声明为 public，但你可以使用任何可访问性修饰符。

如果没有客户端将委托绑定到事件，Changed 字段将为 null，而不是引用在事件触发时应调用的委托。因此，程序员通常在触发事件之前检查 null，如以下示例所示：

```
if(Changed != null) {
    Changed(this, e);
}
```

为简单起见，图 13-10 中的示例不检查 null。

图 13-11 显示了一个监听 Student 事件的 EventListener 类。该类包含一个 Student 对象，该对象使用 EventListener 类构造函数的参数赋值。StudentChanged() 方法使用 += 运算符添加到 Student 的事件委托中。StudentChanged() 方法是响应 Changed 事件而执行的事件处理程序方法；它显示一条消息和 Student 数据。

```
class EventListener
{
    private Student stu;
    public EventListener(Student student)
    {
        stu = student;
        stu.Changed += new ChangedEventHandler
            (StudentChanged);
    }

    private void StudentChanged(object sender, EventArgs e)
    {
        Console.WriteLine("The student has changed.");
        Console.WriteLine(" ID# {0} GPA {1}",
            stu.IdNum, stu.Gpa);
    }
}
```

### 图 13-11 EventListener 类

图 13-12 显示了一个演示 Student 和 EventListener 类的程序。该程序包含一个 Main() 方法，该方法声明一个 Student 并注册程序以监听来自 Student 类的事件。然后进行三次赋值。由于此程序已注册以监听来自 Student 的事件，数据字段中的每次更改都会触发一个事件。也就是说，每次赋值不仅更改数据字段的值，还会执行显示两行说明的 StudentChanged() 方法。在图 13-13 中，程序输出显示事件发生了三次——一次当 ID 变为 2345（此时 GPA 仍为 0），再次当 ID 变为 4567（此时 GPA 仍未改变），第三次当 GPA 变为 3.2。

```
using System;
class DemoStudentEvent
{
    public static void Main()
    {
        Student oneStu = new Student();
        EventListener listener = new EventListener(oneStu);
        oneStu.IdNum = 2345;
        oneStu.IdNum = 4567;
        oneStu.Gpa = 3.2;
    }
}
```

### 图 13-12 DemoStudentEvent 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_642_0.png)

### 图 13-13 DemoStudentEvent 程序的输出

## 使用内置的 EventHandler

C# 语言允许你使用任何委托类型创建事件。但是，如果你正在开发其他人将使用的类，.NET Framework 提供了应遵循的准则。这些准则表明，事件的委托类型应采用恰好两个参数：一个指示事件源的参数，以及一个封装有关事件的任何其他信息的 EventArgs 参数。对于不使用其他信息的事件，.NET Framework 已经定义了名为 EventHandler 的适当委托类型。

图 13-14 显示了演示 EventHandler 所需的所有代码。请注意与 DemoStudentEvent 程序中使用的类相比的以下更改：

- Student 类中没有显式声明委托。
- 在 Student 类中的第一个带阴影的语句中，事件与内置委托 EventHandler 关联。
- 在第二个带阴影的语句中（出现在 EventListener 类中），委托组合使用 EventHandler。

```
using System;
class Student
{
    private int idNum;
    private double gpa;
    public event EventHandler Changed;
    public int IdNum
    {
        get
        {
            return idNum;
        }
    }
    set
    {
        idNum = value;
        OnChanged(EventArgs.Empty);
    }
}

public double Gpa
{
    get
    {
        return gpa;
    }
    set
    {
        gpa = value;
        OnChanged(EventArgs.Empty);
    }
}

private void OnChanged(EventArgs e)
{
    Changed(this, e);
}

class EventListener
{
    private Student stu;
    public EventListener(Student student)
    {
        stu = student;
        stu.Changed += new EventHandler(StudentChanged);
    }

    private void StudentChanged(object sender, EventArgs e)
    {
        Console.WriteLine("The student has changed.");
        Console.WriteLine("ID# {0} GPA {1}",
            stu.IdNum, stu.Gpa);
    }
}

class DemoStudentEvent2
{
    public static void Main()
    {
        Student oneStu = new Student();
        EventListener listener = new EventListener(oneStu);
        oneStu.IdNum = 2345;
        oneStu.IdNum = 4567;
        oneStu.Gpa = 3.2;
    }
}
```

### 图 13-14 Student、EventListener 和 DemoStudentEvent2 类

## 声明你自己的事件和处理程序并使用内置的 EventHandler

- 1. 当事件发生时，客户端给事件或传递给事件的任何委托都会被调用。
- 2. 内置事件处理程序委托有两个参数，但你自己创建的委托只有一个。
- 3. 你只能对事件字段执行两个操作：使用 += 运算符将新委托组合到字段上，以及使用 -= 运算符从字段中移除委托。

错误的陈述是 #2。每个事件处理程序委托都需要两个参数——事件发起的对象（发送者）和一个 EventArgs 参数。

## 处理控件组件事件

处理事件需要理解几个困难的概念。幸运的是，你最常会在 GUI 环境中处理事件，此时用户将操作控件，好消息是这些事件已经为你定义好了。当你想要处理由 GUI 控件生成的事件时，你使用与处理非控件生成的事件相同的技术。主要区别在于，当你创建自己的类（如 Student）时，你必须定义要管理的数据字段和事件。但是，现有的控件组件（如 Buttons 和 ListBoxes）已经包含字段和公共属性（如 Text）以及名为 Click 等事件。表 13-1 列出了其中一些更常用的控件事件。

你可以查阅 Visual Studio 帮助功能，以发现其他控件事件以及分配给各个控件子类的更具体事件。

| 事件 | 描述 |
| :--- | :--- |
| BackColorChanged | 当 BackColor 属性的值发生更改时发生 |
| Click | 单击控件时发生 |
| ControlAdded | 添加新控件时发生 |
| ControlRemoved | 移除控件时发生 |
| CursorChanged | 当 Cursor 属性值发生更改时发生 |
| DragDrop | 拖放操作完成时发生 |
| DragEnter | 对象拖入控件边界时发生 |
| DragLeave | 对象拖入并移出控件边界时发生 |
| DragOver | 对象拖过控件边界时发生 |
| EnabledChanged | 当 Enabled 属性值发生更改时发生 |
| Enter | 进入控件时发生 |
| FontChanged | 当 Font 属性值发生更改时发生 |
| ForeColorChanged | 当 ForeColor 属性值发生更改时发生 |
| GotFocus | 控件获得焦点时发生 |
| HelpRequested | 用户请求控件帮助时发生 |
| KeyDown | 控件有焦点时按下键时发生；事件后立即跟随 KeyPress |
| KeyPress | 控件有焦点时按下键时发生；事件在 KeyDown 后立即发生 |
| KeyUp | 控件有焦点时释放键时发生 |
| Leave | 离开控件时发生 |
| LocationChanged | 当 Location 属性值发生更改时发生 |
| LostFocus | 控件失去焦点时发生 |
| MouseDown | 鼠标指针悬停在控件上并按下鼠标按钮时发生 |
| MouseEnter | 鼠标指针进入控件时发生 |
| MouseHover | 鼠标指针悬停在控件上时发生 |
| MouseLeave | 鼠标指针离开控件时发生 |
| MouseMove | 鼠标指针在控件上移动时发生 |
| MouseUp | 鼠标指针悬停在控件上并释放鼠标按钮时发生 |
| MouseWheel | 控件有焦点时鼠标滚轮移动时发生 |
| Move | 移动控件时发生 |
| Resize | 调整控件大小时发生 |
| TextChanged | 当 Text 属性值发生更改时发生 |
| VisibleChanged | 当 Visible 属性值发生更改时发生 |

