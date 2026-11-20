

### 清单 10.13 续

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_548_0.png)

调用 showOpenDialog 方法时，将显示文件选择器对话框。它会自动显示特定目录中包含的文件列表。用户可以使用对话框上的控件导航到其他目录、更改文件的查看方式，并指定显示哪些类型的文件。

showOpenDialog 方法返回一个表示操作状态的整数，可以与 JFileChooser 类中定义的常量进行比对。在本程序中，如果未选择文件（例如按下了取消按钮），则在文本区域中显示一条默认消息。如果用户选择了文件，则将打开该文件，并使用 Scanner 类读取其内容。请注意，本程序假设所选文件包含文本。它不捕获任何异常，因此如果用户选择了不合适的文件，程序将在抛出异常时终止。

文本区域组件由 JTextArea 类定义。在本程序中，我们向其构造函数传递两个参数，指定文本区域应显示的字符数（行数和列数）。要显示的文本通过 setText 方法设置。

文本区域组件（如文本字段）可以设置为可编辑或不可编辑。用户可以单击文本区域并使用键盘输入来更改可编辑文本区域的内容。如果文本区域不可编辑，则仅用于显示文本。默认情况下，JTextArea 组件是可编辑的。

JFileChooser 组件使得允许用户指定要使用的特定文件变得容易。下一节将讨论另一种专用对话框——允许用户选择颜色的对话框。

## 10.9 颜色选择器

在许多情况下，我们可能希望让程序用户能够选择颜色。我们可以用多种方式实现这一点。例如，可以使用一组单选按钮提供颜色列表。然而，鉴于可用颜色种类繁多，拥有一种更简单、更灵活的技术来完成这项常见任务是件好事。一种专用对话框，通常称为颜色选择器，是一种用于实现此目的的图形组件。

> **关键概念**
> 颜色选择器允许用户从调色板中选择颜色或使用 RGB 值。

JColorChooser 类表示颜色选择器。它可以用于显示一个对话框，让用户从此为此目的呈现的调色板中点击所选颜色。用户也可以使用 RGB 值或其他颜色表示技术来指定颜色。

清单 10.14 中所示的程序使用颜色选择器对话框来指定在单独框架中显示的面板的颜色。

选择颜色后，新颜色将在主框架中显示，并使用另一个对话框（此对话框是使用第 6 章讨论的 JOptionPane 创建的）来确定用户是否想再次更改颜色。如果是，将显示另一个颜色选择器对话框。只要用户愿意，此循环可以继续。

调用 JColorChooser 类的静态 showDialog 方法会导致颜色选择器对话框出现。该方法的参数指定对话框的父组件、对话框框中显示的标题以及颜色选择器中显示的初始颜色。通过使用变量 shade 作为第三个参数，颜色选择器首次出现时最初显示的颜色将与面板的当前颜色一致。

### 清单 10.14

```java
// ********************************************************
// DisplayColor.java       Author: Lewis/Loftus
//
// Demonstrates the use of a color chooser.
// ********************************************************

import javax.swing.*;
import java.awt.*;

public class DisplayColor
{
   // Presents a frame with a colored panel, then allows the user
   // to change the color multiple times using a color chooser.
   //
   public static void main (String[] args)
   {
      JFrame frame = new JFrame ("Display Color");
      frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

      JPanel colorPanel = new JPanel();
      colorPanel.setBackground (Color.white);
      colorPanel.setPreferredSize (new Dimension (300, 100));

      frame.getContentPane().add (colorPanel);
      frame.pack();
      frame.setVisible(true);

      Color shade = Color.white;
      int again;

      do
      {
         shade = JColorChooser.showDialog (frame, "Pick a Color!",
                                           shade);

         colorPanel.setBackground (shade);

         again = JOptionPane.showConfirmDialog (null,
                                                "Display another color?");
      } while (again == JOptionPane.YES_OPTION);
   }
}
```

### 清单 10.14 续

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_551_0.png)

## 10.10 滑块

滑块是一个允许用户指定有界范围内数值的组件。滑块可以垂直或水平显示，并可以带有可选的刻度标记和标签，指示值的范围。

> **关键概念**
> 滑块允许用户指定有界范围内的数值。

清单 10.15 中显示了一个名为 SlideColor 的程序。从某种意义上说，这个程序是对上一节中 DisplayColor 程序的改进，因为它允许用户不断更改显示的颜色，而无需每次都使用颜色选择器。该程序展示了三个滑块，用于控制颜色的 RGB 分量。由滑块值指定的颜色显示在滑块右侧的一个正方形中。

清单 10.16 中显示的 SlideColorPanel 类是一个用于显示三个滑块的面板。每个滑块都是从 JSlider 类创建的，该类接受四个参数。第一个参数使用两个 JSlider 常量之一（HORIZONTAL 或 VERTICAL）来确定滑块的方向。第二个和第三个参数指定滑块的最大值和最小值，示例中每个滑块均设置为 0 和 255。JSlider 的最后一个参数

### 清单 10.15

```java
//********************************************************
// SlideColor.java Author: Lewis/Loftus
// Demonstrates the use of slider components.
//********************************************************

import java.awt.*;
import javax.swing.*;

public class SlideColor
{
   //-----------------------------------------------------
   // Presents a frame with a control panel and a panel that
   // changes color as the sliders are adjusted.
   //-----------------------------------------------------
   public static void main (String[] args)
   {
      JFrame frame = new JFrame ("Slide Colors");
      frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

      frame.getContentPane().add(new SlideColorPanel());

      frame.pack();
      frame.setVisible(true);
   }
}
```

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_552_0.png)

### 清单 10.16

```java
//********************************************************************************
// SlideColorPanel.java  Author: Lewis/Loftus
// Represents the slider control panel for the SlideColor program.
//********************************************************************************

import java.awt.*;
import javax.swing.*;
import javax.swing.event.*;

public class SlideColorPanel extends JPanel
{
   private JPanel controls, colorPanel;
   private JSlider rSlider, gSlider, bSlider;
   private JLabel rLabel, gLabel, bLabel;

   //--------------------------------------------------------------
   // Sets up the sliders and their labels, aligning them along
   // their left edge using a box layout.
   //--------------------------------------------------------------
   public SlideColorPanel()
   {
      rSlider = new JSlider (JSlider.HORIZONTAL, 0, 255, 0);
      rSlider.setMajorTickSpacing (50);
      rSlider.setMinorTickSpacing (10);
      rSlider.setPaintTicks (true);
      rSlider.setPaintLabels (true);
      rSlider.setAlignmentX (Component.LEFT_ALIGNMENT);

      gSlider = new JSlider (JSlider.HORIZONTAL, 0, 255, 0);
      gSlider.setMajorTickSpacing (50);
      gSlider.setMinorTickSpacing (10);
      gSlider.setPaintTicks (true);
      gSlider.setPaintLabels (true);
      gSlider.setAlignmentX (Component.LEFT_ALIGNMENT);

      bSlider = new JSlider (JSlider.HORIZONTAL, 0, 255, 0);
      bSlider.setMajorTickSpacing (50);
      bSlider.setMinorTickSpacing (10);
      bSlider.setPaintTicks (true);
      bSlider.setPaintLabels (true);
      bSlider.setAlignmentX (Component.LEFT_ALIGNMENT);
```

