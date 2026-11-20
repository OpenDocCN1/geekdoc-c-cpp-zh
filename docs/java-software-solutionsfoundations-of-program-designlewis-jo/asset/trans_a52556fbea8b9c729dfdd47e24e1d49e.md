

## 清单 10.16（续）

```
SliderListener listener = new SliderListener();
rSlider.addChangeListener (listener);
gSlider.addChangeListener (listener);
bSlider.addChangeListener (listener);

rLabel = new JLabel ("Red: 0");
rLabel.setAlignmentX (Component.LEFT_ALIGNMENT);
gLabel = new JLabel ("Green: 0");
gLabel.setAlignmentX (Component.LEFT_ALIGNMENT);
bLabel = new JLabel ("Blue: 0");
bLabel.setAlignmentX (Component.LEFT_ALIGNMENT);

controls = new JPanel();
BoxLayout layout = new BoxLayout (controls, BoxLayout.Y_AXIS);
controls.setLayout (layout);
controls.add (rLabel);
controls.add (rSlider);
controls.add (Box.createRigidArea (new Dimension (0, 20)));
controls.add (gLabel);
controls.add (gSlider);
controls.add (Box.createRigidArea (new Dimension (0, 20)));
controls.add (bLabel);
controls.add (bSlider);

colorPanel = new JPanel();
colorPanel.setPreferredSize (new Dimension (100, 100));
colorPanel.setBackground (new Color (0, 0, 0));

add (controls);
add (colorPanel);
}

//****************************************************************
// Represents the listener for all three sliders.
//****************************************************************
private class SliderListener implements ChangeListener
{
private int red, green, blue;
```

## 清单 10.16（续）

```
// Gets the value of each slider, then updates the labels and
// the color panel.
// ---------------------------------------------------------
public void stateChanged (ChangeEvent event)
{
    red = rSlider.getValue();
    green = gSlider.getValue();
    blue = bSlider.getValue();

    rLabel.setText ("Red: " + red);
    gLabel.setText ("Green: " + green);
    bLabel.setText ("Blue: " + blue);

    colorPanel.setBackground (new Color (red, green, blue));
}
}
```

构造函数指定滑块的初始值。在我们的示例中，每个滑块的初始值均为零，这使得滑块旋钮在程序初始执行时位于最左侧。

名为 colorPanel 的面板通过设置其背景颜色来显示滑块指定的颜色。最初，滑块的设置均为零，这对应于最初显示的颜色（黑色）。

JSlider 类具有多种方法，允许程序员定制滑块的外观。可以使用 setMajorTickSpacing 方法在特定间隔处设置主刻度标记。可以使用 setMinorTickSpacing 方法设置中间次刻度标记。但是，除非还调用参数为 true 的 setPaintTicks 方法，否则两者均不显示。如果通过调用 setPaintLabels 方法指示，则显示指示主刻度标记值的标签。

请注意，在本示例中，主刻度间距设置为 50。从零开始，每增加 50 就加一个标签。因此，最后一个标签是 250，尽管滑块值可达到 255。

滑块会产生一个 *变化事件*，指示滑块的位置及其表示的值已更改。`ChangeListener` 接口包含一个名为 `stateChanged` 的单一方法。在 `SlideColor` 程序中，同一个监听器对象用于所有三个滑块。在 `stateChanged` 方法中（每当调整任何滑块时都会调用该方法），会获取每个滑块的值，更新所有三个标签，并修改显示面板的背景颜色。实际上，只需更新其中一个标签（即其对应滑块发生变化的那个标签）。但是，确定调整了哪个滑块的工作不值得。每次更新所有三个标签更容易——可能也更高效。另一种替代方案是为每个滑块设置一个唯一的监听器，不过那额外的编码工作也不需要。

当可能的值范围很大但两端严格受限时，滑块通常是一个不错的选择。与文本字段等替代方案相比，滑块向用户传达更多信息并消除输入错误。

