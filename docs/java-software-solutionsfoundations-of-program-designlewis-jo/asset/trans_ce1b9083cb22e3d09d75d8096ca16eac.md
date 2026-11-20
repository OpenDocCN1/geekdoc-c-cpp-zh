
## 清单 5.17（续）

```
quote = new JLabel (comedyQuote);
quote.setFont (new Font ("Helvetica", Font.BOLD, 24));
comedy = new JRadioButton ("Comedy", true);
comedy.setBackground (Color.green);
philosophy = new JRadioButton ("Philosophy");
philosophy.setBackground (Color.green);
carpentry = new JRadioButton ("Carpentry");
carpentry.setBackground (Color.green);
ButtonGroup group = new ButtonGroup ();
group.add (comedy);
group.add (philosophy);
group.add (carpentry);
QuoteListener listener = new QuoteListener ();
comedy.addActionListener (listener);
philosophy.addActionListener (listener);
carpentry.addActionListener (listener);
add (quote);
add (comedy);
add (philosophy);
add (carpentry);
setBackground (Color.green);
setPreferredSize (new Dimension(300, 100));
```

```
//**************************************************
// Represents the listener for all radio buttons.
//**************************************************
private class QuoteListener implements ActionListener
{
//--- Sets the text of the label depending on which radio
// button was pressed.
//------------------------------------------------------
public void actionPerformed (ActionEvent event)
{
Object source = event.getSource();
if (source == comedy)
    quote.setText (comedyQuote);
else
    if (source == philosophy)
        quote.setText (philosophyQuote);
    else
        quote.setText (carpentryQuote);
}
}
```

请注意，与推按钮不同，复选框和单选按钮都是切换按钮，这意味着它们随时处于选中或未选中状态。区别在于使用方式。独立选项（可任意组合）由复选框控制。依赖选项（从一组中选择一个）由单选按钮控制。如果只有一个选项需要管理，复选框可以单独使用。如前所述，另一方面，单选按钮只有与一个或多个其他单选按钮配合使用时才有意义。

另请注意，复选框和单选按钮产生不同类型的事件。复选框产生条目事件，单选按钮产生动作事件。使用不同事件类型与按钮功能的差异有关。当复选框被选中或取消选中时会产生事件，监听器可以根据需要做出区分。另一方面，单选按钮仅在被选中时才会产生事件（组中当前选中的按钮会自动取消选中）。

## 关键概念摘要

- 条件语句和循环允许我们控制方法中的执行流程。
- if 语句允许程序选择是否执行特定语句。
- 循环允许程序多次执行语句。
- 逻辑运算符常用于构建复杂条件。
- 适当的缩进对人类可读性很重要；它显示了一个语句与另一个语句之间的关系。
- if-else 语句允许程序在条件为真时做一件事，在条件为假时做另一件事。
- 在嵌套 if 语句中，else 子句与最近的未匹配 if 匹配。
- Java 中字符的相对顺序由 Unicode 字符集定义。
- compareTo 方法可用于确定字符串的相对顺序。
- while 语句重复执行同一语句，直到其条件变为假。
- 必须仔细设计程序以避免无限循环。
- 迭代器是一个帮助您处理一组相关项目的对象。
- 用于分隔 Scanner 对象中标记的分隔符可根据需要显式设置。
- ArrayList 对象存储对象列表，并允许您使用整数索引访问它们。
- 创建 ArrayList 对象时，需指定列表中将存储的元素类型。
- 单选按钮作为一组运行，提供一组互斥选项。

## 练习

访问 www.myprogramminglab.com 在线完成许多练习并获得即时反馈。

- EX 5.1 如果 MinOfThree 程序中两个或多个值相等，会发生什么？如果恰好两个值相等，相等值是低于还是高于第三个值是否重要？

- EX 5.2 以下代码片段有什么问题？重写它以生成正确的输出。

```
if (total == MAX)
if (total < sum)
System.out.println ("total == MAX and < sum.");
else
System.out.println ("total is not equal to MAX");
```

