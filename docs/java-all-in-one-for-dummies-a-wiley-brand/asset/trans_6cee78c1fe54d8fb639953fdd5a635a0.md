

除了第二个版本大约需要第一个版本两倍的代码量这一事实之外，这两个应用程序之间到底有什么真正的区别？

简单来说，第一个版本是过程式的，第二个版本是面向对象的。在程序的第一个版本中，应用程序类的 main 方法独自完成应用程序的所有工作。它只是打个招呼。第二个版本定义了一个知道如何向世界打招呼的类，然后从该类创建一个对象，并请求该对象打招呼。应用程序打招呼。它不知道（甚至不关心）Greeter 对象具体是如何打招呼的。它不知道问候语具体会是什么，问候语会使用什么语言，甚至不知道问候语将如何显示。

为了说明这一点，请考虑如果使用清单 1-4 中显示的 Greeter 类而不是清单 1-3 中显示的 Greeter 类会发生什么。这个版本的 Greeter 类使用名为 JOptionPane 的 Java 库类在对话框中显示消息，而不是在控制台窗口中显示。（我不会费心逐条解释这段代码的工作原理，但你可以在下一章中了解更多相关信息。）如果使用这个版本的 Greeter 类运行 HelloApp2 应用程序，你将看到图 1-1 所示的对话框。

## Listing 1-4: Greeter 类的另一个版本

