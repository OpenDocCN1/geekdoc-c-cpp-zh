

常用组件是推按钮。框架窗口的外观由框架窗口中包含的组件的组合以及布局管理器决定，布局管理器用于定位框架窗口中包含的组件。在此，你将讨论如何在框架窗口中添加以下 AWT 组件：

- 推按钮
- 标签和文本字段
- 复选框和单选按钮
- 选择列表
- 列表
- 滚动条
- 文本区域

这些组件是 Component 类的子类。现在，让我们在下一小节中讨论每个组件的实现。

## 处理推按钮

Button 类用于在框架窗口中创建和添加推按钮，这些按钮可用于执行特定功能，例如按下按钮时计算两个数字的和或更改框架窗口的背景颜色。

表 6 列出了 Button 类的构造函数：

| 构造函数 | 描述 |
|---|---|
| Button() | 构造一个没有标签的按钮。 |
| Button(String str) | 构造一个带有特定标签的按钮。 |

表 7 列出了 Button 类的重要方法：

| 方法 | 描述 |
|---|---|
| String getLabel() | 返回按钮的标签。 |
| void setLabel(String str) | 将指定字符串设置为按钮标签。 |
| void addActionListener(ActionListener al) | 将指定监听器添加到组件以接收来自按钮的事件。 |
| void removeActionListener(ActionListener al) | 从组件中删除操作监听器，使其不再接收来自按钮的事件。 |
| String getActionCommand() | 返回由按钮引起的事件的命令。 |
| void setActionCommand(String command) | 为由按钮引起的事件的操作设置命令名称。 |

现在，让我们创建一个名为 ButtonDemo 的简单类，它展示了如何在框架窗口中添加推按钮。ButtonDemo 类还处理按钮的事件，例如单击按钮。清单 7 显示了 ButtonDemo 类（你可以在 CD 的 code\Appendix A 文件夹中找到 ButtonDemo.java 文件）。

- 清单 7：向框架窗口添加按钮

```
import java.awt.*;
import java.awt.event.*;

class ButtonDemo extends Frame implements ActionListener
{
//Declaring buttons
private Button b1;
private Button b2;
ButtonDemo()
{
this.setLayout(null);// setting layout to null
//Instantiating Buttons
b1 = new Button("pink");
b2 = new Button("Blue");
//adding buttons to the frame
add(b1);
add(b2);
//setting labels for button
b1.setLabel("Pink Background");
b2.setLabel("Blue Background");
b1.setBounds(100, 200, 100, 40);
b2.setBounds(300, 200, 100, 40);
//handling button events
b1.addActionListener(this);
b1.setActionCommand("pink");
b2.addActionListener(this);
//setting second button disabled
b2.setEnabled(false);
}

public void actionPerformed(ActionEvent e)
{
String action;
action = e.getActionCommand();
if(action.equals("pink"))
{
setBackground(Color.pink);
b1.setEnabled(false);
b2.setEnabled(true);
}
else if(action.equals("Blue Background"))
{
setBackground(Color.blue);
b1.setEnabled(true);
b2.setEnabled(false);
}
}
public static void main(String args[])
{
ButtonDemo c = new ButtonDemo();
c.setTitle("Adding Button"); // setting frame title
c.setSize(300,300); // setting frame size
c.setVisible(true);
//Handling closing of window
c.addWindowListener(new WindowAdapter(){
public void windowClosing(WindowEvent e)
System.exit(0);
}); } }
}
```

在清单 7 中，除了 java.awt 包之外，还导入了 java.awt.event 包以使用它们的类和方法。ButtonDemo 类扩展 Frame 类并实现 ActionListener 接口。在 ButtonDemo 类中，创建了两个按钮 b1 和 b2。当用户单击按钮时，将调用 ButtonDemo 类的 actionPerformed() 方法。框架窗口的背景颜色会根据单击的按钮而更改。图 6 显示了单击 Pink Background 按钮时的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_330_0.png)

图 6：显示单击按钮时执行的操作

单击 Pink Background 按钮时，框架窗口的背景颜色从白色变为粉色。此外，Pink Background 按钮被禁用，Blue Background 按钮被启用。同样，单击 Blue Background 按钮时，背景颜色从粉色变为蓝色，Pink Background 按钮被启用，如图 7 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_331_0.png)

图 7：显示单击按钮时背景颜色的变化

现在，让我们学习如何将标签和文本字段添加到框架窗口中。

## 添加标签和文本字段

标签是恒定文本，通常用于指导用户执行某项操作。例如，在创建电子邮件地址的表单中，你一定遇到过文本 Name，其前面提供了空白空间供你输入姓名。这个 Name 文本称为标签，而空白空间称为文本字段。用于创建标签和文本字段的类分别是 `Label` 和 `TextField`。表 8 列出了 `Label` 类的构造函数：

| 构造函数 | 描述 |
|---|---|
| `Label()` | 构造一个空标签。 |
| `Label(String str)` | 构造一个带有指定文本的标签。 |
| `Label(String str, int alignment)` | 构造一个带有指定字符串 str 的标签，该标签根据某些对齐常数（如 RIGHT、LEFT 或 CENTER）进行对齐。对齐常数与类名一起使用，例如 `Label.Right`。 |

表 9 列出了 `Label` 类的重要方法：

| 方法 | 描述 |
|---|---|
| `String getText()` | 返回标签的文本。 |
| `void setText(String str)` | 将指定字符串设置为标签的文本。 |
| `void setAlignment(int Alignment)` | 将标签设置为指定的对齐方式。 |
| `int getAlignment()` | 返回标签的当前对齐方式。 |

表 10 列出了 `TextField` 类的构造函数：

| 构造函数 | 描述 |
| :--- | :--- |
| `TextField()` | 构造一个空文本字段。 |
| `TextField(String str)` | 构造一个带有指定文本的文本字段。 |
| `TextField(int col)` | 构造一个带有指定列数的文本字段。列数表示可以在文本字段中输入的最大字符数。 |
| `TextField(String str, int col)` | 构造一个带有指定文本和列数的文本字段。 |

表 11 列出了 `TextField` 类的重要方法：

| 方法 | 描述 |
| :--- | :--- |
| `String getText()` | 从文本字段中检索文本。 |
| `void setText(String str)` | 将指定字符串设置在文本字段中。 |
| `void addActionListener(ActionListener al)` | 将指定监听器添加到组件以接收事件。 |
| `void removeActionListener(ActionListener al)` | 从组件中删除操作监听器，使其不再接收事件。 |
| `void setEchoChar(char c)` | 使用指定字符隐藏在文本字段中键入的文本。当你不想向用户显示文本时使用此方法。例如，你一定注意到，每次登录电子邮件帐户时，输入的密码都以不同的格式显示，例如 *。 |
| `void setColumns(int col)` | 在文本字段中设置指定的列数。 |
| `int getColumns()` | 返回文本字段中的列数。 |

现在，让我们创建一个包含标签和文本字段的简单框架窗口。清单 8 显示了 `LabelTextDemo` 类，它解释了如何在框架窗口中添加标签和文本字段（你可以在 CD 的 code/Appendix A 文件夹中找到 `LabelTextDemo.java` 文件）：

- 清单 8：添加标签和文本字段

```java
import java.awt.*;
import java.awt.event.*;
class LabelTextDemo extends Frame
{
    Label lab;
    TextField t1;
```

