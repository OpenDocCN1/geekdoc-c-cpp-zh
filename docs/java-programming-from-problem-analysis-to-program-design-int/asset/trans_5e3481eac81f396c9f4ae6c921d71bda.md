

```
void windowIconified(WindowEvent e);
//This method executes when a window is iconified.
void windowOpened(WindowEvent e);
//This method executes when a window is opened.
}
```

如你所见，接口 WindowListener 包含多个抽象方法。因此，要实例化实现接口 WindowListener 的类的对象，该类必须提供接口 WindowListener 中每个方法的定义，即使某个方法未被使用。当然，如果某个方法未被使用，你可以为该方法提供一个空方法体。请记住，如果一个类包含抽象方法，则不能实例化该类的对象。

在第 6 章中，我们使用内部类机制来处理事件。也就是说，实现接口的类是在包含应用程序的类中定义的。第 10 章指出，与其创建一个内部类来实现接口，不如包含应用程序的类本身实现该接口。现在，程序可以生成各种类型的事件，例如动作事件和窗口事件。Java 允许一个类实现多个接口。但是，Java 不允许一个类扩展多个类的定义；也就是说，Java 不支持多重继承。

对于包含多个方法的接口（例如 WindowListener），Java 提供了类 WindowAdapter。类 WindowAdapter 通过为接口 WindowListener 的每个方法提供空方法体来实现该接口。类 WindowAdapter 的定义如下：

```
public class WindowAdapter implements WindowListener
{
    void windowActivated(WindowEvent e)
    {
    }

    void windowClosed(WindowEvent e)
    {
    }

    void windowClosing(WindowEvent e)
    {
    }

    void windowDeactivated(WindowEvent e)
    {
    }

    void windowIconified(WindowEvent e)
    {
    }

    void windowOpened(WindowEvent e)
    {
    }
}
```

如果使用内部类机制来处理窗口事件，可以通过扩展 `class WindowAdapter` 的定义来创建类，并仅提供程序需要的方法的定义。同样，要处理窗口事件，如果包含应用程序的类没有扩展另一个类的定义，可以使该类扩展 `class WindowAdapter` 的定义。

第 6 章详细讨论了如何使用内部类机制。第 10 章中的编程示例的 GUI 部分（可在 www.engagebrain.com 的 Additional Student Files 文件夹中找到）解释了如何使包含应用程序的类实现多个接口。如第 10 章所述，处理程序中事件还有一种方法——使用匿名类机制。这种机制非常适合处理窗口和鼠标事件等事件，因为相应的接口包含多个方法，而程序可能只想使用其中一个方法。

请回顾第 6 章，要向 GUI 组件注册动作监听器对象，需要使用方法 addActionListener。要向 GUI 组件注册 WindowListener 对象，需要使用方法 addWindowListener。正在注册的 WindowListener 对象作为参数传递给方法 addWindowListener。

请考虑以下代码：

```
this.addWindowListener(new WindowAdapter()
{
    public void windowClosing(WindowEvent e)
    {
        System.exit(0);
    }
});
```

上述语句创建一个匿名类的对象，该类扩展类 WindowAdapter 并重写方法 windowClosing。创建的对象作为参数传递给方法 addWindowListener。方法 addWindowListener 通过显式引用 this 调用。

同样，可以使用接口 MouseListener 来处理鼠标事件。接口 MouseListener 和类 MouseAdapter 的定义如下：

```
public interface MouseListener
{
    void mouseClicked(MouseEvent e);
    //This method executes when a mouse button is clicked
    //on a component.
    void mouseEntered(MouseEvent e);
    //This method executes when the mouse enters a component.
    void mouseExited(MouseEvent e);
    //This method executes when the mouse exits a component.
    void mousePressed(MouseEvent e);
    //This method executes when a mouse button is
    //pressed on a component.
    void mouseReleased(MouseEvent e);
    //This method executes when a mouse button is released
    //on a component.
}
```

```
public class MouseAdapter implements MouseListener
{
    void mouseClicked(MouseEvent e)
    {
    }

    void mouseEntered(MouseEvent e)
    {
    }

    void mouseExited(MouseEvent e)
    {
    }

    void mousePressed(MouseEvent e)
    {
    }

    void mouseReleased(MouseEvent e)
    {
    }
}
```

要向 GUI 组件注册 MouseListener 对象，需要使用方法 addMouseListener。正在注册的 MouseListener 对象作为参数传递给方法 addMouseListener。

除了你已使用的 GUI 组件之外，第 12 章还介绍了其他 GUI 组件，例如复选框、单选按钮、菜单项和列表。这些 GUI 组件也会生成事件。表 11-13 总结了 GUI 组件生成的各种事件。它还显示了 GUI 组件、监听器接口以及用于处理事件的接口方法名称。

## 表 11-13 GUI 组件生成的事件、监听器接口以及用于处理事件的接口方法名称

| GUI 组件 | 生成的事件 | 监听器接口 | 监听器方法 |
|---|---|---|---|
| JButton | ActionEvent | ActionListener | actionPerformed |
| JCheckBox | ItemEvent | ItemListener | itemStateChanged |
| JCheckBoxMenuItem | ItemEvent | ItemListener | itemStateChanged |
| JChoice | ItemEvent | ItemListener | itemStateChanged |
| JComponent | ComponentEvent | ComponentListener | componentHidden |
| JComponent | ComponentEvent | ComponentListener | componentMoved |
| JComponent | ComponentEvent | ComponentListener | componentResized |
| JComponent | ComponentEvent | ComponentListener | componentShown |
| JComponent | FocusEvent | FocusListener | focusGained |
| JComponent | FocusEvent | FocusListener | focusLost |
| Container | ContainerEvent | ContainerListener | componentAdded |
| Container | ContainerEvent | ContainerListener | componentRemoved |
| JList | ActionEvent | ActionListener | actionPerformed |
| JList | ItemEvent | ItemListener | itemStateChanged |
| JMenuItem | ActionEvent | ActionListener | actionPerformed |
| JScrollbar | AdjustmentEvent | AdjustmentListener | adjustmentValueChanged |
| JTextComponent | TextEvent | TextListener | textValueChanged |
| JTextField | ActionEvent | ActionListener | actionPerformed |
| Window | WindowEvent | WindowListener | windowActivated |
| Window | WindowEvent | WindowListener | windowClosed |
| Window | WindowEvent | WindowListener | windowClosing |
| Window | WindowEvent | WindowListener | windowDeactivated |
| Window | WindowEvent | WindowListener | windowDeiconified |
| Window | WindowEvent | WindowListener | windowIconified |
| Window | WindowEvent | WindowListener | windowOpened |

尽管键盘和鼠标不是 GUI 组件，但它们确实会生成事件。表 11-14 总结了键盘和鼠标组件生成的事件。

## 表 11-14 键盘和鼠标组件生成的事件

| | 生成的事件 | 监听器接口 | 监听器方法 |
|---|---|---|---|
| 键盘 | KeyEvent | KeyListener | keyPressed |
| 键盘 | KeyEvent | KeyListener | keyReleased |
| 键盘 | KeyEvent | KeyListener | keyTyped |
| 鼠标 | MouseEvent | MouseListener | mouseClicked |

