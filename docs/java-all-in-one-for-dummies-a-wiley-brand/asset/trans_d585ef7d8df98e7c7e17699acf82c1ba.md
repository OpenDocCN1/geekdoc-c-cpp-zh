

当前的描边、颜色、平移和旋转应用于绘制的文本，也应用于你通过 setFont 方法指定的当前字体。此方法接受一个 Font 对象，如下所示：

```
g2.setFont( new Font( "Times New Roman", Font.PLAIN, 36 ) );
```

此处将字体设置为 36 磅 Times New Roman。有关创建字体的更多信息，请参阅第 IX 篇 第 1 章。

## 让用户在组件上绘图

在许多应用程序中，你需要让用户直接在面板上涂鸦。为此，你需要创建监听鼠标事件（如单击、拖动或基本移动）的监听器。然后，你需要将这些监听器与 paint 方法协调，以便用户生成的鼠标事件转换为在组件上绘制的形状。

监听鼠标事件涉及两个接口。第一个是 MouseListener，当用户单击鼠标按钮或将鼠标移入或移出组件时，会调用它提供的几个方法。第二个是 MouseMotionListener，当用户移动或拖动鼠标时，会调用它提供的方法。表 2-4 列出了这两个接口的方法，以及提供鼠标事件详细信息的 MouseEvent 接口。

| MouseListener 方法 | 描述 |
| :--- | :--- |
| void mouseClicked(MouseEvent e) | 用户单击了鼠标按钮。 |
| void mouseEntered(MouseEvent e) | 鼠标进入了组件。 |
| void mouseExited(MouseEvent e) | 鼠标退出了组件。 |
| void mousePressed(MouseEvent e) | 用户按下了鼠标按钮。 |
| void mouseReleased(MouseEvent e) | 用户释放了鼠标按钮。 |
| MouseMotionListener 方法 | 描述 |
| void mouseMoved(MouseEvent e) | 用户在未按下按钮的情况下移动了鼠标。 |
| void mouseDragged(MouseEvent e) | 用户在按住按钮的同时移动了鼠标。 |

| MouseEvent 方法 | 描述 |
| :--- | :--- |
| int getButton() | 此方法获取已单击、按下或释放的鼠标按钮。结果可以是 BUTTON1、BUTTON2、BUTTON3 或 NOBUTTON。 |
| int getClickCount() | 此方法获取点击次数，以确定用户是双击还是三击。 |
| Point getPoint() | 此方法将鼠标位置作为 Point 对象获取。 |
| int getX() | 此方法获取 x 位置。 |
| int getY() | 此方法获取 y 位置。 |

请注意，MouseListener 和 MouseMotionListener 接口都有相应的适配器类，分别名为 MouseAdapter 和 MouseMotionAdapter。如果你使用其中一个或两个适配器类，只需重写你想要响应的事件的方法。（有关适配器类和监听器的更多信息，请参阅第 VI 篇 第 2 章。）

要了解如何使用鼠标事件创建允许用户在屏幕上绘图的程序，请看一个允许用户绘制矩形的简单程序。该程序使用的基本技术大致如下：

- 当用户按下鼠标按钮时，记录位置作为要绘制的矩形的起始点。

- 检测到鼠标移动时，记录鼠标位置并调用 repaint 强制重绘组件。然后，在 paint 方法中，从原始起始位置到当前鼠标位置绘制一个临时矩形，以便在用户绘制矩形时提供视觉提示。该矩形使用浅灰色线条绘制且不填充。每次用户移动鼠标时，此矩形都会根据当前鼠标位置重新绘制。结果，矩形会随着鼠标移动而看起来在增长和收缩。

- 当用户释放鼠标按钮时，使用原始起始位置和释放按钮时的鼠标位置创建一个新的 Rectangle2D.Float 对象。然后将矩形添加到 Shape 对象的 ArrayList 中，并调用 repaint 强制重绘组件。此代码会导致 ArrayList 中的所有矩形按用户创建的顺序绘制。

- 当用户释放鼠标按钮时，还要清除用户绘制矩形时保存的两个鼠标位置。这样，paint 方法就知道不要绘制临时矩形。

