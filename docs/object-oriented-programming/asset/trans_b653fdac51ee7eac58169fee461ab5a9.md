
当您想要添加新功能时，请使用表 22 中描述的方法，例如在状态窗口中显示消息，在小应用程序中播放音频片段。现在，您将创建一个小应用程序。创建小应用程序的步骤如下：

- 1. 要创建小应用程序，首先导入两个包（java.applet.* 和 java.awt.*），然后扩展 Applet 类。以下代码片段声明了一个名为 HelloApplet 的小应用程序：

```java
import java.applet.*;
import java.awt.*;
public class HelloApplet extends Applet { ... }
```

- 2. 在 HelloApplet 小应用程序中传递 Graphics 类的对象来调用 paint() 方法，如以下代码片段所示：

```java
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet {
public void paint(Graphics g) { }
}
```

- 3. 在 paint() 方法的主体中调用 drawString() 方法以在小应用程序中显示消息，如以下代码片段所示：

```java
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet {
public void paint(Graphics g) {
g.drawString("Hello from Java!", 60, 100);
}
}
```

- 4. 将文件另存为 D:\\codes\\Appendix A 位置下的 HelloApplet.java，并使用命令提示符中的 javac 命令对其进行编译。以下命令行显示如何从命令提示符编译 HelloApplet 小应用程序：

```
D:\\code\\Appendix A>javac HelloApplet.java
```

编译 HelloApplet.java 文件后，您将在同一位置（D:\\code\\Appendix A）获得 HelloApplet.class 文件。

- 5. 创建一个名为 HelloApplet.html 的 HTML 文件（位于 D:\\code\\Appendix A 位置），并编写以下代码片段中提供的代码：

```html
<APPLET
CODE=HelloApplet.class
WIDTH=300
HEIGHT=200 >
</APPLET>
```

在前面的代码片段中，<applet> 标签在宽度为 300 点、高度为 200 点的窗口中加载 HelloApplet 小应用程序。

- 6. 现在，使用命令提示符中的 appletviewer 命令执行 HelloApplet 小应用程序，如以下命令行所示：

```
D:\code\Appendix A>appletviewer HelloApplet.html
```

HelloApplet 小应用程序的输出如图 14 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_349_0.png)

## 图 14: Appletviewer 中运行的小应用程序

在图 14 中，您可以看到 HelloApplet 小应用程序在小应用程序窗口的位置 (60, 100) 绘制了文本 Hello from Java！小应用程序坐标以像素为单位；因此，坐标 (60, 100) 在距小应用程序左边缘 60 像素、距上边缘 100 像素的位置打印消息 (Hello from Java！)。

在本节中，让我们讨论与小应用程序相关的以下主题：

- 使用 HTML Applet 标签
- 初始化和终止小应用程序
- 使用 paint() 方法
- 使用 update() 方法
- 调用 repaint() 方法
- 使用小应用程序实现多线程
- 向小应用程序传递参数
- 让我们向小应用程序传递参数

## 使用 HTML Applet 标签

APPLET 标签在 appletviewer 工具或 Web 浏览器中加载已编译的小应用程序（小应用程序的类文件）。除此之外，APPLET 标签用于在 HTML 页面中嵌入小应用程序。使用 APPLET 标签的语法如下：

```
<APPLET
[CODEBASE = URL]
CODE = filename
[ALT = alternateText]
[NAME = Instancename]
WIDTH = pixels
HEIGHT = pixels
[ALIGN = alignment]
[VSPACE = pixels]
[HSPACE = pixels]
> [<PARAM NAME = name VALUE = value>]
...
[<PARAM NAME name VALUE = value>]
</APPLET>
```

以下是 <APPLET> 标签的属性：

- CODEBASE: 指定查找小应用程序代码的目录
- CODE: 指小应用程序文件的名称，包括扩展名 `.class`
- ALT: 指定如果由于任何原因小应用程序未显示，则应在 Web 浏览器中显示的文本
- NAME: 指 Web 浏览器中显示的其他小应用程序的名称
- WIDTH: 指为小应用程序保留的空间宽度
- HEIGHT: 指为小应用程序保留的空间高度
- ALIGN: 指定小应用程序的对齐方式：LEFT、RIGHT、TOP、BOTTOM、MIDDLE、BASELINE、TEXTTOP、ABSMIDDLE 或 ABSBOTTOM
- VSPACE: 在小应用程序上下方垂直分配空间
- HSPACE: 在小应用程序周围左右水平分配空间
- PARAM NAME: 指要传递给小应用程序的参数名称
- PARAM VALUE: 指参数的值

