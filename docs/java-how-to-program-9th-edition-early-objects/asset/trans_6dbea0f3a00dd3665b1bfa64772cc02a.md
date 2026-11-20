

```java
// handle change in slider value
public void stateChanged( ChangeEvent e )
{
   myPanel.setDiameter( diameterSlider.getValue() );
} // end method stateChanged

} // end anonymous inner class
); // end call to addChangeListener

add( diameterSlider, BorderLayout.SOUTH ); // add slider to frame
add( myPanel, BorderLayout.CENTER ); // add panel to frame
} // end SliderFrame constructor
} // end class SliderFrame
```

图 25.3 | JSlider 值用于确定圆的直径。（第 2 部分，共 2 部分）。

```java
// Fig. 25.4: SliderDemo.java
// Testing SliderDemo.

import javax.swing.JFrame;

public class SliderDemo
{
   public static void main( String[] args )
   {
      SliderFrame sliderFrame = new SliderFrame();
      sliderFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      sliderFrame.setSize( 220, 270 ); // set frame size
      sliderFrame.setVisible( true ); // display frame
   } // end main
} // end class SliderDemo
```

![](img/7bdfb16b216e105fe58410de9f72b932_1041_0.png)

图 25.4 | SliderFrame 的测试类。

类 OvalPanel（图 25.2）包含一个 paintComponent 方法（第 12–17 行），用于绘制填充椭圆（本示例中为圆）；一个 setDiameter 方法（第 20–25 行），用于更改圆的直径并重绘 OvalPanel；一个 getPreferredSize 方法（第 28–31 行），用于返回 OvalPanel 的首选宽度和高度；以及一个 getMinimumSize 方法（第 34–37 行），用于返回 OvalPanel 的最小宽度和高度。第 24.3 节介绍了 getPreferredSize 和 getMinimumSize，它们被某些布局管理器用于确定组件的大小。

类 `SliderFrame`（图 25.3）创建控制圆直径的 `JSlider`。类 `SliderFrame` 的构造函数（第 17–45 行）创建 `OvalPanel` 对象 `myPanel`（第 21 行）并设置其背景颜色（第 22 行）。第 25–26 行创建 `JSlider` 对象 `diameterSlider`，用于控制在 `OvalPanel` 上绘制的圆的直径。`JSlider` 构造函数接受四个参数。第一个参数指定 `diameterSlider` 的方向，即 `HORIZONTAL`（接口 `SwingConstants` 中的一个常量）。第二个和第三个参数指示此 `JSlider` 值范围中的最小和最大整数值。最后一个参数指示 `JSlider` 的初始值（即拇指显示的位置）应为 10。

第 27–28 行自定义 `JSlider` 的外观。方法 `setMajorTickSpacing` 指示每个主刻度标记代表 `JSlider` 支持的值范围中的 10 个值。带有 `true` 参数的方法 `setPaintTicks` 指示应显示刻度标记（默认情况下不显示）。有关用于自定义 `JSlider` 外观的其他方法，请参阅 `JSlider` 在线文档 (download.oracle.com/javase/6/docs/api/javax/swing/JSlider.html)。

`JSliders` 在响应用户交互时生成 `ChangeEvents`（包 `javax.swing.event`）。实现接口 `ChangeListener`（包 `javax.swing.event`）并声明方法 `stateChanged` 的类的对象可以响应 `ChangeEvents`。第 31–41 行注册一个 `ChangeListener` 以处理 `diameterSlider` 的事件。当在响应用户交互时调用方法 `stateChanged`（第 36–39 行）时，第 38 行调用 `myPanel` 的 `setDiameter` 并将 `JSlider` 的当前值作为参数传递。`JSlider` 方法 `getValue` 返回当前拇指位置。

## 25.3 窗口：附加说明

