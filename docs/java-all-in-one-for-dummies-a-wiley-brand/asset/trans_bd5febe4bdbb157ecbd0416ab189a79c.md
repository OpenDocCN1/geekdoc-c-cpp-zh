

## 使用滑块

如图 3-6 所示，滑块是一个组件，允许用户通过移动旋钮从一组范围（例如，从 0 到 50）中选择一个值。当输入值在一组设定的值范围内时，滑块是获取用户数字输入的一种便捷方式。

![](img/a7a3ea72276c112c1453bb006c12f3e8_643_0.png)

**图 3-6:** 带有滑块的框架。

要创建滑块控件，请使用 `JSlider` 类。表 3-8 显示了其构造函数和方法。

| 构造函数 | 描述 |
| :--- | :--- |
| `JSlider()` | 创建一个新滑块。最小值和最大值默认为 0 和 100，初始值设置为 50。 |
| `JSlider(int min, int max)` | 使用指定的最小值和最大值创建一个新滑块。初始值位于最小值和最大值之间的中点。 |
| `JSlider(int min, int max, int value)` | 使用指定的最小值、最大值和初始值创建一个新滑块。 |
| `JSlider(int orientation, int min, int max, int value)` | 使用指定的最小值、最大值和初始值创建一个新滑块。方向可以是 `JSlider.HORIZONTAL` 或 `JSlider.VERTICAL`。 |
| 方法 | 描述 |
| `void addChangeListener(ChangeListener listener)` | 添加一个 `ChangeListener` 以监听更改事件。 |
| `int getValue()` | 获取旋钮当前位置指示的值。 |
| `void setFont()` | 设置与滑块关联的文本的字体。 |
| `void setInvert(boolean value)` | 如果为 true，则反转滑块的方向，使最大值在左侧，最小值在右侧。 |
| `void setMajorTickSpacing(int value)` | 设置主刻度标记的间隔。除非调用 setPaintTicks(true)，否则不会显示标记。 |
| `void setMinimum(int value)` | 设置最小值。 |
| `void setMaximum(int value)` | 设置最大值。 |
| `void setMinorTickSpacing(int value)` | 设置次刻度标记的间隔。除非调用 setPaintTicks(true)，否则不会显示标记。 |
| `void setOrientation(int orientation)` | 设置方向。允许的值为 JSlider.HORIZONTAL 和 JSlider.VERTICAL。 |
| `void setPaintLabels(boolean value)` | 如果为 true，则显示刻度标签。 |
| `void setSnapToTicks(boolean value)` | 如果为 true，则将 getValue 方法返回的值四舍五入到最近的刻度标记。 |
| `void setToolTipText(String text)` | 设置当用户将鼠标指针悬停在滑块上几秒钟时显示的工具提示文本。 |

要创建一个精简版滑块，只需调用 JSlider 构造函数。您可以这样创建一个范围从 0 到 100 的滑块：

```
slider = new JSlider();
```

此处 slider 变量被声明为 JSlider 类型的类变量。

如果要指定最小值和最大值，请使用此构造函数：

```
slider = new JSlider(0, 50);
```

该滑块允许用户选择 0 到 50 之间的值。旋钮的初始位置为 25，位于最小值和最大值之间的中点。

要设置不同的初始值，请使用此构造函数：

```
slider = new JSlider(0, 0, 50);
```

此处滑块范围从 0 到 50，初始值为 0。

您通常希望为滑块添加至少一些装饰，以使其更易于使用。图 3-6 所示的滑块带有可见标签的最小和最大刻度标记值。以下是用于创建它的代码：

```
slider = new JSlider(0, 50, 0);
slider.setMajorTickSpacing(10);
slider.setMinorTickSpacing(1);
slider.setPaintTicks(true);
slider.setPaintLabels(true);
panel.add(slider);
```

**注意:** 即使设置了主刻度和次刻度间距值，除非调用 `setPaintTicks` 并将参数设置为 true，否则刻度标记不会出现在屏幕上。`setPaintLabels` 方法会连同刻度标记一起显示标签，而 `setSnapToTicks` 方法会将值四舍五入到最近的刻度标记。

要获取滑块的值，请使用 `getValue` 方法。以下是从图 3-6 中 OK 按钮附加的动作监听器调用的方法：

```
public void buttonOKClick() {
    int level = slider.getValue();
    JOptionPane.showMessageDialog(slider,
        "Remember, this is for posterity.\n"
        + "Tell me... how do you feel?\n"
        + "Level " + level,
    JOptionPane.INFORMATION_MESSAGE);
}
```

当用户单击 OK 按钮时，将显示一个消息框。将检索滑块组件的当前设置并存储在名为 level 的 int 变量中，然后用于创建消息框的标题。

