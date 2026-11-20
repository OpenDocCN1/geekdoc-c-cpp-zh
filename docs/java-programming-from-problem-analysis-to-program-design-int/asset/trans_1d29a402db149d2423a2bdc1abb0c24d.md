

我们现在可以重复这四个步骤，为JButton exitB创建并注册动作监听器。

```java
private class ExitButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        System.exit(0);
    }
}
```

以下语句为按钮exitB创建动作监听器对象：

```java
ExitButtonHandler ebHandler;
ebHandler = new ExitButtonHandler();
exitB.addActionListener(ebHandler);
```

接口ActionListener位于包java.awt.event中。因此，要使用此接口处理事件，您的程序必须包含以下语句：

```java
import java.awt.event.*;
```

或：

```java
import java.awt.event.ActionListener;
```

计算矩形周长和面积的完整程序如下：

```java
//Given the length and width of a rectangle, this Java
//program determines its area and perimeter.

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class RectangleProgram extends JFrame
{
    private JLabel lengthL, widthL, areaL, perimeterL;

    private JTextField lengthTF, widthTF, areaTF, perimeterTF;

    private JButton calculateB, exitB;

    private CalculateButtonHandler cbHandler;
    private ExitButtonHandler ebHandler;

    private static final int WIDTH = 400;
    private static final int HEIGHT = 300;

    public RectangleProgram()
    {
        //Create the four labels
        lengthL = new JLabel("Enter the length: ",
        SwingConstants.RIGHT);
        widthL = new JLabel("Enter the width: ",
        SwingConstants.RIGHT);
        areaL = new JLabel("Area: ", SwingConstants.RIGHT);
        perimeterL = new JLabel("Perimeter: ",
        SwingConstants.RIGHT);
    }
```

```java
//Create the four text fields
lengthTF = new JTextField(10);
widthTF = new JTextField(10);
areaTF = new JTextField(10);
perimeterTF = new JTextField(10);
```

```java
//Create Calculate Button
calculateB = new JButton("Calculate");
cbHandler = new CalculateButtonHandler();
calculateB.addActionListener(cbHandler);
```

```java
//Create Exit Button
exitB = new JButton("Exit");
ebHandler = new ExitButtonHandler();
exitB.addActionListener(ebHandler);
```

```java
//Set the title of the window
setTitle("Area and Perimeter of a Rectangle");
```

```java
//Get the container
Container pane = getContentPane();
```

```java
//Set the layout
pane.setLayout(new GridLayout(5, 2));
```

```java
//Place the components in the pane
pane.add(lengthL);
pane.add(lengthTF);
pane.add(widthL);
pane.add(widthTF);
pane.add(areaL);
pane.add(areaTF);
pane.add(perimeterL);
pane.add(perimeterTF);
pane.add(calculateB);
pane.add(exitB);
```

```java
//Set the size of the window and display it
setSize(WIDTH, HEIGHT);
setVisible(true);
setDefaultCloseOperation(EXIT_ON_CLOSE);
}
```

```java
private class CalculateButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        double width, length, area, perimeter;

        length = Double.parseDouble(lengthTF.getText());
        width = Double.parseDouble(widthTF.getText());
        area = length * width;
        perimeter = 2 * (length + width);

        areaTF.setText("" + area);
        perimeterTF.setText("" + perimeter);
    }
}

private class ExitButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        System.exit(0);
    }
}

public static void main(String[] args)
{
    RectangleProgram rectObject = new RectangleProgram();
}
```

示例运行：（图6-8显示了示例运行。）

![](img/385f0ac1812333f7bf8ea10e955cbe13_391_0.png)

## 编程示例：温度转换

编写一个程序，创建图6-9所示的GUI，用于将温度从华氏度转换为摄氏度，并从摄氏度转换为华氏度。

![](img/385f0ac1812333f7bf8ea10e955cbe13_392_0.png)

图6-9 温度转换程序的GUI

当用户在标签“Temp in Celsius:”旁边的文本字段中输入温度并按下回车键时，程序会在标签“Temp in Fahrenheit:”旁边的文本字段中显示等效温度。同样，当用户输入华氏温度并按下回车键时，程序会显示等效的摄氏温度。

输入：华氏度或摄氏度的温度

输出：如果输入是华氏度，则为摄氏度温度；如果输入是摄氏度，则为华氏度温度

## 问题分析、GUI设计和算法设计

假设变量celsius表示摄氏温度，变量fahrenheit表示华氏温度。如果用户输入华氏温度，则计算等效摄氏温度的公式为：

