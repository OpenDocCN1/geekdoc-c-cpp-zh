

```
//register the item listener to the check boxes
boldCB.addItemListener(this);
italicCB.addItemListener(this);

//add the check boxes to the pane
c.add(boldCB);
c.add(italicCB);
}
```

要指定文本的字体和样式，我们使用两个 int 变量：intBold 和 intItalic。当复选框未被选中时，这些变量被设置为 Font.PLAIN。如果相应的复选框被选中，它们分别被设置为 Font.BOLD 和 Font.ITALIC。要创建粗体和斜体字体，只需将变量 bold 和 italic 的值相加即可。换句话说，你可以通过使用 intBold + intItalic 作为样式值来创建所需的字体。请注意，因为 Font.PLAIN 的值为零，Font.PLAIN + Font.PLAIN 仍然是 Font.PLAIN。paint 方法可用于设置颜色和字体，并显示欢迎消息。方法 paint 的定义可以写成如下形式：

```
public void paint(Graphics g)
{
    super.paint(g);
    g.setColor(Color.red);
    g.setFont(new Font("Courier", intBold + intItalic, 24));
    g.drawString("Welcome to Java Programming", 30, 30);
}
```

为了使程序能够响应复选框生成的事件，接下来我们编写方法 itemStateChanged 的定义。如前所示，方法 itemStateChanged 具有一个参数 e，类型为 ItemEvent。因为有两个复选框，我们使用方法 getSource 来识别生成事件的复选框。

表达式：`e.getSource() == boldCB` 如果由 boldCB 关联的复选框生成了事件，则为 true。同样，表达式：`e.getSource() == italicCB` 如果由 italicCB 关联的复选框生成了事件，则为 true。

在识别出生成事件的复选框后，我们确定用户是选中了还是取消选中了该复选框。为此，我们使用类 ItemEvent 的方法 getStateChange，它返回常量 ItemEvent.SELECTED 或常量 ItemEvent.DESELECTED（这两个常量在类 ItemEvent 中定义）。例如，表达式：

```
e.getStateChange() == ItemEvent.SELECTED
```

如果事件 e 对应于选中复选框，则为 true。

最后，每次发生事件时，你都希望相应地更改字体。这可以通过调用 paint 方法来实现。要调用 paint 方法，你需要一个 Graphics 对象。因此，你调用 repaint 方法，它反过来调用 paint 方法。因此，你需要在离开事件处理程序方法之前调用 repaint 方法。

方法 itemStateChanged 的定义如下：

```
public void itemStateChanged(ItemEvent e)
{
    if (e.getSource() == boldCB)
    {
        if (e.getStateChange() == ItemEvent.SELECTED)
            intBold = Font.BOLD;
        if (e.getStateChange() == ItemEvent.DESELECTED)
            intBold = Font.PLAIN;
    }

    if (e.getSource() == italicCB)
    {
        if (e.getStateChange() == ItemEvent.SELECTED)
            intItalic = Font.ITALIC;
        if (e.getStateChange() == ItemEvent.DESELECTED)
            intItalic = Font.PLAIN;
    }

    repaint();
}
```

既然必要的组件已经编写完成，我们可以编写完整的程序了。

```
//Welcome Applet with check boxes
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
public class GrandWelcomeCheckBox extends JApplet implements ItemListener
{
    private int intBold = Font.PLAIN;
    private int intItalic = Font.PLAIN;
    private JCheckBox boldCB, italicCB;
    public void init()
    {
        Container c = getContentPane();
        c.setLayout(null);
        boldCB = new JCheckBox("Bold");
        italicCB = new JCheckBox("Italic");
        boldCB.setSize(100, 30);
        italicCB.setSize(100, 30);

        boldCB.setLocation(100, 100);
        italicCB.setLocation(300, 100);

        boldCB.addItemListener(this);
        italicCB.addItemListener(this);

        c.add(boldCB);
        c.add(italicCB);
    }
```

```
public void paint(Graphics g)
{
    super.paint(g);
    g.setColor(Color.red);
    g.setFont(new Font("Courier", intBold + intItalic, 24));
    g.drawString("Welcome to Java Programming", 30, 30);
}
```

