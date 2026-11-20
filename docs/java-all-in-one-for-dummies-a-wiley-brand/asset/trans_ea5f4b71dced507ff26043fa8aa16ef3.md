

大多数这些事件类都包含在包 java.awt 中。唯一不在 java.awt 中的是 DocumentEvent（碰巧是一个接口，而不是类，在包 javax.swing.event 中）。严格来说，事件处理由 AWT 提供，而不是由 Swing。

表 2-1 中列出的事件可以分为两类。前三个——ActionEvent、ItemEvent 和 DocumentEvent——被称为语义事件，因为它们与通常具有特定含义的用户交互相关。例如，当用户单击按钮时，他或她正在尝试执行某个特定操作。相比之下，其他事件被称为低级事件，因为它们指的是按键或移动鼠标等基本输入事件。

如果你正在为考试突击复习，你绝对需要知道三个重要术语：

- 事件：当用户对组件执行某些值得注意的操作（例如单击它）时创建的对象。
- 事件源：生成事件对象的组件。通常，事件源是用户可以单击的按钮或其他组件，但任何 Swing 组件都可以是事件源。
- 事件监听器：监听事件并在事件发生时处理它们的对象。事件监听器对象必须实现适合该事件的接口。这些监听器接口定义了事件源在事件发生时调用的方法或方法。表 2-2 列出了表 2-1 中列出的每个接口定义的方法。

| 监听器接口 | 方法 | 描述 |
|---|---|---|
| ActionListener (ActionEvent e) | void actionPerformed | 发生动作事件时调用。 |
| ItemListener | void itemStateChanged (ItemEvent e) | 所选项目更改时调用。 |
| DocumentListener | void changeUpdate (DocumentEvent e) | 文本更改时调用。 |
| | void insertUpdate (DocumentEvent e) | 插入文本时调用。 |
| | void removeUpdate (DocumentEvent e) | 删除文本时调用。 |
| WindowListener | void windowActivated (WindowEvent e) | 窗口激活时调用。 |
| | void windowClosed (WindowEvent e) | 窗口已关闭时调用。 |
| | void windowClosing (WindowEvent e) | 用户尝试关闭窗口时调用。 |
| | void windowDeactivated (WindowEvent e) | 窗口停用时调用。 |
| | void windowDeiconified (WindowEvent e) | 窗口从图标更改为正常状态时调用。 |
| | void windowIconified (WindowEvent e) | 窗口最小化为图标时调用。 |
| | void windowOpened (WindowEvent e) | 窗口打开时调用。 |
| KeyListener | void keyPressed (KeyEvent e) | 用户按下按键时调用。 |
| | void keyReleased (KeyEvent e) | 用户释放按键时调用。 |
| | void keyTyped (KeyEvent e) | 用户键入按键（即按下并释放）时调用。 |
| MouseListener | void mouseClicked (MouseEvent e) | 用户单击鼠标时调用。 |
| | void mouseEntered (MouseEvent e) | 鼠标光标移动到组件上方时调用。 |
| | void mouseExited (MouseEvent e) | 鼠标光标离开组件时调用。 |
| | void mousePressed (MouseEvent e) | 用户按下鼠标按钮时调用。 |
| | void mouseReleased (MouseEvent e) | 用户释放鼠标按钮时调用。 |
| FocusListener | void focusGained (FocusEvent e) | 组件获得焦点时调用。 |
| | void focusLost (FocusEvent e) | 组件失去焦点时调用。 |

## 处理事件

既然你了解了用于事件处理的基本对象，就需要将它们连接起来，以创建响应事件的程序。

要编写响应事件的 Java 代码，需要执行以下操作：

- 1. 创建可生成事件的组件。

你希望将按钮或其他可生成事件的组件添加到框架中，以便显示用户可以交互的组件。（严格来说，所有 Swing 组件都可以生成一些事件。即使是标签，当用户将鼠标移到其上时也会生成 MouseEvent。但仅由标签组成的框架并不十分有用。）

通常，你会将引用事件源的变量声明为私有类字段，位于框架构造函数或任何其他方法之外，如本示例所示：

```java
private JButton button1;
```

然后，在框架类的构造函数中，可以创建按钮。以下代码创建一个面板，创建一个按钮，将按钮添加到面板，然后将面板添加到框架：

```java
JPanel panel = new JPanel();
button1 = new JButton("Click me!");
panel.add(button1);
this.add(panel);
```

请注意，此代码出现在框架类的构造函数中，因此在最后一行中，this 指的是框架。

- 2. 创建实现要处理的事件的监听器接口的类。

例如，要处理动作事件，应创建实现 ActionListener 接口的类。最简单的方法是在框架类定义中添加 implements ActionListener。因此，框架类声明如下所示：

```java
public class ClickMe extends JFrame implements ActionListener
```

本章后面将介绍实现事件监听器接口的其他方法。

- 3. 编写监听器定义的任何方法的代码。

当你实现监听器接口时，必须为接口定义的每个方法提供实现。大多数监听器接口只定义一个方法，对应接口监听的事件类型。例如，ActionListener 接口定义一个名为 actionPerformed 的方法，每当创建动作事件时都会调用该方法。因此，当动作事件发生时，放在 actionPerformed 方法内部的代码将被执行。

以下是响应动作事件的 actionPerformed 方法：

```java
public void actionPerformed(ActionEvent e)
{
    if (e.getSource() == button1)
        button1.setText("You clicked!");
}
```

如果事件源是 button1，此代码会更改 button1 显示的文本。

- 4. 将监听器注册到源。

最后一步是将事件监听器注册到事件源。每个充当事件源的组件都提供一个方法，允许你注册事件监听器来监听事件。对于 ActionEvent 源，该方法是 addActionListener。以下是对框架构造函数代码的修改，用于创建 button1 按钮并将框架类注册为动作事件监听器：

```java
JPanel panel = new JPanel();
button1 = new JButton("Click me!");
button1.addActionListener(this);
panel.add(button1);
this.add(panel);
```

此处可以将 this 指定为事件监听器，因为框架类本身实现了 ActionListener。

## 创建 ClickMe 程序

要了解所有这些元素如何在完整程序中协同工作，图 2-1 显示了名为 ClickMe 的程序创建的框架的三种形态。该程序显示一个带有单个按钮的框架，按钮最初显示“点击我！”当用户单击按钮时，按钮文本更改为“我已被点击！”（如第二个框所示）。然后，如果用户再次单击按钮，文本更改为“我已被点击 2 次！”（如第三个框所示）。此后，每次单击按钮时计数都会增加。清单 2-1 显示了此程序的完整代码。

![](img/a7a3ea72276c112c1453bb006c12f3e8_612_0.png)

图 2-1：ClickMe 程序运行示例。

## 清单 2-1：ClickMe 程序

```java
import javax.swing.*;
import java.awt.event.*;

public class ClickMe
extends JFrame implements ActionListener
{
    public static void main(String [] args)
    {
        new ClickMe();
    }

    private JButton button1;

    public ClickMe()
    {
        this.setSize(300,150);
```

