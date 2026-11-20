

- a. 已定义原始迷宫。
- b. 进行一次测试，以查看是否已到达目标。
- c. 将一个位置标记为已尝试过。
- d. 进行一次测试，以查看是否已尝试过某个位置。

### SR 12.13 跟踪 MazeSearch 程序，以确定对方法 valid 的一系列调用（包括传递的参数值），如果原始迷宫如图所示，则会发生这些调用。

| a | b | c |
|---|---|---|
| 1 1 | 0 0 | 1 1 |
| 1 1 | 0 0 | 1 1 |
| 1 1 | 0 0 | 1 0 |

### SR 12.14 解释解决汉诺塔谜题的一般方法。它与递归有何关系？

### SR 12.15 对初始堆叠为 1 个磁盘的 SolveTowers 代码进行跟踪。对 moveTower 方法进行了多少次调用？对于初始堆叠为 2 个磁盘，进行了多少次调用？对于 3 个磁盘，进行了多少次调用？描述随着磁盘数量增加，对 moveTower 方法调用次数的规律。

## 12.4 图形中的递归

递归的概念在图像和图形中有多种用途。以下部分探讨了一些基于图像和图形的递归示例。

### 平铺图片

仔细查看清单 12.5 中所示 TiledPictures 小程序的显示。实际上，这组图像中有三个独特的图像。整个区域被分成四个相等的象限。右下角象限显示了一张世界图片（带有一个指示喜马拉雅山区域的圆圈）。左下角象限包含一张珠穆朗玛峰的图片。右上角象限是一张山羊的图片。

图片中有趣的部分是左上角象限。它包含整个拼贴画的副本，包括其自身。在这个较小的版本中，你可以看到三个简单的图片分别位于它们的三个象限中。同样，在左上角，图片被重复（包括其自身）。这种重复持续多个层级。它类似于你在另一面镜子的反射中看一面镜子时可以创造的效果。

### 清单 12.5

```java
/********************************************************************
// TiledPictures.java       Author: Lewis/Loftus
//
// Demonstrates the use of recursion.
//********************************************************************

import java.awt.*;
import javax.swing.JApplet;

public class TiledPictures extends JApplet
{
   private final int APPLET_WIDTH = 320;
   private final int APPLET_HEIGHT = 320;
   private final int MIN = 20;   // smallest picture size

   private Image world, everest, goat;

   //-----------------------------------------------------------------
   //  Loads the images.
   //-----------------------------------------------------------------
   public void init()
   {
      world = getImage (getDocumentBase(), "world.gif");
      everest = getImage (getDocumentBase(), "everest.gif");
      goat = getImage (getDocumentBase(), "goat.gif");

      setSize (APPLET_WIDTH, APPLET_HEIGHT);
   }

   //-----------------------------------------------------------------
   //  Draws the three images, then calls itself recursively.
   //-----------------------------------------------------------------
   public void drawPictures (int size, Graphics page)
   {
      page.drawImage (everest, 0, size/2, size/2, size/2, this);
      page.drawImage (goat, size/2, 0, size/2, size/2, this);
      page.drawImage (world, size/2, size/2, size/2, size/2, this);

      if (size > MIN)
         drawPictures (size/2, page);
   }

   //-----------------------------------------------------------------
   //  Performs the initial call to the drawPictures method.
   //-----------------------------------------------------------------
   public void paint (Graphics page)
   {
      drawPictures (APPLET_WIDTH, page);
   }
}
```

### 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_627_0.png)

使用递归可以非常轻松地创建这种视觉效果。小程序的 init 方法最初加载三个图像。然后 paint 方法调用 drawPictures 方法，该方法接受一个定义图像显示区域大小的参数。它使用 drawImage 方法绘制三个图像，带有将图像缩放到正确大小和位置的参数。然后递归调用 drawPictures 方法来绘制左上角象限。

在每次调用时，如果绘图区域足够大，则会再次调用 drawPictures 方法，使用较小的绘图区域。最终，绘图区域变得如此之小以至于不再执行递归调用。请注意，drawPictures 假设原点 (0, 0) 坐标是新图像的相对位置，无论其大小如何。