`JFrame` 是带有标题栏和边框的窗口。类 `JFrame` 是 `Frame`（包 `java.awt`）的子类，而 `Frame` 是 `Window`（包 `java.awt`）的子类。因此，`JFrame` 是 **重量级** Swing GUI 组件之一。当你从 Java 程序显示窗口时，窗口由本地平台的窗口工具包提供，因此窗口将看起来与该平台上显示的其他窗口一样。当 Java 应用程序在 Macintosh 上运行并显示窗口时，窗口的标题栏和边框将看起来像其他 Macintosh 应用程序的标题栏和边框。当 Java 应用程序在 Microsoft Windows 系统上运行并显示窗口时，窗口的标题栏和边框将看起来像其他 Microsoft Windows 应用程序的标题栏和边框。当 Java 应用程序在 UNIX 平台上运行并显示窗口时，窗口的标题栏和边框将看起来像该平台上其他 UNIX 应用程序的标题栏和边框。

默认情况下，当用户关闭 `JFrame` 窗口时，它会被隐藏（即从屏幕上移除），但你可以使用 `JFrame` 方法 `setDefaultCloseOperation` 来控制此行为。类 `JFrame` 实现的接口 `WindowConstants`（包 `javax.swing`）声明了三个常量——`DISPOSE_ON_CLOSE`、`DO_NOTHING_ON_CLOSE` 和 `HIDE_ON_CLOSE`（默认值）——供此方法使用。某些平台只允许在屏幕上显示有限数量的窗口。因此，窗口是一种宝贵资源，在不再需要时应归还给系统。类 `Window`（`JFrame` 的间接超类）声明了方法 `dispose` 以供此目的使用。当应用程序中不再需要 `Window` 时，应显式释放它。可以通过调用 `Window` 的 `dispose` 方法，或使用参数 `WindowConstants.DISPOSE_ON_CLOSE` 调用方法 `setDefaultCloseOperation` 来完成。终止应用程序也会将窗口资源归还给系统。使用 `DO_NOTHING_ON_CLOSE` 表示程序将确定当用户尝试关闭窗口时该做什么。例如，程序可能希望在关闭窗口前询问是否保存文件的更改。

### 性能提示 25.1
窗口是昂贵的系统资源。当窗口不再需要时，通过调用其 dispose 方法将其归还给系统。

默认情况下，窗口不会在屏幕上显示，直到程序以 true 参数调用窗口的 setVisible 方法（继承自类 java.awt.Component）。窗口的大小应通过调用方法 setSize（继承自类 java.awt.Component）来设置。窗口在屏幕上出现时的位置由方法 setLocation（继承自类 java.awt.Component）指定。

### 常见编程错误 25.1
忘记在窗口上调用方法 setVisible 是一个运行时逻辑错误——窗口不会显示。

### 常见编程错误 25.2
忘记在窗口上调用 setSize 方法是一个运行时逻辑错误——只会出现标题栏。

当用户操作窗口时，此操作会生成窗口事件。窗口事件的事件监听器通过 Window 方法 addWindowListener 注册。接口 WindowListener 提供七个窗口事件处理方法——windowActivated（当用户使窗口成为活动窗口时调用），windowClosed（窗口关闭后调用），windowClosing（当用户发起关闭窗口时调用），windowDeactivated（当用户使另一个窗口成为活动窗口时调用），windowIconified（当用户将窗口从最小化状态恢复时调用），windowDeiconified（当用户最小化窗口时调用）和 windowOpened（当程序首次在屏幕上显示窗口时调用）。

## 25.4 与框架一起使用菜单

菜单是 GUI 的组成部分。它们允许用户执行操作，而无需用额外组件不必要地杂乱 GUI。在 Swing GUI 中，菜单只能附加到提供方法 setJMenuBar 的类的对象上。这两个类是 JFrame 和 JApplet。用于声明菜单的类是 JMenuBar、JMenu、JMenuItem、JCheckBoxMenuItem 和类 JRadioButtonMenuItem。

### 外观与风格观察 25.1
菜单简化了 GUI，因为组件可以隐藏在其中。只有当用户通过选择菜单来查找它们时，这些组件才会可见。

### 几个菜单相关组件概述
类 JMenuBar（JComponent 的子类）包含管理菜单栏所需的方法，菜单栏是菜单的容器。类 JMenu（javax.swing.JMenuItem 的子类）包含管理菜单所需的方法。菜单包含菜单项

