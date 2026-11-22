

## 表 1：解释 AWT 包中值得注意的类

| 类 | 描述 |
| --- | --- |
| Panel | 为 Windows 应用程序创建一个面板。 |
| Window | 提供 Windows 应用程序可以附加其他组件（包括其他面板）的容器。Window 类是 Container 类的子类。 |
| Frame | 为 Windows 应用程序创建一个框架。 |

现在，让我们在以下小节中更详细地描述这些类。

## 探索 Component 类

Component 类是 java.awt 包的基类，所有可视组件均基于此类。例如，Button 类直接派生自 Component 类。Component 类包含许多用于创建基于 GUI 的应用程序的方法。表 2 列出了 Component 类中可用的值得注意的方法：

## 表 2：讨论 Component 类中值得注意的方法

| 方法 | 描述 |
| --- | --- |
| Font getFont() | 返回组件文本的字体。 |
| void setFont(Font ft) | 为组件文本设置指定字体。 |
| Color getForeground() | 返回组件的前景色。 |
| void setForeground(Color c) | 设置组件的前景色。 |
| Color getBackground() | 返回组件的背景色。 |
| void setBackground(Color c) | 设置组件的背景色。 |
| String getName() | 返回组件的名称。 |
| void setName(String name) | 为组件设置新名称。 |
| int getHeight() | 以整数值返回组件的高度（像素）。 |
| int getWidth() | 以整数值返回组件的宽度（像素）。 |
| Dimension getSize() | 返回组件的大小。 |
| int getX() | 返回组件的当前 x 坐标。 |
| int getY() | 返回组件的当前 y 坐标。 |
| Point getLocation() | 以点的形式返回组件的位置。 |
| void setLocation(int x, int y) | 根据指定的 x 和 y 坐标，将组件设置在新位置。 |
| void setSize(int width, int height) | 根据指定的宽度和高度设置组件大小。 |
| void setVisible(boolean b) | 设置组件的可见性，即如果参数 b 设置为 true，则组件可见；否则，它被隐藏。 |

| 方法 | 描述 |
| --- | --- |
| void setEnabled(boolean b) | 如果参数 b 设置为 true，则启用组件；否则，组件被禁用。 |
| void setBounds(int x, int y, int w, int h) | 在矩形边界内设置组件。setBounds() 方法的 x 和 y 参数设置矩形的 x 和 y 坐标，w 和 h 参数设置宽度和高度。 |

接下来，让我们讨论 Container 类。

## 探索 Container 类

通用 AWT 容器对象是包含其他 AWT 组件的组件。添加到容器中的组件会在列表中跟踪。列表的顺序定义了容器内组件的前后堆叠顺序。当组件添加到容器中且 add() 方法中未指定索引时，要在指定位置追加组件，它会被添加到列表末尾。Container 类是一个抽象类，无法实例化，其某些方法必须由其子类实现。表 3 列出了 Container 类的值得注意的方法：

| 方法 | 描述 |
| --- | --- |
| Component add(Component comp) | 将作为参数传递的组件追加到容器末尾。 |
| Component add(Component comp, int index) | 将作为参数传递的组件追加到容器中的指定位置。 |
| Component getComponent(int x, int y) | 检索具有 x 和 y 坐标的组件。 |
| void remove(int index) | 从容器中删除由索引指定的组件。 |
| LayoutManager getLayout() | 获取容器的布局管理器。 |
| void setFont(Font f) | 设置容器文本的字体。 |
| void setLayout(LayoutManager l) | 设置容器的布局。 |
| void update(Graphics g) | 更新容器。 |

让我们在以下小节中讨论 Panel、Window 和 Frame 类。

## 探索 Panel 类

Panel 类是 Container 类的子类，也是 Applet 类的父类。面板充当附加其他组件或面板的容器。您可以向面板窗口添加标题栏、菜单栏或边框。当小程序的屏幕输出在浏览器中显示时，屏幕输出会出现在应用程序中提供的 Panel 对象上。此外，由于没有标题栏、菜单栏或边框，因此当小程序在浏览器中运行时，您看不到这些项目。但是，当使用小程序查看器运行小程序时，小程序查看器会显示标题栏和边框。您可以使用 add() 方法将按钮和复选框等其他组件添加到 Panel 对象。添加这些组件后，您可以使用 Component 类的各种方法（例如 setLocation()、setSize() 或 setBounds()）对其进行定位和调整大小。