- EX 5.3 以下代码片段有什么问题？如果这是一个否则有效程序的一部分，这段代码能编译吗？解释一下。

```
if (length = MIN_LENGTH)
System.out.println ("The length is minimal.");
```

- EX 5.4 以下代码片段产生什么输出？

```
int num = 87, max = 25;
if (num >= max*2)
System.out.println ("apple");
System.out.println ("orange");
System.out.println ("pear");
```

- EX 5.5 以下代码片段产生什么输出？

```
int limit = 100, num1 = 15, num2 = 40;
if (limit <= limit)
{
if (num1 == num2)
System.out.println ("lemon");
System.out.println ("lime");
}
System.out.println ("grape");
```

- EX 5.6 按 String 类的 compareTo 方法确定的字典顺序排列以下字符串列表。请参阅附录 C 中的 Unicode 图表。

- "Fred"
- "Ethel"
- "?-?-?-?"
- "({[]})"
- "Lucy"
- "ricky"
- "book"
- "*+*+*+*"
- "12345"
- "."
- "HEPHALUMP"
- "bookkeeper"
- "6789"
- ";+c?"
- "^^^^^^^^^^"
- "hephalump"

- EX 5.7 以下代码片段产生什么输出？

```java
int num = 0, max = 20;
while (num < max)
{
    System.out.println (num);
    num += 4;
}
```

- EX 5.8 以下代码片段产生什么输出？

```java
int num = 1, max = 20;
while (num < max)
{
    if (num%2 == 0)
        System.out.println (num);
    num++;
}
```

- EX 5.9 以下代码片段有什么问题？有三种不同的方法可以修改它以消除缺陷？

```java
count = 50;
while (count >= 0)
{
    System.out.println (count);
    count = count + 1;
}
```

- EX 5.10 编写一个 while 循环，验证用户输入的是正整数值。

- EX 5.11 编写一个代码片段，读取并打印用户输入的整数值，直到输入特定的哨兵值（存储在 SENTINEL 中）。不要打印哨兵值。

- EX 5.12 编写一个名为 maxOfTwo 的方法，接受两个整数参数并返回较大的一个。

- EX 5.13 编写一个名为 isLarger 的方法，接受两个浮点参数（double 类型），如果第一个参数大于第二个则返回 true，否则返回 false。

- EX 5.14 编写一个名为 evenlyDivisible 的方法，接受两个整数参数，如果第一个参数能被第二个整除，或者反之，则返回 true，否则返回 false。如果任一参数为零，返回 false。

- EX 5.15 编写一个名为 isAlpha 的方法，接受一个字符参数，如果该字符是大写或小写字母则返回 true。

- EX 5.16 编写一个名为 floatEquals 的方法，接受三个浮点值作为参数。如果前两个参数在第三个参数的容差范围内相等，则该方法应返回 true。

- EX 5.17 编写一个名为 isIsosceles 的方法，接受三个表示三角形边长的整数参数。如果三角形是等腰但不是等边（意味着恰好两边长度相等），则该方法返回 true，否则返回 false。

- EX 5.18 解释如果 QuoteOptions 程序中使用的单选按钮未组织成 ButtonGroup 对象会发生什么。修改程序以测试你的答案。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目并获得即时反馈。

- PP 5.1 设计并实现一个应用程序，从用户处读取表示年份的整数值。该程序的目的是确定该年份在公历中是否为闰年（因此二月有 29 天）。如果年份能被 4 整除，则为闰年，除非它也能被 100 整除但不能被 400 整除。例如，2003 年不是闰年，但 2004 年是。1900 年不是闰年，因为它能被 100 整除，而 2000 年是闰年，因为尽管它能被 100 整除，但也能被 400 整除。对于小于 1582（公历采用年份）的任何输入值，生成错误消息。

- PP 5.2 修改上一个项目的解决方案，以便用户可以评估多个年份。允许用户使用适当的哨兵值终止程序。验证每个输入值以确保其大于或等于 1582。
