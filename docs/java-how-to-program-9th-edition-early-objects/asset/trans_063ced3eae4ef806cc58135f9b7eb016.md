

![](img/7bdfb16b216e105fe58410de9f72b932_606_0.png)

图 14.12 | java.awt.event 包的一些常见事件监听器接口。

当事件发生时，用户交互的 GUI 组件会通过调用每个监听器适当的事件处理方法来通知其已注册的监听器。例如，当用户在 JTextField 中按下 Enter 键时，会调用已注册监听器的 actionPerformed 方法。事件处理程序是如何注册的？GUI 组件如何知道要调用 actionPerformed 而不是另一个事件处理方法？我们将在下一节回答这些问题并图示交互过程。

## 14.8 事件处理的工作原理

让我们使用图 14.9 示例中的 textField1 来说明事件处理机制的工作原理。我们从第 14.7 节中还有两个未解决的问题：

- 1. 事件处理程序是如何注册的？
- 2. GUI 组件如何知道要调用 actionPerformed 而不是其他某个事件处理方法？

第一个问题由图 14.9 中第 43–46 行执行的事件注册来回答。图 14.13 图示了 JTextField 变量 textField1、TextFieldHandler 变量 handler 以及它们所引用的对象。

### 注册事件

每个 JComponent 都有一个名为 listenerList 的实例变量，它引用 javax.swing.event 包中 EventListenerList 类的一个对象。JComponent 子类的每个对象都在 listenerList 中维护对其已注册监听器的引用。为简单起见，我们在图 14.13 中将 listenerList 图示为 JTextField 对象下方的一个数组。

当图 14.9 中的第 43 行

```
textField1.addActionListener( handler );
```

![](img/7bdfb16b216e105fe58410de9f72b932_607_0.png)

图 14.13 | JTextField textField1 的事件注册。

执行时，一个包含对 TextFieldHandler 对象引用的新条目会被放入 textField1 的 listenerList 中。虽然图中未显示，但此新条目还包含监听器的类型（在此例中为 ActionListener）。利用这种机制，每个轻量级 Swing GUI 组件都会维护自己的监听器列表，这些监听器已注册以处理该组件的事件。

### 事件处理程序调用

事件监听器类型对于回答第二个问题至关重要：GUI 组件如何知道要调用 actionPerformed 而不是另一个方法？每个 GUI 组件都支持多种事件类型，包括鼠标事件、键盘事件等。当事件发生时，事件仅会分派给适当类型的事件监听器。分派只是 GUI 组件向其已注册用于处理所发生事件类型的每个监听器调用事件处理方法的过程。

每种事件类型都有一个或多个相应的事件监听器接口。例如，ActionEvents 由 ActionListeners 处理，MouseEvents 由 MouseListeners 和 MouseMotionListeners 处理，KeyEvents 由 KeyListeners 处理。当事件发生时，GUI 组件会从 JVM 接收一个指定事件类型的唯一事件 ID。GUI 组件使用事件 ID 来决定事件应分派给哪种监听器类型，以及决定在每个监听器对象上调用哪个方法。对于 ActionEvent，事件会分派给每个已注册 ActionListener 的 actionPerformed 方法（ActionListener 接口中的唯一方法）。对于 MouseEvent，事件会分派给每个已注册的 MouseListener 或 MouseMotionListener，具体取决于发生的鼠标事件。MouseEvent 的事件 ID 决定调用哪些鼠标事件处理方法。所有这些决策都由 GUI 组件为您处理。您只需为应用程序所需的特定事件类型注册事件处理程序，GUI 组件就会确保在事件发生时调用事件处理程序的适当方法。我们将讨论

其他事件类型和事件监听器接口，将在介绍每个新组件时按需讨论。

## 14.9 JButton

按钮是用户单击以触发特定操作的组件。Java 应用程序可以使用多种类型的按钮，包括命令按钮、复选框、切换按钮和单选按钮。图 14.14 显示了本章介绍的 Swing 按钮的继承层次结构。如您所见，所有按钮类型都是 javax.swing 包中 AbstractButton 的子类，后者声明了 Swing 按钮的通用特性。本节将重点介绍通常用于启动命令的按钮。

![](img/7bdfb16b216e105fe58410de9f72b932_608_0.png)

图 14.14 | Swing 按钮层次结构。

命令按钮（参见图 14.16 的输出）在用户单击时会生成一个 ActionEvent。命令按钮使用 JButton 类创建。JButton 表面上的文本称为按钮标签。GUI 可以有许多 JButton，但当前显示的 GUI 部分中每个按钮标签都应是唯一的。

> **外观与风格观察 14.8**
> 按钮上的文本通常使用图书标题大小写。

> **外观与风格观察 14.9**
> 如果有多个 JButton 具有相同的标签，会使用户对这些 JButton 产生歧义。为每个按钮提供唯一的标签。

图 14.15 和 14.16 的应用程序创建了两个 JButton，并演示了 JButton 支持显示图标。按钮的事件处理由内部类 ButtonHandler 的单个实例执行（第 39–47 行）。

第 14–15 行声明了 JButton 变量 plainButton 和 fancyButton。相应的对象在构造函数中实例化。第 23 行使用按钮标签“Plain Button”创建 plainButton。第 24 行将 JButton 添加到 JFrame。

JButton 可以显示一个图标。为了为用户提供与 GUI 进行交互的额外层次，JButton 还可以具有一个滚动图标——当用户将鼠标定位在 JButton 上方时显示的图标。

```
// Fig. 14.15: ButtonFrame.java
// Creating JButtons.
import java.awt.FlowLayout;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import javax.swing.JFrame;
import javax.swing.JButton;
import javax.swing.Icon;
import javax.swing.ImageIcon;
import javax.swing.JOptionPane;

public class ButtonFrame extends JFrame
{
   private JButton plainJButton; // button with just text
   private JButton fancyJButton; // button with icons

   // ButtonFrame adds JButtons to JFrame
   public ButtonFrame()
   {
      super( "Testing Buttons" );
      setLayout( new FlowLayout() ); // set frame layout

      plainJButton = new JButton( "Plain Button" ); // button with text
      add( plainJButton ); // add plainJButton to JFrame

      Icon bug1 = new ImageIcon( getClass().getResource( "bug1.gif" ) );
      Icon bug2 = new ImageIcon( getClass().getResource( "bug2.gif" ) );
      fancyJButton = new JButton( "Fancy Button", bug1 ); // set image
      fancyJButton.setRolloverIcon( bug2 ); // set rollover image
      add( fancyJButton ); // add fancyJButton to JFrame

      // create new ButtonHandler for button event handling
      ButtonHandler handler = new ButtonHandler();
      plainJButton.addActionListener( handler );
      fancyJButton.addActionListener( handler );
   } // end ButtonFrame constructor

   // inner class for button event handling
   private class ButtonHandler implements ActionListener
   {
      // handle button event
      public void actionPerformed( ActionEvent event )
      {
         JOptionPane.showMessageDialog( ButtonFrame.this, String.format(
            "You pressed: %s", event.getActionCommand() ) );
      } // end method actionPerformed
   } // end private inner class ButtonHandler
} // end class ButtonFrame
```

图 14.15 | 命令按钮和动作事件。

JButton 上的图标会随着鼠标在屏幕上移入和移出 JButton 区域而改变。第 26–27 行（图 14.15）创建两个 ImageIcon 对象，它们表示默认图标和滚动图标，用于