## 探索 Window 类

Window 类是 Container 类的子类。Window 类的对象是没有菜单栏或边框的顶级窗口。WindowAdapter 类或 WindowListener 接口响应 Window 对象的事件，例如 WINDOW_OPENED 和 WINDOW_CLOSED。您应该创建 Frame 类的对象，而不是创建 Window 类的实例。Frame 类是 Window 类的子类，Frame 类对象提供带有标题栏的普通窗口。

## 探索 Frame 类

由于 Frame 类是 Window 类的子类且包含标题栏和边框，因此当您在小程序中创建 Frame 类的对象时，执行期间会显示一条警告消息。

框架窗口的默认布局是 BorderLayout。框架窗口会生成事件，例如 WINDOW_OPENED、WINDOW_CLOSED、WINDOW_ACTIVATED 和 WINDOW_DEACTIVATED。

既然您已熟悉 java.awt 包中的各种类，让我们学习如何创建框架窗口并设置其各种属性以显示、隐藏和关闭窗口。

## A.2 使用 AWT 框架

在本节中，您将学习如何使用 AWT API 创建框架窗口。根据用户的要求，Windows 应用程序可能包含多个组件，例如窗口、文本框、复选框和按钮。所有这些 AWT 组件都可以添加到窗口中。

现在，让我们使用 java.awt 包在 Windows 应用程序中创建一个框架。为此，将执行以下高级步骤：

- 创建 Frame 窗口
- 隐藏和显示 Frame 窗口
- 设置 Frame 窗口的标题
- 关闭 Frame 窗口

现在，让我们逐一执行这些步骤。

## 创建 Frame 窗口

框架窗口是通过扩展 Frame 类的功能来创建的。此窗口具有标题栏、菜单栏、边框以及调整大小选项（例如最小化、最大化和关闭）。但是，在创建框架窗口之前，让我们先列出有助于创建框架窗口的 Frame 类值得注意的构造函数，如表 4 所示：

| 构造函数 | 描述 |
| --- | --- |
| Frame() | 创建不带标题的框架窗口。 |
| Frame(String str) | 创建带有指定标题的框架窗口。 |

表 5 列出了 Frame 类的值得注意的方法：

| 方法 | 描述 |
| --- | --- |
| String getTitle() | 返回框架窗口的标题。 |
| boolean isResizable() | 如果框架窗口可调整大小，则返回 true；否则，该方法返回 false。默认情况下，所有框架窗口均可调整大小。 |
| void setSize(int w, int h) | 根据传递的参数为框架窗口指定新大小。 |
| void remove(MenuComponent m) | 从框架窗口中删除指定的菜单组件。 |
| void setMenuBar(MenuBar m) | 为框架窗口设置菜单栏。 |
| void setResizable(boolean resize) | 根据 resize 参数将值设置为 true 或 false。如果参数设置为 true，则用户可以调整框架窗口的大小；否则，则不能。 |
| void setTitle(String str) | 为框架窗口设置标题。 |
| void setVisible(boolean vb) | 根据 vb 参数将值设置为 true 或 false。如果 vb 参数设置为 true，则框架窗口可见；否则，不可见。 |

清单 1 显示了在 DemoFrame.java 文件中创建框架窗口（您可以在 CD 的 codeAppendix A 文件夹中找到 DemoFrame.java 文件）：

### 清单 1：创建框架窗口

```
import java.awt.*;
class DemoFrame extends Frame
{
   public static void main (String args[]) {
      DemoFrame f = new DemoFrame();
      f.setSize (300,300);
   }
}
```

在清单 1 中，首先导入 java.awt 包以使用其类和方法，然后创建 DemoFrame 类，该类扩展 Frame 类以使用其功能。在 main() 方法中，您创建 DemoFrame 类的对象，并使用 setSize() 方法设置框架窗口的大小。图 1 显示了清单 1 的输出：

