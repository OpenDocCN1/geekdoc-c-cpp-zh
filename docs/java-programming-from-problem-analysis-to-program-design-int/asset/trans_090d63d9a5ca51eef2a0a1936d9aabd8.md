
方法 actionPerformed 的定义是：

```java
public void actionPerformed(ActionEvent e)
{
   String resultStr;                           //Step 1

   String str = String.valueOf(e.getActionCommand()); //Steps 1 and 2
   char ch = str.charAt(0);                   //Steps 1 and 3

   switch (ch)                                //Step 4
   {
      case '0':                               //Step 4a
      case '1':
      case '2':
      case '3':
      case '4':
      case '5':
      case '6':
      case '7':
      case '8':
      case '9':
         if (firstInput)
         {
            numStr1 = numStr1 + ch;
            displayText.setText(numStr1);
         }
         else
         {
            numStr2 = numStr2 + ch;
            displayText.setText(numStr2);
         }
         break;

      case '+':                               //Step 4b
      case '-':
      case '*':
      case '/':
         op = ch;
         firstInput = false;
         break;

      case '=':                               //Step 4c
         resultStr = evaluate();
         displayText.setText(resultStr);
         numStr1 = resultStr;
         numStr2 = "";
         firstInput = false;
         break;

      case 'C':
         displayText.setText("");
         numStr1 = "";
         numStr2 = "";
         firstInput = true;
         break;
   }
}
```

方法 evaluate 执行一个操作，并将操作结果作为字符串返回。该方法还处理各种异常，例如除以零和数字格式错误（当其中一个数字字符串为空时发生）。该方法的定义是：

```java
private String evaluate()
{
    final char beep = '\u0007';
    try
    {
        int num1 = Integer.parseInt(numStr1);
        int num2 = Integer.parseInt(numStr2);
        int result = 0;

        switch (op)
        {
        case '+':
            result = num1 + num2;
            break;

        case '-':
            result = num1 - num2;
            break;

        case '*':
            result = num1 * num2;
            break;

        case '/':
            result = num1 / num2;
        }

        return String.valueOf(result);
    }
    catch (ArithmeticException e)
    {
        System.out.print(beep);
        return "ERROR: " + e.getMessage();
    }
    catch (NumberFormatException e)
    {
        System.out.print(beep);
        if (numStr1.equals(""))
            return "ERROR: Invalid First Number";
        else
            return "ERROR: Invalid Second Number";
    }
    catch (Exception e)
    {
        System.out.print(beep);
        return "ERROR";
    }
}
```

在编写完整程序之前，我们还必须做一件事。当用户单击窗口关闭按钮时，程序必须终止。单击窗口关闭按钮会生成一个窗口事件。因此，我们必须创建一个 WindowListener 对象，并注册包含应用程序的类的对象，因为该类扩展了类 JFrame 的定义。窗口事件由接口 WindowListener 处理。为了在用户单击窗口关闭按钮时终止程序，我们必须提供接口 WindowListener 的方法 windowClosing 的定义。因为接口 WindowListener 包含多个方法，而我们只想使用方法 windowClosing，所以我们使用匿名类机制来创建和注册窗口事件对象。为此，我们使包含应用程序的类使用类 WindowAdapter 来创建和注册窗口事件对象。创建和注册窗口事件对象通过以下语句完成：

```java
this.addWindowListener(new WindowAdapter()
{
    public void windowClosing(WindowEvent e)
    {
        System.exit(0);
    }
});
```

我们现在可以概述程序清单。

## 程序清单

```java
//********************************************************************
//  Author: D.S. Malik
//
//  GUI Calculator Program
//
//  This program implements the arithmetic operations.
//********************************************************************
```

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.io.*;

public class Calculator extends JFrame implements ActionListener
{
    private JTextField displayText = new JTextField(30);
    private JButton[] button = new JButton[16];

    private String[] keys = {"7", "8", "9", "/",
        "4", "5", "6", "*",
        "1", "2", "3", "-",
        "0", ".", "=", "+"};

    private String numStr1 = "";
    private String numStr2 = "";

    private char op;
    private boolean firstInput = true;

