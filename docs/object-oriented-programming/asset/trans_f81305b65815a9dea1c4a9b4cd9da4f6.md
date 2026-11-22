

```java
LabelTextDemo()
{
    this.setLayout (null);
    lab = new Label ("Name");
    lab.setBounds (60, 60, 50, 50);
    tf = new TextField (30);
    tf.setBounds (130, 75, 120, 20);
    this.add (lab);
    this.add (tf);
    addWindowListener (new WindowAdapter()
    {
        public void windowClosing (WindowEvent e)
        {
            System.exit (0);
        }
    });
}
public static void main (String args [])
{
    LabelTextDemo c = new LabelTextDemo ();
    c.setTitle ("Adding Label and Text field ");
    // Setting the frame title
    c.setSize (300,300);// setting the frame size
    c.setVisible (true);
}
```

在清单8中，创建了一个名为 LabelTextDemo 的类，它扩展了 Frame 类以使用其功能。在这个类中，你首先创建 Label 和 TextField 类的对象，方式与在清单7中创建 Button 类对象的方式相似，然后创建 LabelTextDemo 类的构造函数。

你已在 LabelTextDemo 类构造函数中为对象分配了内存，并设置了帧窗口的尺寸。然后通过使用 add() 方法将对象添加到帧窗口中。清单8的输出如图8所示：

![](img/f9857ae7ef08568f471b41c07cb64954_333_0.png)

### 图8：显示标签和文本字段

图8显示了帧窗口中的标签和文本框。让我们在下一节中学习如何添加复选框和单选按钮。

## 添加复选框和单选按钮

复选框是一个方形框，用于向用户显示一个选项。当用户选择复选框时，会出现某种视觉指示（例如对勾标记），以指明复选框已被选中。如果再次选择复选框，则复选框将被取消选中。

相比之下，单选按钮是一个圆形按钮，在给定的单选按钮组中只能选择一个单选按钮，而复选框则可以一次选择多个。单选按钮是通过将复选框添加到复选框组中来创建的。用于创建单选按钮的类称为 CheckboxGroup 类，而用于创建复选框的类是 Checkbox 类。表12列出了 Checkbox 类的值得注意的构造函数：

| 构造函数 | 说明 |
|---|---|
| Checkbox() | 构建一个没有标签的复选框。 |
| Checkbox(String str) | 构建一个带有指定标签的复选框。 |
| Checkbox(String str, boolean state) | 构建一个带有指定标签的复选框，并设置其状态，即如果状态设置为 true，则复选框被选中；否则，它未被选中。 |

表13列出了 Checkbox 类的值得注意的方法：

| 方法 | 说明 |
|---|---|
| boolean getState() | 如果复选框处于选中状态，则返回 true；否则返回 false。 |
| void setState(boolean state) | 将复选框的状态设置为 true 或 false。 |
| void addItemListener(ActionListener al) | 将指定的项监听器添加到复选框组件以接收项事件。 |
| void removeItemListener(ActionListener el) | 从复选框组件中移除项监听器，使其不再接收事件。 |
| String getLabel() | 返回复选框的标签。 |
| Object[] getSelectedObjects() | 返回长度为 1 的数组，如果复选框被选中，则包含复选框标签；如果未选中，则返回 null。 |

CheckboxGroup 类只有一个构造函数 CheckboxGroup()，不带任何参数。表14列出了 CheckboxGroup 类的值得注意的方法：

| 方法 | 说明 |
| :--- | :--- |
| Checkbox getSelectedCheckbox() | 返回当前选中的复选框。 |
| void setSelectedCheckbox(Checkbox box) | 设置复选框组中当前选中的复选框。 |

现在，让我们创建一个包含复选框和单选按钮的简单帧窗口。清单9展示了如何将复选框和单选按钮添加到帧窗口中（你可以在光盘的 code\Appendix A 文件夹中找到 CheckRadioDemo.java 文件）：

## 清单9：添加复选框和单选按钮

