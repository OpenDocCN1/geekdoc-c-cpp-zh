
单选按钮的创建方式与复选框相同。请考虑以下语句：

```
private JRadioButton redRB, greenRB, blueRB; //Line 1
redRB = new JRadioButton("Red"); //Line 2
greenRB = new JRadioButton("Green"); //Line 3
blueRB = new JRadioButton("Blue"); //Line 4
```

第1行语句将redRB、greenRB和blueRB声明为JRadioButton类型的引用变量。第2行语句实例化对象redRB并为其分配标签"Red"。同样，第3行和第4行语句分别使用标签"Green"和"Blue"实例化对象greenRB和blueRB。

与复选框一样，我们在小程序的内容窗格中创建并放置单选按钮。但是，在这种情况下，为了强制用户每次只能选择一个单选按钮，我们创建一个按钮组并对单选按钮进行分组。请考虑以下语句：

```
private ButtonGroup ColorSelectBGroup; //Line 5
ColorSelectBGroup = new ButtonGroup(); //Line 6
ColorSelectBGroup.add(redRB); //Line 7
ColorSelectBGroup.add(greenRB); //Line 8
ColorSelectBGroup.add(blueRB); //Line 9
```

第5行和第6行语句创建对象ColorSelectBGroup，第7行、第8行和第9行语句将单选按钮redRB、greenRB和blueRB添加到该对象中。第1行到第9行语句创建并分组单选按钮，如图12-14所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_862_0.png)

### 图12-14 单选按钮

由于单选按钮redRB、greenRB和blueRB已分组，用户只能选择其中一个按钮。与JCheckBox类似，JRadioButton也会生成ItemEvent。因此，我们使用接口ItemListener及其方法itemStateChanged来处理事件。

在以下示例中，我们从JCheckBox部分创建的小程序开始，添加三个单选按钮，以便可以从列表中选择文本颜色：红色、绿色或蓝色。

对按钮进行分组强制执行这样一个约束：任何时候只能选择一个单选按钮。这也会影响你编写事件处理程序的方式。因为只能选择一个按钮，一旦你知道事件源，就可以得出相关单选按钮已被选中的结论。因此，处理这些单选按钮生成的事件的相关代码可以编写如下：

```
if (e.getSource() == redRB)
    currentColor = Color.red;
else if (e.getSource() == greenRB)
    currentColor = Color.green;
else if (e.getSource() == blueRB)
    currentColor = Color.blue;
```

完整程序及示例运行如下：

```
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class GrandWelcomeRButton extends JApplet implements
        ItemListener
{
    private int intBold = Font.PLAIN;
    private int intItalic = Font.PLAIN;
    private Color currentColor = Color.black;
    private JCheckBox boldCB, italicCB;
    private JRadioButton redRB, greenRB, blueRB;
    private ButtonGroup ColorSelectBGroup;

    public void init()
    {
        Container c = getContentPane();
        c.setLayout(null);

        boldCB = new JCheckBox("Bold");
        italicCB = new JCheckBox("Italic");
        redRB = new JRadioButton("Red");
        greenRB = new JRadioButton("Green");
        blueRB = new JRadioButton("Blue");

        boldCB.setSize(100, 30);
        italicCB.setSize(100, 30);
        redRB.setSize(100, 30);
        greenRB.setSize(100, 30);
        blueRB.setSize(100, 30);

        boldCB.setLocation(100, 70);
        italicCB.setLocation(100, 150);
        redRB.setLocation(300, 70);
        greenRB.setLocation(300, 110);
        blueRB.setLocation(300, 150);

        boldCB.addItemListener(this);
        italicCB.addItemListener(this);
        redRB.addItemListener(this);
        greenRB.addItemListener(this);
        blueRB.addItemListener(this);

        c.add(boldCB);
        c.add(italicCB);
        c.add(redRB);
        c.add(greenRB);
        c.add(blueRB);

        ColorSelectBGroup = new ButtonGroup();
        ColorSelectBGroup.add(redRB);
        ColorSelectBGroup.add(greenRB);
        ColorSelectBGroup.add(blueRB);
    }
```

```
public void paint(Graphics g)
{
    super.paint(g);
    g.setColor(Color.orange);
    g.drawRoundRect(75, 50, 125, 140, 10, 10);
    g.drawRoundRect(275, 50, 125, 140, 10, 10);
    g.setColor(currentColor);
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

    if (e.getSource() == redRB)
    currentColor = Color.red;
    else if (e.getSource() == greenRB)
    currentColor = Color.green;
    else if (e.getSource() == blueRB)
    currentColor = Color.blue;

    repaint();
}
}
```

此程序的HTML文件包含以下代码：

```html
<HTML>
<HEAD>
<TITLE>WELCOME</TITLE>
</HEAD>
<BODY>
<OBJECT code = "GrandWelcomeRButton.class" width = "440"
height = "200">
</OBJECT>
</BODY>
</HTML>
```

**示例运行：** 图12-15显示了复选框和单选按钮的示例运行。

![](img/385f0ac1812333f7bf8ea10e955cbe13_865_0.png)

### 图12-15 显示复选框和单选按钮的示例运行

## JComboBox

一个**组合框**，也称为下拉列表，用于从可能性列表中选择一个项目。`JComboBox`生成一个由`ItemListener`监视的`ItemEvent`，该监视器调用方法`itemStateChanged`，与`JCheckBox`或`JRadioButton`中的情况完全相同。

表12-12列出了类`JComboBox`的一些构造函数。

### 表12-12 类JComboBox的一些构造函数

| 构造函数 | 描述 |
| :--- | :--- |
| `public JComboBox()` | `//Creates a JComboBox with no items to select. //Example: JComboBox selectionList = new JComboBox(); // selectionList is created but has no selectable items.` |
| `public JComboBox(Vector<?> v)` | `//Creates a JComboBox to display the elements //in the vector provided as an input parameter. //Example: JComboBox selectionList = new JComboBox(v); // selectionList points to the combo box that lists the // elements contained in Vector v.` |
| `public JComboBox(Object[] o)` | `//Constructor: Creates a JComboBox that displays the //elements in the object array provided as an input parameter. //Example: JComboBox selectionList = new JComboBox(o); // selectionList points to the combo box that lists the // elements contained in the array o.` |

在前两个部分中，我们创建了一个使用复选框和单选按钮来更改文本字体和样式的小程序。在本节中，我们向程序添加了一个JComboBox，以便用户可以从字体名称列表中选择一种字体，并将该字体应用于文本。

要创建组合框，我们首先按如下方式声明一个引用变量：

```
private JComboBox fontFaceDD; //Line 1
```

接下来，我们创建一个字符串数组，并用字体名称列表对其进行初始化。相应的Java语句是：

```
private String fontNames[] = {"Dialog", "Century Gothic",
"Courier", "Serif"}; //Line 2
```

接下来，我们使用在第1行中声明的变量fontFaceDD和在第2行中创建的字符串数组fontNames来创建一个组合框。请考虑以下语句：

```
fontFaceDD = new JComboBox(fontNames); //Line 3
```

该语句创建对象fontFaceDD，并使用数组fontNames中的字符串初始化该对象。

对象fontFaceDD有四个项目。当你单击组合框时，它会显示四个选项。你可以通过使用方法setMaximumRowCount来控制显示的选项数量。例如，语句：