```
celsius = (5.0 / 9.0) * (fahrenheit - 32)
```

例如，如果fahrenheit为98.6，则：

```
celsius = 5.0 / 9.0 * (98.6 - 32) = 37.00
```

同样，如果用户输入摄氏温度，则计算等效华氏温度的公式为：

```
fahrenheit = 9.0 / 5.0 * celsius + 32
```

例如，如果celsius为20，则：

```
fahrenheit = 9.0 / 5.0 * 20 + 32 = 68.0
```

图6-9的GUI包含一个窗口、一个容器、两个标签和两个文本字段。标签和文本字段放置在窗口的容器中。与本章前面的矩形程序一样，我们可以通过使应用程序扩展JFrame类来创建窗口。要访问容器，我们将使用Container类型的引用变量。要创建标签，我们使用JLabel类型的对象；要创建文本字段，我们使用JTextField类型的对象。假设我们有以下声明：

```java
JLabel celsiusLabel;        //label Celsius
JLabel fahrenheitLabel;     //label Fahrenheit
JTextField celsiusTF;       //text field Celsius
JTextField fahrenheitTF;    //text field Fahrenheit
```

当用户在文本字段celsiusTF中输入温度并按下回车键时，我们希望程序在文本字段fahrenheitTF中显示等效温度，反之亦然。

请记住，单击JButton时，它会生成一个动作事件。此外，动作事件由接口ActionListener的方法actionPerformed处理。同样，在文本字段中按下回车键时，也会生成一个动作事件。因此，我们可以向文本字段celsiusTF和fahrenheitTF注册动作事件监听器以采取适当操作。

基于此分析和图6-9所示的GUI，您可以按以下方式设计事件驱动算法：

- 1. 在每个文本字段中设置一个监听器。
- 2. 向每个文本字段注册一个事件处理程序。
- 3. 让每个与文本字段注册的事件处理程序执行以下操作：
  - a. 一旦用户按下回车键，即从文本字段获取数据。
  - b. 应用相应的公式执行转换。
  - c. 设置另一个文本字段的值。

向文本字段添加事件监听器并注册该监听器的过程，与本章前面向JButton注册事件监听器的过程类似。（此过程将在本编程示例中稍后描述。）

程序的输入要么是摄氏温度，要么是华氏温度。如果输入是摄氏度的值，则程序计算等效的华氏温度。同样，如果输入是华氏度的值，则程序计算等效的摄氏温度。因此，程序需要以下变量：

```java
double celsius;        //variable to hold Celsius
double fahrenheit;     //variable to hold Fahrenheit
```

请注意，这些变量在每个事件处理程序中都需要。

将温度从华氏度转换为摄氏度以及反之的公式使用特殊值32、9.0/5.0和5.0/9.0，我们将它们声明为命名常量，如下所示：

```java
private static final double FTOC = 5.0 / 9.0;
private static final double CTOF = 9.0 / 5.0;
private static final int OFFSET = 32;
```

与GUI一样，您需要两个标签——一个用于标记对应摄氏值的文本字段，另一个用于标记对应华氏值的文本字段。因此，需要以下语句：

```java
private JLabel celsiusLabel; //label Celsius
private JLabel fahrenheitLabel; //label Fahrenheit
```

```java
celsiusLabel = new JLabel("Temp in Celsius: ",
SwingConstants.RIGHT); //object instantiation
fahrenheitLabel = new JLabel("Temp in Fahrenheit: ",
SwingConstants.RIGHT); //object instantiation
```

您还需要两个JTextField对象。所需的Java代码如下：

```java
private JTextField celsiusTF; //text field Celsius
private JTextField fahrenheitTF; //text field Fahrenheit
```

```java
celsiusTF = new JTextField(7); //object instantiation
fahrenheitTF = new JTextField(7); //object instantiation
```

现在您需要一个窗口来显示标签和文本字段。因为窗口是JFrame类型的对象，我们创建的包含应用程序的类将扩展JFrame类的定义。我们将窗口宽度设置为500像素，高度设置为50像素。我们将包含应用程序的类命名为TempConversion。该应用程序将如下所示：

```java
//Java program to convert the temperature from Celsius to
//Fahrenheit and vice versa.
import javax.swing.*;
public class TempConversion extends JFrame
{
    private static final int WIDTH = 500;
    private static final int HEIGHT = 50;
    private static final double FTOC = 5.0 / 9.0;
    private static final double CTOF = 9.0 / 5.0;
    private static final int OFFSET = 32;
```