以下代码片段显示如何在 Web 页面中使用 APPLET 标签：

```
<HTML>
<BODY>
<CENTER>
<APPLET
CODE=HelloApplet.class
WIDTH=300
HEIGHT=200 >
</APPLET>
</CENTER>
</BODY>
</HTML>
```

在前面的代码片段中，您未指定代码基，因此，您将 HelloApplet.class 放置与 applet.html 相同的目录中。HelloApplet.html 文件在 Windows Internet Explorer 中的输出如图 15 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_351_0.png)

## 图 15: 在 Windows Internet Explorer 中显示小应用程序

在图 15 中，HelloApplet 小应用程序的文本消息 (Hello from Java！) 显示在 Web 页面中。

> > 如果小应用程序在您的 Web 浏览器中无法工作，则表示 Web 浏览器不支持当前版本的 Java。

让我们在下一小节中学习如何初始化和终止小应用程序。

## 初始化和终止小应用程序

小应用程序的初始化和终止由一组方法控制。当小应用程序加载到内存中时，它会使用一些资源进行初始化，例如 init() 方法中使用的变量；当小应用程序终止时，该小应用程序占用的所有资源都会被销毁。当小应用程序开始运行时，AWT 会按相同顺序调用以下方法：

- 1. init()
- 2. start()

当小应用程序终止时，AWT 会按相同顺序调用以下方法：

- 1. stop()
- 2. destroy()

用户可以重写前面的方法以根据要求对其进行自定义。以下代码片段显示了前面列出的方法的骨架实现：

```java
import java.applet.Applet;
import java.awt.*;
/* <APPLET
CODE=applet1.class
WIDTH=200
HEIGHT=200 >
</APPLET> */
public class applet1 extends Applet {
public void init() { setBackground(Color.white); }
public void start() {
    // called when applet is restarted
}
public void paint(Graphics g) {
    g.drawString("Hello from Java!", 60, 100);
    public void stop() {
    // is called to suspend the execution
    }
    public void destroy() {
    // is called when applet is terminated
    }
}
```

在前面的代码片段中，您重写了 init() 方法以将小应用程序的背景颜色更改为白色。背景颜色通过使用 Component 类的 setBackground() 方法进行更改。

让我们学习如何使用小应用程序的 paint() 方法。

## 使用 paint() 方法

paint() 用于在小应用程序中显示消息。要显示消息，必须在小应用程序中重写 java.awt.Component 类的 paint() 方法。paint() 方法处理小应用程序中图形的显示。此 paint() 方法接受一个 Graphics 类型的参数，其中包含运行小应用程序的图形上下文。每当需要在小应用程序中打印或绘制形状（例如线条和椭圆）时，都会使用此图形上下文。以下代码片段显示如何在小应用程序中重写 paint() 方法：

```
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet
{
    public void paint(Graphics g)
    {
        // do some graphics stuff
    }
}
```

在前面的代码片段中，paint() 方法接受一个 Graphics 类型的参数 g，用于在小应用程序中绘制各种图形（例如线条和矩形）及文本。让我们学习如何使用小应用程序的 update() 方法。

## 使用 update() 方法

当需要重新绘制小应用程序的一部分时，会调用 update() 方法。此方法可用于对小应用程序显示进行小更改。该方法定义在 Component 类中，当小应用程序需要重新绘制窗口的一部分时会调用它。update() 方法的默认版本在填充小应用程序的默认背景颜色之前简单地调用 paint() 方法。这意味着，当您使用 paint() 方法填充背景颜色时，每次调用 update() 方法时都会出现默认背景的闪烁。为避免此问题，请重写 update() 方法，然后在 paint() 方法中调用它。以下代码片段显示如何重写 update() 方法：