此问题中递归的基本情况指定了绘图区域的最小大小。因为每次都会减小大小，所以最终会达到基本情况并停止递归。这就是为什么在拼贴画的最小版本中，左上角是空的。

### 分形

> 关键概念
> 分形是以递归方式定义的几何形状。

分形是一种几何形状，可以由相同的图案在不同比例和方向下重复组成。分形的本质使其非常适合递归定义。近年来，对分形的兴趣大大增长，这很大程度上归功于出生于 1924 年的波兰数学家本诺瓦·曼德尔布罗特。他证明了分形在数学和自然界的许多地方都存在。计算机使得分形的生成和研究变得容易得多。在过去的四分之一世纪里，用分形创造的明亮、有趣的图像已被视为既是一种艺术形式，也是一种数学兴趣。

分形的一个特定例子称为科赫雪花，以瑞典数学家赫尔格·冯·科赫命名。它从一个等边三角形开始，该三角形被视为 1 阶科赫分形。更高阶的科赫分形是通过反复修改图形中的所有线段构建的。

要创建下一阶更高阶的科赫分形，图形中的每条线段都通过用两条线段组成的尖锐突起替换其中间三分之一来修改，每条线段的长度与被替换部分相同。相对于整个图形，任何线段上的突起始终指向外部。图 12.7 显示了几个阶数的科赫分形。随着阶数增加，图形开始看起来像一片雪花。

清单 12.6 中所示的小程序绘制了几个不同阶数的科赫雪花。小程序顶部的按钮允许用户增加和减少分形的阶数。每次按下按钮时，分形图像都会重新绘制。小程序充当按钮的监听器。

![](img/1efaab5d34a978460f04ec9facb45c1a_629_0.png)

### 图 12.7 科赫雪花的几个阶数

### 清单 12.6

```java
//********************************************************************
//  KochSnowflake.java       Author: Lewis/Loftus
//
//  Demonstrates the use of recursion.
//********************************************************************

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class KochSnowflake extends JApplet implements ActionListener
{
   private final int APPLET_WIDTH = 400;
   private final int APPLET_HEIGHT = 440;

   private final int MIN = 1, MAX = 9;

   private JButton increase, decrease;
   private JLabel titleLabel, orderLabel;
   private KochPanel drawing;
   private JPanel appletPanel, tools;

   //-----------------------------------------------------------------
   //  Sets up the components for the applet.
   //-----------------------------------------------------------------
   public void init()
   {
      tools = new JPanel ();
      tools.setLayout (new BoxLayout(tools, BoxLayout.X_AXIS));
      tools.setBackground (Color.yellow);
      tools.setOpaque (true);

      titleLabel = new JLabel ("The Koch Snowflake");
      titleLabel.setForeground (Color.black);

      increase = new JButton (new ImageIcon ("increase.gif"));
      increase.setPressedIcon (new ImageIcon ("increasePressed.gif"));
      increase.setMargin (new Insets (0, 0, 0, 0));
      increase.addActionListener (this);
      decrease = new JButton (new ImageIcon ("decrease.gif"));
      decrease.setPressedIcon (new ImageIcon ("decreasePressed.gif"));
      decrease.setMargin (new Insets (0, 0, 0, 0));
      decrease.addActionListener (this);

      orderLabel = new JLabel ("Order: 1");
      orderLabel.setForeground (Color.black);

      tools.add (titleLabel);
      tools.add (Box.createHorizontalStrut (20));
      tools.add (decrease);
      tools.add (increase);
      tools.add (Box.createHorizontalStrut (20));
      tools.add (orderLabel);

      drawing = new KochPanel (1);

      appletPanel = new JPanel ();
      appletPanel.add (tools);
      appletPanel.add (drawing);

      getContentPane ().add (appletPanel);

      setSize (APPLET_WIDTH, APPLET_HEIGHT);
   }
   //-------------------------------------------------
   // Determines which button was pushed, and sets the new order
   // if it is in range.
   //-------------------------------------------------
   public void actionPerformed (ActionEvent event)
   {
      int order = drawing.getOrder ();

      if (event.getSource () == increase)
         order++;
      else
         order--;
   }
}
```