您还可以添加一个事件监听器，以便在用户更改滑块值时做出反应。为此，请使用 `addChangeListener` 方法。参数必须是实现 `ChangeListener` 接口的对象，该接口定义了一个名为 `stateChanged` 的单一方法。

由于 `ChangeListener` 接口只有一个方法，因此它符合函数式接口的条件，可以在 Lambda 表达式中使用。在大多数情况下，实现更改监听器的最简单方法是创建一个包含滑块控件更改时要执行的代码的方法，然后通过 Lambda 表达式将其传递给滑块控件的 addChangeListener 方法。

有关 Lambda 表达式的更多信息，请参阅 Book III，第 7 章。

以下是滑块状态更改时可能调用的方法示例：

```
public void sliderChanged()
{
    if (slider.getValue() == 50)
    {
    JOptionPane.showMessageDialog(slider,
    "No! Not 50!",
    "The Machine",
    JOptionPane.WARNING_MESSAGE);
    }
}
```

要响应滑块状态的更改来调用此方法，请使用 Lambda 表达式调用滑块的 addChangeListener 方法：

```
slider.addChangeListener(e -> sliderChanged());
```

然后，每当用户将旋钮移动到另一个位置时，就会调用 stateChanged 方法。它检查滑块的值，如果用户将滑块推至 50，则显示一个消息框。

## 设计披萨订购程序

为了让您了解边框如何与单选按钮和复选框协同工作，清单 3-2 提供了本章前面所示图 3-5 框架的程序完整代码。当用户单击 OK 按钮时，该程序会显示一个总结用户订单的消息框。例如，如果用户订购了带有意大利香肠和蘑菇的中号披萨，则会显示以下消息：

```
You ordered a medium pizza with the following toppings:
Pepperoni
Mushrooms
```

如果您订购了没有配料的披萨，则收到的消息类似于以下内容：

```
You ordered a medium pizza with no toppings.
```

## 清单 3-2: 披萨订购程序

```
import javax.swing.*;
import java.awt.event.*;
import javax.swing.border.*;

public class Pizza extends JFrame
{
    public static void main(String [] args)
    {
        new Pizza();
    }

    private JButton buttonOK;
    private JRadioButton small, medium, large;
    private JCheckBox pepperoni, mushrooms, anchovies;

    public Pizza()
    {
        this.setSize(320,200);
        this.setTitle("Order Your Pizza");
        this.setDefaultCloseOperation(
        JFrame.EXIT_ON_CLOSE);

    JPanel mainPanel = new JPanel();
    JPanel topPanel = new JPanel();
    JPanel sizePanel = new JPanel();
    Border b1 =
    BorderFactory.createTitledBorder("Size");
    sizePanel.setBorder(b1);

    ButtonGroup sizeGroup = new ButtonGroup();

    small = new JRadioButton("Small");
    small.setSelected(true);
    sizePanel.add(small);
    sizeGroup.add(small);

    medium = new JRadioButton("Medium");
    sizePanel.add(medium);
    sizeGroup.add(medium);

    large = new JRadioButton("Large");
    sizePanel.add(large);
    sizeGroup.add(large);

    mainPanel.add(sizePanel);

    JPanel topPanel = new JPanel();
    Border b2 =
    BorderFactory.createTitledBorder(
    "Toppings");
    topPanel.setBorder(b2);

    pepperoni = new JCheckBox("Pepperoni");
    topPanel.add(pepperoni);
    mushrooms = new JCheckBox("Mushrooms");
    topPanel.add(mushrooms);
    anchovies = new JCheckBox("Anchovies");
    topPanel.add(anchovies);

    mainPanel.add(topPanel);
    buttonOK = new JButton("OK");
    buttonOK.addActionListener(e -> buttonOKClick());
    mainPanel.add(buttonOK);
    this.add(mainPanel);
    this.setVisible(true);
    }

    public void buttonOKClick()
    {
    String tops = "";
    if (pepperoni.isSelected())
    tops += "Pepperoni\n";
    if (mushrooms.isSelected())
    tops += "Mushrooms\n";
    if (anchovies.isSelected())
    tops += "Anchovies\n";

    String msg = "You ordered a ";
    if (small.isSelected())
    msg += "small pizza with ";
    if (medium.isSelected())
    msg += "medium pizza with ";
    if (large.isSelected())
    msg += "large pizza with ";

    if (tops.equals(""))
    msg += "no toppings.";
    else
    msg += "The following toppings:\n"
    + tops;

    JOptionPane.showMessageDialog(
    buttonOK, msg, "Your Order",
    JOptionPane.INFORMATION_MESSAGE);

    pepperoni.setSelected(false);
    mushrooms.setSelected(false);
    anchovies.setSelected(false);
    small.setSelected(true);
    }
}

