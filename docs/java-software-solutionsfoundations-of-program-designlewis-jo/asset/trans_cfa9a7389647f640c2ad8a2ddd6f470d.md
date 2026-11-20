

TestData 程序使用嵌套 `for` 循环来计算随机值并将其写入输出文件。打印完所有值后，文件将被关闭。输出文件必须显式关闭，以确保数据被保留。通常，当不再需要文件流时，显式关闭所有文件流是一种良好的做法。

## 自测题（答案见附录 N）

- SR 11.13 什么是流？
- SR 11.14 标准 I/O 流有哪些？
- SR 11.15 在本书中，我们一直显式使用的是哪个 Stream 类对象？
- SR 11.16 如果用户输入字母字符，CreatingExceptions 程序（参见清单 11.5）的 main 方法期间会发生 I/O 异常 InputMismatchException。为什么 main 方法定义不包含 throws InputMismatchException 子句？
- SR 11.17 如果 test.dat 不可写，TestData 程序的 main 方法期间会发生 I/O 异常 FileNotFoundException。为什么 main 方法定义不包含 throws FileNotFoundException 子句？
- SR 11.18 如果将 fw 对象而不是 bw 对象传递给 TestData 类的 PrintWriter 构造函数，会发生什么？

## 11.7 工具提示和助记符

让我们来看看可以与任何 Swing 组件一起使用的一些特殊功能。适当应用这些功能可以增强用户界面并便于使用组件。本节描述了工具提示和助记符的使用，以及禁用组件的功能，然后探讨一个使用这些功能的示例。

任何 Swing 组件都可以分配一个 *工具提示*，这是一行简短的文本，当光标暂时停留在组件上方时会出现。工具提示通常用于向用户提供有关组件的信息，例如按钮的用途。

> **关键概念** 工具提示和助记符可以增强图形用户界面的功能。

可以使用 Swing 组件的 `setToolTipText` 方法分配工具提示。例如：

```
JButton button = new JButton ("Compute");
button.setToolTipText ("Calculates the area under the curve.");
```

当按钮被添加到容器并显示时，它正常显示。当用户将鼠标指针移到按钮上并短暂停留时，工具提示文本会弹出。当用户将鼠标指针从按钮上移开时，工具提示文本会消失。

助记符是一个字符，允许用户除了使用鼠标外，还可以使用键盘来按下按钮或进行菜单选择。例如，当为按钮定义了助记符时，用户可以按住 ALT 键并按下助记符字符来激活按钮。使用助记符激活按钮会导致系统的行为与用户使用鼠标按下按钮时完全相同。

助记符字符应从按钮或菜单项的标签中选择。一旦使用 setMnemonic 方法建立了助记符，标签中的字符将被下划线标记，以指示它可以用作快捷方式。如果选择的字母不在标签中，则不会有下划线，用户也不会知道如何使用快捷方式。您可以按如下方式设置助记符：

```
JButton button = new JButton("Calculate");
button.setMnemonic('C');
```

显示按钮时，按钮标签中 Calculate 的字母 C 将被下划线标记。当用户按下 ALT-C 时，按钮将被激活，就像用户使用鼠标按下了它一样。

如果不应使用某些组件，可以将其禁用。禁用的组件会显示为“置灰”状态，如果用户尝试与其交互，则不会有任何反应。要禁用和启用组件，我们调用组件的 setEnabled 方法，并向其传递一个布尔值，以指示组件应被禁用（false）还是启用（true）。例如：

```
JButton button = new JButton("Do It");
button.setEnabled(false);
```

当不应允许用户使用组件的功能时，禁用组件是个好主意。禁用组件的置灰外观表明，在当前情况下使用该组件是不合适的（实际上也是不可能的）。禁用组件不仅向用户传达哪些操作适当、哪些不适当，还能防止错误情况的发生。

**关键概念**
当组件的使用不合适时，应禁用该组件。

让我们看一个使用工具提示、助记符和禁用组件的示例。清单 11.8 中的程序展示了一个灯泡图像，并提供一个按钮来打开灯泡，以及一个按钮来关闭灯泡。

实际上，灯泡有两张图像：一张显示灯泡亮起，另一张显示灯泡熄灭。这些图像作为 ImageIcon 对象加载。用于显示图像的标签的 setIcon 方法用于根据当前状态设置适当的图像。此处理在清单 11.9 中显示的 LightBulbPanel 类中进行控制。

## 清单 11.8

```
//********************************************************
// LightBulb.java Author: Lewis/Loftus
// Demonstrates mnemonics and tool tips.
//********************************************************

import javax.swing.*;
import java.awt.*;

public class LightBulb
{
   // Sets up a frame that displays a light bulb image that can be
   // turned on and off.
   //---------------------------------------------------------
   public static void main (String[] args)
   {
      JFrame frame = new JFrame ("Light Bulb");
      frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

      LightBulbPanel bulb = new LightBulbPanel();
      LightBulbControls controls = new LightBulbControls (bulb);

      JPanel panel = new JPanel();
      panel.setBackground (Color.black);
      panel.setLayout (new BoxLayout(panel, BoxLayout.Y_AXIS));
      panel.add (Box.createRigidArea (new Dimension (0, 20)));
      panel.add (bulb);
      panel.add (Box.createRigidArea (new Dimension (0, 10)));
      panel.add (controls);
      panel.add (Box.createRigidArea (new Dimension (0, 10)));

      frame.getContentPane().add(panel);
      frame.pack();
      frame.setVisible(true);
   }
}
```

## 清单 11.8（续）

## 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_584_0.png)

## 清单 11.9

```
////////////////////////////////////////
// LightBulbPanel.java        Author: Lewis/Loftus
// //
// Represents the image for the LightBulb program.
////////////////////////////////////////

import javax.swing.*;
import java.awt.*;

public class LightBulbPanel extends JPanel
{
   private boolean on;
   private ImageIcon lightOn, lightOff;
   private JLabel imageLabel;

   //--------------------------------------------------
   //  Constructor: Sets up the images and the initial state.
   //--------------------------------------------------
   public LightBulbPanel()
{
    lightOn = new ImageIcon ("lightBulbOn.gif");
    lightOff = new ImageIcon ("lightBulbOff.gif");

    setBackground (Color.black);

    on = true;
    imageLabel = new JLabel (lightOff);
    add (imageLabel);
}

//----------------------------------------------
// Paints the panel using the appropriate image.
//----------------------------------------------
public void paintComponent (Graphics page)
{
    super.paintComponent(page);

    if (on)
        imageLabel.setIcon (lightOn);
    else
        imageLabel.setIcon (lightOff);
}

//----------------------------------------------
// Sets the status of the light bulb.
//----------------------------------------------
public void setOn (boolean lightBulbOn)
{
    on = lightBulbOn;
}
}
```

清单 11.10 中显示的 LightBulbControls 类是一个包含打开和关闭按钮的面板。这两个按钮都分配了工具提示，并且都使用助记符。此外，当其中一个按钮启用时，另一个按钮被禁用，反之亦然。当灯泡亮起时，没有理由启用“打开”按钮。同样，当灯泡熄灭时，没有理由启用“关闭”按钮。

![](img/1efaab5d34a978460f04ec9facb45c1a_585_0.png)