## 关键概念摘要

- 多态引用可以随时间指向不同类型的对象。
- 对于多态引用，方法调用与其定义的绑定在运行时执行。
- 引用变量可以指向由与其通过继承相关的任何类创建的任何对象。
- 使用对象的类型，而非引用的类型，来确定调用哪个版本的方法。
- 可以使用接口名称来声明对象引用变量。
- 接口引用可以指向实现该接口的任何类的任何对象。
- 方法的参数可以是多态的，从而使方法能够灵活控制其参数。
- 以多态方式实现排序算法，使其能够对任何可比较的对象集进行排序。
- 多态允许我们对不一致的行为应用一致的方法。
- 我们应该磨练设计直觉，以识别适合采用多态解决方案的情况。
- 建立监听器与其监听的组件之间的关系是通过多态实现的。
- 文件选择器允许用户浏览磁盘并选择要处理的文件。
- 颜色选择器允许用户从调色板中选择颜色或使用 RGB 值。
- 滑块允许用户在有界范围内指定数值。

## 练习

访问 www.myprogramminglab.com 在线完成许多练习并获得即时反馈。

![](img/1efaab5d34a978460f04ec9facb45c1a_557_0.png)

- 练习 10.1 在大学中绘制并标注代表各种教职员工类型的类层次结构。展示层次结构中各个类将表示哪些特征。解释多态在为每位教职员工分配课程的过程中可能发挥的作用。

- 练习 10.2 在动物园中绘制并标注代表各种动物类型的类层次结构。展示层次结构中各个类将表示哪些特征。解释多态在指导动物喂养过程中可能发挥的作用。

- 练习 10.3 在商店中绘制并标注代表各种销售交易类型（现金、信用等）的类层次结构。展示层次结构中各个类将表示哪些特征。解释多态在支付过程中可能发挥的作用。

- 练习 10.4 如果 Firm 程序的 StaffMember 类中未将 pay 方法定义为抽象方法，会发生什么？

- 练习 10.5 解释对 addMouseListener 方法的调用如何代表一种多态情况。

- 练习 10.6 为 SlideColor 程序绘制包含层次结构树。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目并获得即时反馈。

![](img/1efaab5d34a978460f04ec9facb45c1a_558_0.png)

- 编程项目 10.1 修改本章中的 Firm 示例，使其使用名为 Payable 的接口实现多态性。

- 编程项目 10.2 修改本章中的 Firm 示例，使所有员工根据其分类获得不同的假期选项。修改驱动程序以演示此新功能。

- 编程项目 10.3 实现第 10.3 节中描述的 Speaker 接口，并创建三种以不同方式实现 Speaker 的类。创建一个驱动类，其 main 方法实例化其中一些对象并测试其功能。

- 编程项目 10.4 重写 Sorting 类，使两种排序算法都将值按降序排列。创建一个带有 main 方法的驱动类来测试这些修改。

- 编程项目 10.5 修改第 8 章中的 Movies 程序，使其按标题保持 DVD 排序。

- 编程项目 10.6 设计并实现一个程序，以图形方式显示选择排序的处理过程。使用不同高度的条形表示正在排序的值。在每次交换后显示一组条形。在排序处理中加入延迟，以便人类观察者有机会看到值的顺序如何变化。

- 编程项目 10.7 使用插入排序重复编程项目 10.6。

- 编程项目 10.8 设计并实现一个结合第 5 章中 StyleOptions 和 QuoteOptions 程序功能的程序。也就是说，新程序应呈现适当的引用（使用单选按钮），其样式可以更改（使用复选框）。还应包含一个调节引用字体大小的滑块。仔细设计包含层次结构，并根据需要使用布局管理器来创建一个友好的界面。

- 编程项目 10.9 设计并实现一个绘制方程 $ax^2 + bx + c$ 图形的应用程序，其中 $a$、$b$ 和 $c$ 的值通过三个滑块设置。

