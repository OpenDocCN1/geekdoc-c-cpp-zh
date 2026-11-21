

虽然 true 和 false 在表达式中未显式用作运算符，但在布尔表达式以及涉及条件运算符和条件逻辑运算符的表达式中，它们被视为运算符。

- 可重载的一元运算符为：
  - + - ! ~ ++ -- true false

- 可重载的二元运算符为：
  - + - * / % & | ^ ~ == != > < >= <=

- 无法重载以下运算符：
  - = && || ?? ?: checked unchecked new typeof as is

- 无法为内置数据类型重载运算符。例如，无法更改两个 int 之间 + 的含义。

- 当重载二元运算符且它有对应的赋值运算符时，该赋值运算符也会被重载。例如，如果重载了 +，则 += 也会自动重载。

- 某些运算符必须成对重载。例如，重载 == 时，也必须重载 !=；重载 > 时，也必须重载 <。

你已经熟悉其中大约一半的运算符。随着继续学习 C#，你将了解更多其余运算符。

你已经使用过上述列出的许多运算符。如果要将这些运算符包含在自己的类中，必须决定运算符在你的类中表示什么含义。为此，你需要在方法中编写语句来实现该含义。该方法与其他方法一样具有返回类型和参数，但其标识符后面必须跟随要重载的运算符——例如，operator+() 或 operator()。

重载 == 时，也会重载 !=。你会收到关于 Object 类中方法的警告。你将在“继承简介”章节中了解此类；在学习该章节之前，不应尝试重载 ==。

对于重载的一元运算符，方法采用以下格式：
type operator overloadable-operator (type identifier)
对于重载的二元运算符，方法采用以下格式：
type operator overloadable-operator (type identifier, type operand)

例如，假设你创建一个 Book 类，其中每个对象都有标题、页数和价格。进一步假设，作为出版商，你决定将 Book 对象“相加”。也就是说，你想获取两个现有的 Book 并将它们合并为一个。假设你希望新书具有以下特性：

- 新标题是旧标题的组合，中间用单词“and”连接。
- 新书的页数等于原始 Book 的页数之和。
- 与其为新 Book 收取两倍价格，不如决定收取两个原始 Book 中较贵者的价格，外加 $10。

另一家出版商可能会认为“添加 Book”具有不同的含义——例如，添加的 Book 可能具有固定的新价格 $29.99。你在 operator+() 方法中编写的语句取决于你如何为你的类定义添加。你可以编写一个普通方法来执行这些任务，但也可以重载 + 运算符以表示“添加两个 Book”。图 9-32 显示了一个 Book 类，该类为每个字段提供属性，并包含一个带阴影的 operator+() 方法。

```
class Book
{
   public Book(string title, int pages, double price)
   {
      Title = title;
      NumPages = pages;
      Price = price;
   }
   public static Book operator+(Book first, Book second)
   {
      const double EXTRA = 10.00;
      string newTitle = first.Title + " and " +
         second.Title;
      int newPages = first.NumPages + second.NumPages;
      double newPrice;
      if(first.Price > second.Price)
         newPrice = first.Price + EXTRA;
      else
         newPrice = second.Price + EXTRA;
      return(new Book(newTitle, newPages, newPrice));
   }
   public string Title {get; set;}
   public int NumPages {get; set;}
   public double Price {get; set;}
}
```

### 图 9-32 带有重载 + 运算符的 Book 类

图 9-32 中的 operator+() 方法被声明为 public（以便类客户端可以使用它）和 static，这是必需的。该方法是 static 的，因为它不接收对任何对象的 this 引用；相反，要相加的两个对象都是方法的参数。

返回类型是 Book，因为两个 Book 的相加被定义为一个与原始对象值不同的新 Book。

你可以重载 + 运算符，使两个 Book 相加时返回其他类型，但最常见的做法是使两个对象的相加结果为同一类型的“答案”。

Book 类中 operator+() 方法的两个参数都是 Book。因此，当你最终调用此方法时，+ 号两边的数据类型都将是 Book。例如，你可以编写其他方法来添加 Book 和 Employee，或 Book 和 double。

在 operator+() 方法中，语句执行以下任务：

- 声明一个常量以保存从两个现有 Book 创建新 Book 时使用的额外价格。
- 创建一个新字符串，并将其赋值为第一个参数 Book 的标题，加上字符串“and”，再加上第二个参数 Book 的标题。
- 声明一个新整数，并将其赋值为每个参数 Book 的页数之和。
- 声明一个新双精度浮点数，并将其赋值为较贵的原始 Book 的价值加上 $10.00。
- 在 return 语句中，使用新标题、页数和价格创建一个新的匿名 Book（匿名对象没有标识符），并将其返回给调用方法。（而不是匿名 Book，使用两个语句也是完全可以接受的——第一个语句使用相同的参数创建一个命名的 Book，第二个语句返回该命名的 Book。）

请注意，在创建新 Book 标题时，字符串之间的 + 本身也是一个重载运算符；连接字符串与添加 int 或 double 是不同的操作。

可以重写图 9-32 中 Book 类的 operator+() 方法，使所有工作都在 return 语句中完成。例如：

```
public static Book operator+(Book first, Book second)
{
   const double EXTRA = 10.00;
   return new Book(first.Title + " and " + second.Title,
      first.NumPages + second.NumPages,
      first.Price > second.Price ? first.Price + EXTRA :
      second.Price + EXTRA);
}
```

图 9-33 显示了一个可以使用 Book 类中 + 运算符的客户端程序。它首先声明三个 Book，然后将两个 Book 相加并将结果赋给第三个。当 book1 和 book2 相加时，会调用 operator+() 方法。返回的 Book 被赋给 book3，然后显示出来。图 9-34 显示了结果。

```
using System;
public class AddBooks
{
    public static void Main()
    {
        Book book1 = new Book("Silas Marner", 350, 15.95);
        Book book2 = new Book("Moby Dick", 250, 16.00);
        Book book3;
        book3 = book1 + book2;
        Console.WriteLine("The new book is \"{0}\"",
            book3.Title);
        Console.WriteLine("It has {0} pages and costs {1}",
            book3.NumPages, book3.Price.ToString("C"));
    }
}
```

### 图 9-33 AddBooks 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_416_0.png)

### 图 9-34 AddBooks 程序的输出

由于每个加法操作都返回一个 Book，因此可以在诸如 `collection = book1 + book2 + book3;` 的语句中链式加法（假设所有变量都已声明为 Book 对象）。在此示例中，`book1` 和 `book2` 将被相加，返回一个临时 Book。然后，临时 Book 和 `book3` 将被相加，返回另一个临时 Book，该临时 Book 将被赋给 `collection`。

在 Book 类中，重载运算符需要许多语句；然而，在客户端类中，仅在对象之间键入 `a + b` 就能让程序员直观地使用对象和运算符。你可以在运算符方法中编写任何想要的语句。但是，为了清晰起见，你应该编写直观上与运算符常见用法具有相同含义的语句。例如，虽然你可以重载运算符 `*` 方法来显示 Book 的标题和价格，而不是执行乘法，但这将是一种不良的编程技术。

观看视频“重载运算符”。

重载运算符时，方法的至少一个参数必须是包含类的成员。换句话说，在 Book 类中，你可以重载运算符 `*` 来将 Book 与整数相乘，但不能重载运算符 `*` 来将 double 与整数相乘。