```java
import java.awt.*;
import java.awt.event.*;
class CheckRadioDemo extends Frame
{
 Label lab1, lab2;
 CheckboxGroup cb;
 Checkbox c1, c2, c3, c4;
 CheckRadioDemo ()
 {
 this.setLayout (null);
 lab1 = new Label ("gender");
 lab1.setBounds (60, 100, 50, 50);
 lab2 = new Label ("Items:");
 lab2.setBounds (60, 140, 50, 50);
 cb = new CheckboxGroup();
 c1 = new Checkbox ("Male", cb, true); /* passing cb object to
 checkbox class to make it radiobutton */
 c1.setBounds (130, 115, 60, 20);
 c2 = new Checkbox ("Female", cb,false);/* passing cb object to
 checkbox class to make it radiobutton */
 c2.setBounds (200, 115, 80, 20);
 c3 = new Checkbox ("Pen");
 c3.setBounds (130, 155, 50, 20);
 c4 = new Checkbox ("Book");
 c4.setBounds (200, 155, 50, 20);
 this.add (lab1);
 this.add (lab2);
 this.add (c1);
 this.add (c2);
 this.add (c3);
 this.add (c4);
 addWindowListener (new WindowAdapter()
 {
 public void windowClosing (WindowEvent e)
 { System.exit (0);
 }
 });
 }
}
```

```java
public static void main (String args [])
{
   CheckRadioDemo c = new CheckRadioDemo ();
   c.setTitle ("Adding Radio button and check box");
   c.setSize (300,300);
   c.setVisible (true);
}
```

在清单9中，你创建了一个名为 CheckRadioDemo 的类，它扩展了 Frame 类以使用该类的方法。在 CheckRadioDemo 类中，你首先创建 Label、CheckboxGroup 和 Checkbox 类的对象，然后创建 CheckRadioDemo 类的构造函数。

在构造函数中，为对象分配内存，并将 CheckboxGroup 对象传递给 c1 和 c2 Checkbox 对象以创建单选按钮。然后通过使用 add() 方法将对象添加到帧窗口中。清单9的输出如图9所示：

![](img/f9857ae7ef08568f471b41c07cb64954_336_0.png)

### 图9：在帧窗口中显示单选按钮和复选框

图9显示了帧窗口中的一组单选按钮和复选框。

- 处理选项列表

Choice 类帮助你创建下拉列表。该类只有一个构造函数 Choice()，用于创建一个空的选项列表。表15列出了 Choice 类的值得注意的方法：

| 方法 | 说明 |
| :--- | :--- |
| void add(String item) | 将项添加到选项组件。 |
| void addItemListener(ActionListener al) | 将指定的项监听器添加到选项组件以接收事件。 |
| void removeItemListener(ActionListener al) | 从选项组件中移除项监听器，使其不再接收项事件。 |
| `int getItemCount()` | 返回选项组件中的项数。 |
| `String getItem(int index)` | 返回选项组件中给定索引处的字符串。 |
| `int getSelectedIndex()` | 返回当前选中项的索引，如果未选中任何项，则返回 -1。 |
| `void insert(String item, int index)` | 在选项组件的指定索引处添加指定项。 |
| `void remove(int index)` | 从选项组件的指定索引处删除一项。 |
| `void remove(String item)` | 从选项组件中删除指定项的第一个出现项。 |

现在，让我们创建一个简单的程序来理解 Choice 类的用法。清单10展示了 ChoiceDemo 类，说明如何使用 Choice 类添加下拉列表（你可以在光盘的 code\Appendix A 文件夹中找到 ChoiceDemo.java 文件）：

## 清单10：创建下拉列表

```java
import java.awt.*;
import java.awt.event.*;
import java.awt.Choice;
class ChoiceDemo extends Frame implements ItemListener
{
    Label lab;
    Choice ch;
    ChoiceDemo()
    {
        this.setLayout (null);
        lab = new Label ("color");
        lab.setBounds (60, 130, 50, 50);
        ch = new Choice ();
        ch.add ("Red");
        ch.add ("Blue");
        ch.add ("Pink");
        ch.add ("White");
        ch.setBounds(130, 145, 100, 20);
        ch.addItemListener(this);
        this.add (lab);
        this.add (ch);
        addWindowListener (new WindowAdapter()
        {
            public void windowClosing (WindowEvent e)
            {
            System.exit (0);
            }
        });
    }
    public static void main (String args [])
    {
        ChoiceDemo c = new ChoiceDemo ();
    }
```