在深入代码之前，了解关于此程序的几点其他信息：

- 使用 Rectangle2D 类创建的矩形始终使用左上角的 (x, y) 坐标、宽度和高度来指定。但是，用户并不总是从左上角开始绘制矩形。他们可能按下鼠标按钮来锚定矩形，然后将鼠标向上和向左移动，这样原始位置就是右下角而不是左上角。为了便于此操作，程序包含一个辅助方法，该方法从标记对角的任意两个点创建矩形。该方法使用这些点来确定左上角的位置以及宽度和高度。

- 为了使矩形在视觉上更有趣，程序使用一个数组为每个矩形填充不同的颜色。此外，每个矩形都以 50% 的透明度填充，以便下面的矩形可见。

- 组件表面还显示了使用 Line2D 形状绘制的网格。

图 2-4 显示了用户绘制多个矩形后该程序的运行情况。清单 2-3 提供了该程序的完整代码。

![](img/a7a3ea72276c112c1453bb006c12f3e8_872_0.png)

## 清单 2-3：DrawingBoard 程序

```
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.awt.geom.*;
import java.util.*;
```

```
public class DrawingBoard extends JFrame
{
public static void main(String [] args)
{
new DrawingBoard();
}
```

```
public DrawingBoard()
{
this.setSize(100, 300);
this.setTitle("The Drawing Board");
this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
this.add(new PaintSurface(), BorderLayout.CENTER);
this.setVisible(true);
}
```

```
private class PaintSurface extends JComponent
{
ArrayList<Shape> shapes = new ArrayList<Shape>();
Point startDrag, endDrag;
```

```
public PaintSurface()
{
this.addMouseListener(new MouseAdapter()
{
public void mousePressed(MouseEvent e)
{
startDrag = new Point(e.getX(), e.getY());
endDrag = startDrag;
repaint();
}
});
```

```
public void mouseReleased(MouseEvent e)
{
Shape r = makeRectangle(
startDrag.x, startDrag.y,
e.getX(), e.getY());
shapes.add(r);
startDrag = null;
endDrag = null;
repaint();
});
```

```
this.addMouseMotionListener(new MouseMotionAdapter()
{
public void mouseDragged(MouseEvent e)
{
endDrag = new Point(e.getX(), e.getY());
repaint();
}
});
```

```
public void paint(Graphics g)
{
Graphics2D g2 = (Graphics2D)g;
// turn on antialiasing
g2.setRenderingHint(
RenderingHints.KEY_ANTIALIASING,
RenderingHints.VALUE_ANTIALIAS_ON);

// draw background grid
g2.setPaint(Color.LIGHT_GRAY);
for (int i = 0; i < getSize().width; i += 10)
{
    Shape line = new Line2D.Float(
        i, 0, i, getSize().height);
    g2.draw(line);
}

for (int i = 0; i < getSize().height; i += 10)
{
    Shape line = new Line2D.Float(
        0, i, getSize().width, i);
    g2.draw(line);
}

// draw the shapes
Color[] colors = {Color.RED, Color.BLUE,
    Color.PINK, Color.YELLOW,
    Color.MAGENTA, Color.CYAN };
int colorIndex = 0;

g2.setStroke(new BasicStroke(2));
g2.setComposite(AlphaComposite.getInstance(
    AlphaComposite.SRC_OVER, 0.50f));

for (Shape s : shapes)
{
    g2.setPaint(Color.BLACK);
    g2.draw(s);
    g2.setPaint(colors[colorIndex++%6]);
    g2.fill(s);
}

// paint the temporary rectangle
if (startDrag != null && endDrag != null)
{
    g2.setPaint(Color.LIGHT_GRAY);
    Shape r = makeRectangle(
        startDrag.x, startDrag.y,
        endDrag.x, endDrag.y);
    g2.draw(r);
}

private Rectangle2D.Float makeRectangle(
    int x1, int y1, int x2, int y2)
{
    int x = Math.min(x1, x2);
    int y = Math.min(y1, y2);
    int width = Math.abs(x1 - x2);
    int height = Math.abs(y1 - y2);
    return new Rectangle2D.Float(
        x, y, width, height);
}
}
}
```