```
public void itemStateChanged(ItemEvent e)
{
    if (e.getSource() == boldCB)
    {
        if (e.getStateChange() == ItemEvent.SELECTED)
            intBold = Font.BOLD;
        if (e.getStateChange() == ItemEvent.DESELECTED)
            intBold = Font.PLAIN;
    }

    if (e.getSource() == italicCB)
    {
        if (e.getStateChange() == ItemEvent.SELECTED)
            intItalic = Font.ITALIC;
        if (e.getStateChange() == ItemEvent.DESELECTED)
            intItalic = Font.PLAIN;
    }

    repaint();
}
}
```

此程序的 HTML 文件包含以下代码：

```
<HTML>
<HEAD>
<TITLE>WELCOME</TITLE>
</HEAD>
<BODY>
<OBJECT code = "GrandWelcomeCheckBox.class" width = "440"
height = "200">
</OBJECT>
</BODY>
</HTML>
```

示例运行：图 12-13 显示了带复选框的小程序的示例运行。

![](img/385f0ac1812333f7bf8ea10e955cbe13_860_0.png)

图 12-13 带复选框的欢迎小程序

## JRadioButton

复选框允许用户从给定值集中选择值。上一节的程序使用了两个复选框。用户可以选中或取消选中一个或两个复选框。但是，存在这样的情况：你希望用户从一组值中只做一个选择。例如，如果用户需要选择某人的性别，用户可以选择女性或男性，但不能两者都选。如果你希望用户只从呈现的选项中选择一个，则使用单选按钮。为了实现此类选择，Java 提供了类 JRadioButton。

表 12-11 显示了类 JRadioButton 的一些构造函数和方法。

| 构造函数 | 描述 |
|---|---|
| `public JRadioButton()` | //创建一个最初未选中的单选按钮<br>//不带标签和图标。<br>//示例：JRadioButton myRadioButton = new JRadioButton();<br>// myRadioButton 指向不带标签<br>// 和图标的单选按钮。 |
| `public JRadioButton(Icon icon)` | //创建一个最初未选中的单选按钮<br>//带有指定的图标，但没有标签。<br>//示例：JRadioButton myRadioButton =<br>// new JRadioButton(anIcon);<br>// myRadioButton 指向带有<br>// 图标 "anIcon" 的单选按钮。 |

## 表 12-11 类 JRadioButton 的一些构造函数和方法（续）

| 构造函数/方法 | 描述 |
|---|---|
| `public JRadioButton(Icon icon, boolean selected)` | //创建一个带有指定<br>//图标和选择状态的单选按钮，但没有标签。<br>//示例：JRadioButton myJRadioButton =<br>// new JRadioButton(anIcon, true);<br>// myJRadioButton 指向带有图标 "anIcon" 的<br>// 已选中单选按钮。 |
| `public JRadioButton(String text)` | //创建一个未选中的单选按钮，并将<br>//指定文本作为标签。<br>//示例：JRadioButton myJRadioButton =<br>// new JRadioButton("Box");<br>// myJRadioButton 指向带有标签 "Box" 的<br>// 未选中单选按钮。 |
| `public JRadioButton(String text, boolean selected)` | //创建一个带有指定<br>//文本作为标签和选择状态的单选按钮。<br>//示例：JRadioButton myJRadioButton =<br>// new JRadioButton("Box", false);<br>// myJRadioButton 指向带有标签 "Box" 的<br>// 未选中单选按钮。 |
| `public JRadioButton(String text, Icon icon)` | //创建一个带有指定<br>//图标和指定文本作为标签的单选按钮。<br>//示例：JRadioButton myJRadioButton =<br>// new JRadioButton("Box", anIcon);<br>// myJRadioButton 指向带有标签 "Box" 和图标 "anIcon" 的<br>// 未选中单选按钮。 |
| `public JRadioButton(String text, Icon icon, boolean selected)` | //创建一个带有指定<br>//图标、选择状态和指定文本作为标签的单选按钮。<br>//示例：JRadioButton myJRadioButton =<br>// new JRadioButton("Box", anIcon, true);<br>// myJRadioButton 指向带有标签 "Box" 和图标 "anIcon" 的<br>// 已选中单选按钮。 |
| `public boolean isSelected()` | //此方法从 AbstractButton 类继承<br>//用于获取按钮的状态。<br>//示例：if (myJRadioButton.isSelected() == true)<br>// 仅当 myJRadioButton 被选中时，"if" 块才会执行。 |
| `public void setSelected(boolean b)` | //此方法从 AbstractButton 类继承<br>//用于设置按钮的状态。<br>//示例：myJRadioButton.setSelected(true);<br>// myJRadioButton 被选中。 |