```
// This class creates a Greeter object
// that displays a hello message
// in a dialog box.

import javax.swing.JOptionPane;

public class Greeter
{
   public void sayHello()
   {
      JOptionPane.showMessageDialog(null,
         "Hello, World!", "Greeter",
         JOptionPane.INFORMATION_MESSAGE );
   }
}
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_82_0.png)

这里需要意识到的重要一点是，HelloApp2 类不需要更改即可使用这个新版本的 Greeter 类。相反，你所要做的就是用新 Greeter 类替换旧的 Greeter 类，重新编译 Greeter 类，HelloApp2 类就不会察觉到区别。这是面向对象编程的主要优势之一。

## 导入 Java API 类

你可能已经注意到，清单 1-4 中的 Greeter 类包含以下语句：

```
import javax.swing.JOptionPane;
```

import 语句的目的是让编译器知道程序正在使用一个名为 JOptionPane 的 Java API 定义的类。

因为 Java API 包含成千上万个类，因此需要某种形式的组织来使类更易于访问。Java 通过将类分组为称为包的可管理组来实现这一点。在前面的示例中，包含 JOptionPane 类的包名为 javax.swing。

严格来说，import 语句从来都不是必需的。但是，如果你不使用 import 语句来导入程序使用的 API 类，那么在使用类时必须通过在类名前面列出包名来完全限定类名。因此，如果清单 1-4 中的类没有包含第 5 行的 import 语句，你就必须像这样编写第 11 行：

```
javax.swing.JOptionPane.showMessageDialog(null, "Hello, World!", "Greeting", javax.swing.JOptionPane.INFORMATION_MESSAGE);
```

换句话说，每当引用这个类时，你都必须指定 javax.swing.JOptionPane，而不仅仅是 JOptionPane。

以下是使用 import 语句的一些其他规则：

- import 语句必须出现在类文件的开头，在任何类声明之前。
- 你可以包含尽可能多的 import 语句，以导入程序使用的所有类。
- 你可以通过列出包名后跟星号通配符来导入特定包中的所有类，如下所示：
  ```
  import javax.swing.*;
  ```
- 因为许多程序使用 java.lang 包中包含的类，所以你不需要导入该包。相反，这些类对所有程序都自动可用。System 类定义在 java.lang 包中。因此，你不需要提供 import 语句即可使用此类。

## 第 2 章：使用变量和数据类型

### 本章内容

- 创建正确的变量声明
- 发现原始类型和引用类型之间的区别
- 查看 Java 的内置数据类型
- 介绍字符串
- 从控制台获取输入
- 如果你使用的是旧版 Java，如何获取输入

在本章中，你将了解在 Java 中使用变量的基础知识。变量是使 Java 程序具有通用性的关键。例如，前一章中的 `Hello, World!` 程序相当具体：它们唯一要说的就是“Hello, World!”。但是，使用变量，你可以使这类程序更加通用。你可以更改问候语，使其有时说“Hello, World!”，有时说“Greetings, Foolish Mortals!”。或者你可以个性化问候语，使其说“Hello, Bob!”或“Hello, Amanda!”。

变量也是创建能够执行计算的程序的关键。假设你想创建一个程序，根据圆的半径计算圆的面积。这样的程序使用两个变量：一个表示圆的半径，另一个表示圆的面积。程序要求用户为第一个变量输入一个值。然后它计算第二个变量的值。

### 声明变量

在 Java 中，必须在使用所有变量之前显式声明它们。这条规则与某些语言形成对比——最著名的是 Basic 和早期版本的 Visual Basic，它们允许你使用未经自动声明的变量。

乍一看，允许你使用未显式声明的变量似乎是个不错的主意，但它是由变量名拼写错误引起的错误的常见来源。Java 要求你显式声明变量，以便如果你拼写错误变量名，编译器可以检测到你的错误并显示编译器错误。

变量声明的基本形式如下：

```
type name;
```

以下是一些示例：

```
int x;
String lastName;
double radius;
```

在这些示例中，声明了名为 x、lastName 和 radius 的变量。x 变量保存整数值，lastName 变量保存 String 值，radius 变量保存 double 值。有关这些类型含义的更多信息，请参见本章后面的“使用原始数据类型”部分。在此之前，只需意识到 int 变量可以保存整数（例如 5、1,340 或 –34），double 变量可以保存带有小数部分的数字（例如 0.5、99.97 或 3.1415），而 String 变量可以保存文本值（例如 "Hello, World!" 或 "Jason P. Pinch"）。

请注意，变量声明以分号结尾。这是因为变量声明本身就是一种语句。

变量名遵循与其他 Java 标识符相同的规则，如我在 Book II，第 1 章中所述，有关详细信息，请参见该章。简而言之，变量名可以是字母、数字、下划线和美元符号的任意组合，但必须以字母开头。大多数程序员更喜欢用小写字母开头变量名，并将名称中各个单词的首字母大写。例如，firstName 和 salesTaxRate 是典型的变量名。

### 在一个语句中声明两个或多个变量

你可以在一个语句中通过用逗号分隔变量名来声明两个或多个相同类型的变量。例如：

```
int x, y, z;
```

这里声明了三个 int 类型的变量，分别名为 x、y 和 z。

作为一条规则，我建议你避免在一个语句中声明多个变量。如果为每个变量提供单独的声明，你的代码会更易于阅读和维护。

### 声明类变量

类变量是类中任何方法都可以访问的变量，包括 main 等静态方法。声明类变量时，需要遵循两条基本规则：

- 必须将声明放在类体中，但不能放在任何类方法内。
- 必须在声明中包含单词 static。单词 static 位于变量类型之前。

以下程序展示了声明名为 helloMessage 的类变量的正确方法：

```java
public class HelloApp
{
    static String helloMessage;

    public static void main(String[] args)
    {
        helloMessage = "Hello, World!";
        System.out.println(helloMessage);
    }
}
```

如你所见，该声明包含单词 static，并放置在 HelloApp 类体中，但不在 main 方法体内。

你不必将类变量声明放在类的开头。有些程序员更喜欢将它们放在类的末尾，如本示例所示：

```java
public class HelloApp
{
    public static void main(String[] args)
    {
        helloMessage = "Hello, World!";
        System.out.println(helloMessage);
    }

    static String helloMessage;
}
```

在这里，helloMessage 变量在 main 方法之后声明。

我认为如果先声明变量，类会更易于阅读，因此你会在本书中看到这种安排。