    public Calculator()
    {
        setTitle("My Calculator");
        setSize(230, 200);
        Container pane = getContentPane();

        pane.setLayout(null);

        displayText.setSize(200, 30);
        displayText.setLocation(10, 10);
        pane.add(displayText);

        int x, y;

        x = 10;
        y = 40;

        for (int ind = 0; ind < 16; ind++)
        {
            button[ind] = new JButton(keys[ind]);
            button[ind].addActionListener(this);
            button[ind].setSize(50, 30);
            button[ind].setLocation(x, y);
            pane.add(button[ind]);
            x = x + 50;

            if ((ind + 1) % 4 == 0)
            {
                x = 10;
                y = y + 30;
            }
        }

        this.addWindowListener(new WindowAdapter()
        {
            public void windowClosing(WindowEvent e)
            {
                System.exit(0);
            }
        });
        setVisible(true);

        //Place the definition of the method actionPerformed
        //as described here

        //Place the definition of the method evaluate
        //as described here
    }

    public static void main(String[] args)
    {
        Calculator C = new Calculator();
    }
}
```

示例运行 1：在此示例运行中（参见图 11-9），用户输入了数字 34 和 25、操作 + 以及 =。结果显示在底部显示区域。

![](img/385f0ac1812333f7bf8ea10e955cbe13_811_0.png)

图 11-9 添加数字 34 和 25

示例运行 2：在此示例运行中（参见图 11-10），用户尝试除以 0，导致出现错误消息。

![](img/385f0ac1812333f7bf8ea10e955cbe13_812_0.png)

图 11-10 尝试除以 0

## 快速复习

- 1. 异常是特定异常类的对象。Java 通过提供多个异常类为异常处理提供了广泛支持。Java 还允许用户创建和实现自己的异常类。
- 2. try/catch/finally 块用于处理程序中的异常。
- 3. 可能生成异常的语句放在 try 块中。try 块还包含在发生异常时不应执行的语句。
- 4. try 块后面跟着零个或多个 catch 块。
- 5. catch 块指定它可以捕获的异常类型，并包含异常处理程序。
- 6. 最后一个 catch 块后面可能跟着 finally 块，也可能不跟。
- 7. finally 块中包含的代码始终执行，无论是否发生异常，除非程序通过调用方法 System.exit 从 try 块中提前退出。
- 8. 如果 try 块后面没有跟 catch 块，那么它必须有 finally 块。
- 9. 当发生异常时，会创建特定异常类的一个对象。
- 10. catch 块可以捕获特定类型的所有异常或所有类型的异常。
- 11. catch 块的标题指定它处理的异常类型。
- 12. 类 Throwable（派生自类 Object）是类 Exception 的超类。
- 13. 类 Throwable 的方法 getMessage、printStackTrace 和 toString 是 public 的，因此被类 Throwable 的子类继承。
- 14. 方法 getMessage 返回存储在异常对象中的详细消息的字符串。
- 15. 方法 toString（在类 Exception 中）返回存储在异常对象中的详细消息以及异常类的名称。
- 16. 类 Exception 及其子类旨在捕获程序执行期间应捕获和处理的异常，从而使程序更加健壮。
- 17. 类 Exception 是设计用于处理异常的类的超类。
- 18. 类 Exception 包含在包 java.lang 中。
- 19. 用于处理 I/O 异常（例如文件未找到异常）的类包含在包 java.io 中。
- 20. 类 InputMismatchException 包含在包 java.util 中。
- 21. 用于处理数字格式异常和算术异常（例如除以零）的类包含在包 java.lang 中。
- 22. 通常，异常类放在包含抛出这些异常的方法的包中。
- 23. Java 的预定义异常分为两类——受检异常和未受检异常。
- 24. 任何可以被编译器识别的异常称为受检异常。
- 25. 未受检异常是编译器不识别的异常。
- 26. 通常，catch 块执行以下操作之一：
  - 完全处理异常。
  - 部分处理异常。在这种情况下，catch 块要么重新抛出相同的异常，要么抛出另一个异常供调用环境处理异常。
  - 重新抛出相同的异常供调用环境处理异常。
- 27. 由 catch 块捕获的异常重新抛出的一般语法是：
  ```
  throw exceptionReference;
  ```
- 28. 抛出您自己的异常对象的一般语法是：
  ```
  throw new ExceptionClassName(messageString);
  ```
- 29. 方法 printStackTrace 用于确定方法被调用的顺序以及异常被处理的位置。
- 30. 您定义的异常类扩展类 Exception 或其子类之一。
- 31. 动作事件通过适当实现接口 ActionListener 来处理。
