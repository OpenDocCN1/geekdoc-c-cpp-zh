

要将所有内容整合在一起，下面是一个完整的应用程序，用于在框架中显示 HalfDome.jpg 图像：

```
import javax.swing.*;

public class PictureApp extends JFrame
{
    public static void main(String [] args)
    {
        new PictureApp();
    }

    public PictureApp()
    {
        this.setTitle("Picture Application");
        this.setDefaultCloseOperation(
            JFrame.EXIT_ON_CLOSE);
        JPanel panel = new JPanel();
        ImageIcon pic = new ImageIcon("HalfDome.jpg");
        panel.add(new JLabel(pic));
        this.add(panel);
        this.pack();
        this.setVisible(true);
    }
}
```

图 3-1 显示了运行此程序时显示的框架。

![](img/a7a3ea72276c112c1453bb006c12f3e8_881_0.png)

虽然本示例展示了如何显示大型 JPEG 文件，但 ImageIcon 类也常用于将较小的 GIF 图像作为各种按钮的图标附加上去。要做到这一点，只需将 ImageIcon 对象传递给按钮构造函数即可。

以下代码生成页边距中显示的按钮：

```
JButton openButton;
ImageIcon openIcon = new ImageIcon("OpenIcon.gif");
openButton = new JButton(openIcon);
```

你也可以创建同时包含文本和图标的按钮。我使用以下代码创建了页边距中显示的按钮：

```
openButton = new JButton("Open", openIcon);
```

## 在小应用程序中使用 ImageIcon

如果程序是一个小应用程序，请使用 URL 而不是文件名来标识图像文件。唯一的诀窍是想出如何获取与小应用程序本身位于同一位置的文件的 URL。要做到这一点，你可以使用这个奇怪但有效的咒语：

```
URL url = PictureApplet.class.getResource("HalfDome.jpg");
```

在这里，你使用定义小应用程序的类（在此例中为 PictureApplet）的 class 属性来获取其 Class 对象，然后调用 getResource 方法，该方法返回指定文件的 URL 对象。获得图像文件的 URL 后，你可以从中创建一个 ImageIcon，如下所示：

```
pic = new ImageIcon(url);
```

然后，你可以在标签或按钮组件中使用 ImageIcon 对象，也可以使用 getImage 方法获取底层 Image 对象，以便直接将其绘制到屏幕上。

## 使用 Image 类

如果要将图像直接绘制到图形上下文中（例如，从面板的 paintComponent 方法），则需要使用 Image 类来表示图像。你希望在面板构造函数中创建 Image 对象，但在 paintComponent 方法中绘制它。因此，你需要将引用图像的变量声明为实例变量，以便可以从构造函数和 paintComponent 方法中引用它。实例变量的声明大致如下：

```
Image img;
```

表 3-2 列出了用于处理 Image 对象的类中最重要的构造函数和方法。我将在以下部分中描述这些构造函数和方法。

表 3-2 用于处理 Image 对象的类

| Image 类方法和字段 | 描述 |
|---|---|
| `Image getScaledInstance(int x, int y, int hints)` | 获取根据 x 和 y 参数缩放的 Image 对象。如果 x 或 y 为负数，则保留图像的宽高比。hints 参数可以是以下字段之一：DEFAULT、SPEED 或 SMOOTH。 |
| `int SCALE_DEFAULT` | 获取表示默认缩放方法的常量。 |
| `int SCALE_SPEED` | 获取表示偏好速度而非平滑度的缩放方法的常量。 |
| `int SCALE_SMOOTH` | 获取表示偏好平滑度而非速度的缩放方法的常量。 |
| **Toolkit 类方法** | **描述** |
| `static Toolkit getDefaultToolkit()` | 获取 Toolkit 对象。 |
| `Image getImage(String filename)` | 从指定文件名获取 Image 对象。 |
| **Graphics 类方法** | **描述** |
| `void drawImage(Image img, int x, int y, ImageObserver observer)` | 在 x 和 y 参数指示的位置绘制指定图像。observer 参数指定监听图像更新事件的对象。 |
| `void drawImage(Image img, int x, int y, int width, int height, ImageObserver observer)` | 在 x 和 y 参数指示的位置绘制指定图像，并使用 width 和 height 参数指定的大小。observer 参数指定监听图像更新事件的对象。 |

