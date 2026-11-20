

## 自我复习问题（请参见附录 N 中的答案）

- SR 6.12 什么情况下会使用 for 循环而不是 while 循环？

- SR 6.13 以下代码片段产生什么输出？

```java
int value = 0;
for (int num = 10; num <= 40; num += 10)
{
    value = value + num;
}
System.out.println (value);
```

- SR 6.14 以下代码片段产生什么输出？

```java
int value = 0;
for (int num = 10; num < 40; num += 10)
{
    value = value + num;
}
System.out.println (value);
```

- SR 6.15 以下代码片段产生什么输出？

```java
int value = 6;
for (int num = 1; num <= value; num++)
{
    for (int i = 1; i <= (value - num); i++)
    System.out.print (" ");
    for (int i = 1; i <= ((2 * num) - 1); i++)
    System.out.print ("*");
    System.out.println ();
}
```

- SR 6.16 假设 die 是一个 Die 对象（如第 4.2 节所定义）。编写一个代码片段，将 die 掷 100 次并输出掷出的平均值。

## 6.5 使用循环和条件语句进行绘图

条件语句和循环大大增强了我们生成有趣图形的能力。

清单 6.5 中所示的 Bullseye 程序绘制了一个靶心图。绘图实际上发生在 BullseyePanel 类中，如清单 6.6 所示。BullseyePanel 类的 paintComponent 使用 if 语句在黑色和白色之间交替颜色。

请注意，每个环实际上是作为一个填充圆（宽度和长度相等的椭圆）绘制的。由于我们将圆一个接一个地绘制在上面，内部圆

### 清单 6.5

```java
//********************************************************************
// Bullseye.java       Author: Lewis/Loftus
//
// Demonstrates the use of loops to draw.
//********************************************************************

import javax.swing.JFrame;

public class Bullseye
{
   //-----------------------------------------------------------------
   //  Creates the main frame of the program.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      JFrame frame = new JFrame ("Bullseye");
      frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

      BullseyePanel panel = new BullseyePanel();

      frame.getContentPane().add(panel);
      frame.pack();
      frame.setVisible(true);
   }
}
```

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_310_0.png)

### 清单 6.6

```java
//********************************************************************
//  BullseyePanel.java       Author: Lewis/Loftus
//
//  Demonstrates the use of conditionals and loops to guide drawing.
//********************************************************************

import javax.swing.JPanel;
import java.awt.*;

public class BullseyePanel extends JPanel
{
   private final int MAX_WIDTH = 300, NUM_RINGS = 5, RING_WIDTH = 25;

   //-------------------------------------------------------------
   //  Sets up the bullseye panel.
   //-------------------------------------------------------------
   public BullseyePanel ()
   {
      setBackground (Color.cyan);
      setPreferredSize (new Dimension(300,300));
   }

   //-------------------------------------------------------------
   //  Paints a bullseye target.
   //-------------------------------------------------------------
   public void paintComponent (Graphics page)
   {
      super.paintComponent (page);

      int x = 0, y = 0, diameter = MAX_WIDTH;

      page.setColor (Color.white);

      for (int count = 0; count < NUM_RINGS; count++)
      {
         if (page.getColor() == Color.black)  // alternate colors
            page.setColor (Color.white);
         else
            page.setColor (Color.black);

         page.fillOval (x, y, diameter, diameter);
         diameter -= (2 * RING_WIDTH);
         x += RING_WIDTH;
         y += RING_WIDTH;
      }
      // Draw the red bullseye in the center
      page.setColor (Color.red);
      page.fillOval (x, y, diameter, diameter);
   }
}
```

覆盖较大圆的内部，从而形成环形效果。最后，绘制一个最终的红色圆作为靶心。

让我们看看另一个示例。清单 6.7 显示了 Boxes 类，它实例化并显示 BoxesPanel，如清单 6.8 所示。此程序的目的是在随机位置绘制几个随机大小的矩形。如果矩形的宽度低于某个厚度（5 像素），则该框填充黄色。如果高度小于相同的最小厚度，则该框填充绿色。否则，该框以白色绘制，不填充。

### 清单 6.7

```java
//********************************************************************
//  Boxes.java       Author: Lewis/Loftus
//
//  Demonstrates the use of loops to draw.
//********************************************************************

import javax.swing.JFrame;

public class Boxes
{
   //-----------------------------------------------------------------
   //  Creates the main frame of the program.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      JFrame frame = new JFrame ("Boxes");
      frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

      BoxesPanel panel1 = new BoxesPanel();
      frame.getContentPane().add(panel1);
      frame.pack();
      frame.setVisible(true);
   }
}
```

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_313_0.png)

### 清单 6.8

```java
//********************************************************************
//  BoxesPanel.java       Author: Lewis/Loftus
//
//  Demonstrates the use of conditionals and loops to guide drawing.
//********************************************************************
import javax.swing.JPanel;
import java.awt.*;
import java.util.Random;

public class BoxesPanel extends JPanel
{
    private final int NUM_BOXES = 50, THICKNESS = 5, MAX_SIDE = 50;
    private final int MAX_X = 350, MAX_Y = 250;
    private Random generator;

    //--------------------------------------------------
    //  Sets up the drawing panel.
    //--------------------------------------------------
    public BoxesPanel ()
    {
       generator = new Random();

       setBackground (Color.black);
       setPreferredSize (new Dimension(400, 300));
    }

    //--------------------------------------------------
    //  Paints boxes of random width and height in a random location.
    //  Narrow or short boxes are highlighted with a fill color.
    //--------------------------------------------------
    public void paintComponent(Graphics page)
    {
       super.paintComponent (page);

       int x, y, width, height;

       for (int count = 0; count < NUM_BOXES; count++)
       {
          x = generator.nextInt(MAX_X) + 1;
          y = generator.nextInt(MAX_Y) + 1;

          width = generator.nextInt(MAX_SIDE) + 1;
          height = generator.nextInt(MAX_SIDE) + 1;

          if (width <= THICKNESS) // check for narrow box
          {
             page.setColor (Color.yellow);
             page.fillRect (x, y, width, height);
          }
          else
             if (height <= THICKNESS) // check for short box
             {
                page.setColor (Color.green);
                page.fillRect (x, y, width, height);
             }
             else
             {
                page.setColor (Color.white);
                page.drawRect (x, y, width, height);
             }
       }
    }
}
```

## 6.6 对话框

称为对话框的组件可帮助协助 GUI 处理。_对话框_ 是一个图形窗口，弹出在当前任何活动窗口之上，以便用户可以与其交互。对话框可以服务于各种目的，例如传达某些信息、确认操作或允许用户输入某些信息。通常，对话框有一个单一的目的，用户与其的交互是简短的。

### 关键概念

对话框是一个弹出窗口，允许进行简短、特定的用户交互，以提供所需信息或验证操作。

Java 类库的 Swing 包包含一个名为 JOptionPane 的类，它简化了基本对话框的创建和使用。图 6.3 列出了 JOptionPane 的一些方法。

| 方法 | 描述 |
|---|---|
| `static String showInputDialog (Object msg)` | 显示一个包含指定消息和输入文本字段的对话框。将返回文本字段的内容。 |
| `static int showConfirmDialog (Component parent, Object msg)` | 显示一个包含指定消息和是/否按钮选项的对话框。如果父组件为 null，则对话框居中于屏幕。 |
| `static void showMessageDialog (Component parent, Object msg)` | 显示一个包含指定消息的对话框。如果父组件为 null，则对话框居中于屏幕。 |

图 6.3 JOptionPane 类的一些方法