## 创建 Image 对象

Image 是一个抽象类，因此没有方便的构造函数可用于从文件或 URL 创建图像。不过，你可以用两种相当简单的方法从文件创建 Image 对象：使用本章前面“使用 ImageIcon 类”部分中的 ImageIcon 类，或使用 Toolkit 类。

要从 ImageIcon 对象创建图像，你首先需要像前一节中所述那样创建一个 ImageIcon 对象。然后，你可以使用 getImage 方法从 ImageIcon 中提取 Image，如下例所示：

```
ImageIcon picIcon = new ImageIcon("c:\\HalfDome.jpg");
Image picImage = picIcon.getImage();
```

你希望将此代码放在面板构造函数中，以便仅执行一次。

要使用 Toolkit 类的 getImage 方法，首先使用静态 getDefaultToolkit 方法获取 Toolkit 对象，然后调用 getImage 从文件加载图像，如下例所示：

```
Toolkit kit = Toolkit.getDefaultToolkit();
img = kit.getImage("HalfDome.jpg");
```

同样，此代码放在面板构造函数中，以便在需要绘制图像时不会重新加载图像。

如果你加载单个小图像，两种技术都合适。如果你加载大量图像或大图像，Toolkit 技术是更好的选择，原因有二：它不会强制你创建一堆不必要的 ImageIcon 对象，并且在整个图像加载完成之前不会占用应用程序。

![](img/a7a3ea72276c112c1453bb006c12f3e8_884_0.png)

## 绘制 Image 对象

加载图像并创建 Image 对象后，你可以通过在 paint 方法中添加代码来绘制它，如下所示：

```
g.drawImage(img, 0, 0, this);
```

drawImage 方法接受四个参数。前三个参数很容易理解：即要绘制的图像以及你希望图像出现的 x 和 y 坐标。第四个参数是实现 ImageObserver 接口的对象。该接口包含一个名为 imageUpdate 的方法，每当图像状态发生变化时都会调用该方法。对于小图像或从本地文件加载图像的应用程序，此方法可能只被调用一次：即在图像加载完成时。如果你通过 Internet 加载大图像（例如在小应用程序中），则每当接收到一块图像数据时，都可能会调用 imageUpdate 方法。

幸运的是，所有 Swing 组件（包括 JPanel）都实现了 ImageObserver 接口，并且它们对 imageUpdate 方法的默认实现只是调用 repaint。该方法反过来调用 paint 方法，因此图像会自动重新绘制。

## 缩放选项

将图像放置在固定大小的矩形中可能会扭曲图像的外观。假设你在 200 x 200 区域中显示原始大小为 400 x 600 的图像。该图像的宽度是原始宽度的一半，但高度只有原始高度的三分之一，使所有元素看起来都矮胖。缩放图像的更好方法是调用图像的 getScaledInstance 方法，如下所示：

```
img = img.getScaledInstance
(200, -1, Image.
SCALE_DEFAULT);
```

此方法的前两个参数指定所需的宽度和高度。如果将其中一个参数设置为负值，getScaledInstance 方法将在保留原始图像宽高比的同时计算适当的值。第三个参数是一个常量，指示要使用的缩放方法。你最常用的三个选项是 SCALE_DEFAULT（使用默认方法）、SCALE_SPEED（偏好速度而非平滑度）和 SCALE_SMOOTH（偏好平滑度而非速度）。

drawImage 方法的另一种形式允许你设置希望绘制图像的大小，如下所示：

```
g.drawImage(img, 0, 0, 200, 200, this);
```

在这里，图像在面板左上角开始的 200 x 200 像素矩形中绘制。

## 查看 Image 示例

为了展示前两个部分中介绍的元素如何协同工作，清单 3-1 显示了一个完整程序，该程序使用 Image 类在面板中显示图像。

为了增加一些趣味性，此应用程序使用 JFileChooser 对话框让用户选择要显示的图像，如图 3-2 所示。文件选择器包含一个过滤器，因此仅列出 JPEG、GIF 和 PNG 文件。有关 JFileChooser 类的更多信息，请参见第 VIII 编 第 1 章。

