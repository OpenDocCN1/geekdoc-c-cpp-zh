

不管怎样。这是新手程序员常见的错误，而且难以发现，所以要当心。

下一节专门介绍用于改变求值顺序的语句，以便我们能够表达比仅按语句编写顺序执行所能得到的更有趣的计算。

## 4.4.1 选择结构

在程序中，如同在生活中，我们常常需要在多种选择中做出抉择。在C++中，这可以通过if语句或switch语句来完成。

### 4.4.1.1 if语句

最简单的选择形式是if语句，它在两个选项之间进行选择。例如：

```
int main()
{
    int a = 0;
    int b = 0;
    cout << "Please enter two integers\n";
    cin >> a >> b;

    if (a<b) // condition
    // 1st alternative (taken if condition is true):
    cout << "max(" << a << "," << b << ") is " << b << "\n";

    else // 2nd alternative (taken if condition is false):
    cout << "max(" << a << "," << b << ") is " << a << "\n";
}
```

if语句在两个选项之间进行选择。如果其条件为真，则执行第一条语句；否则，执行第二条语句。这个概念很简单。大多数基本编程语言特性也是如此。事实上，编程语言中的大多数基本设施，只不过是你在小学（甚至更早）学过的事物的新表示法。例如，你可能在幼儿园就被告知在交通灯处过马路，必须等灯变绿：“如果交通灯是绿色，就走”和“如果交通灯是红色，就等待。”在C++中，这变成类似这样的代码：

```
if (traffic_light==green) go();
```

和

```
if (traffic_light==red) wait();
```

因此，基本概念很简单，但也很容易以过于简单化的方式使用if语句。考虑一下这个程序有什么问题（和往常一样，不包括漏掉#include）：

```
// convert from inches to centimeters or centimeters to inches
// a suffix 'i' or 'c' indicates the unit of the input

int main()
{
    const double cm_per_inch = 2.54; // number of centimeters in an inch
    int length = 1; // length in inches or centimeters
    char unit = 0;
    cout << "Please enter a length followed by a unit (c or i):\n";
    cin >> length >> unit;

    if (unit == 'i')
        cout << length << "in == " << cm_per_inch*length << "cm\n";
    else
        cout << length << "cm == " << length/cm_per_inch << "in\n";
}
```

实际上，这个程序大致按广告所述工作：输入1i，你会得到1in == 2.54cm；输入2.54c，你会得到2.54cm == 1in。试试看；这是很好的练习。

问题是，我们没有测试错误输入。程序假设用户输入正确的内容。条件unit=='i'区分了单位为'i'和所有其他情况。它从不查找'c'。

如果用户输入15f（表示英尺）“只是想看看会发生什么”呢？条件(unit == 'i')将失败，程序将执行else部分（第二个选项），从厘米转换为英寸。当我们输入'f'时，这显然不是我们想要的。

我们必须始终用“错误”输入来测试我们的程序，因为有人最终——无论是有意还是无意——会输入错误的数据。即使用户不理智，程序也应该表现得合理。

这是一个改进版本：

```
// convert from inches to centimeters or centimeters to inches
// a suffix 'i' or 'c' indicates the unit of the input
// any other suffix is an error
```

```
int main()
{
    const double cm_per_inch = 2.54; // number of centimeters in an inch
    int length = 1; // length in inches or centimeters
    char unit = ' '; // a space is not a unit
    cout<<"Please enter a length followed by a unit (c or i):\n";
    cin >> length >> unit;
    if (unit == 'i')
        cout << length << " in == " << cm_per_inch*length << " cm\n";
    else if (unit == 'c')
        cout << length << " cm == " << length/cm_per_inch << " in\n";
    else
        cout << "Sorry, I don't know a unit called " << unit << "\n";
}
```

我们首先测试unit=='i'，然后测试unit=='c'，如果都不是，就说“对不起。”看起来像是我们使用了“else-if语句”，但在C++中并没有这种东西。相反，我们组合了两个if语句。if语句的一般形式是

```
if ( expression ) statement else statement
```

也就是说，一个if，后跟括号中的表达式，后跟一条语句，后跟一个else，后跟一条语句。我们所做的是将一个if语句用作另一个if语句的else部分：

```
if ( expression ) statement else if ( expression ) statement else statement
```

对于我们的程序，这给出了这样的结构：

```
if (unit == 'i')
    ...     // 1st alternative
else if (unit == 'c')
    ...     // 2nd alternative
else
    ...     // 3rd alternative
```

这样，我们可以编写任意复杂的测试，并为每个选项关联一条语句。然而，请记住，代码的一个理想是简单性，而非复杂性。你不能通过编写最复杂的程序来展示你的聪明才智。相反，你通过编写完成工作的最简单代码来展示你的能力。

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_132_0.png)

## 试试看

使用上面的示例作为模型，编写一个将日元、欧元和英镑转换为美元的程序。如果你喜欢现实感，可以在网上查找汇率。

### 4.4.1.2 switch语句

实际上，将unit与'i'和'c'进行比较是最常见的选择形式的一个例子：基于将一个值与多个常数进行比较的选择。这种选择非常常见，以至于C++为其提供了一种特殊的语句：switch语句。我们可以将示例重写为

```
int main()
{
    const double cm_per_inch = 2.54; // number of centimeters in an inch
    int length = 1; // length in inches or centimeters
    char unit = 'a';
    cout<< "Please enter a length followed by a unit (c or i):\n";
    cin >> length >> unit;
    switch (unit) {
    case 'i':
        cout << length << "in == " << cm_per_inch*length << "cm\n";
        break;
    case 'c':
        cout << length << "cm == " << length/cm_per_inch << "in\n";
        break;
    default:
        cout << "Sorry, I don't know a unit called " << unit << "\n";
        break;
    }
}
```

switch语句的语法虽然古老，但仍比嵌套if语句更清晰，尤其是在与许多常数进行比较时。switch后面括号中的值将与一组常数进行比较。每个常数作为case标签的一部分呈现。如果值等于case标签中的常数，则选择该case的语句。每个case以break结束。如果值与任何case标签都不匹配，则选择由default标签标识的语句。你不必提供default，但除非你绝对确定已经列出了每个选项，否则最好提供default。如果你还不知道，编程会教会你，关于任何事情都很难绝对确定（并且正确）。

### 4.4.1.3 switch语句的技术细节

以下是关于switch语句的一些技术细节：

- 1. 我们进行switch的值必须是整型、char或枚举（§9.5）类型。特别是，你不能对字符串进行switch。
- 2. case标签中的值必须是常量表达式（§4.3.1）。特别是，你不能在case标签中使用变量。
- 3. 你不能为两个case标签使用相同的值。
- 4. 你可以为单个case使用多个case标签。
- 5. 不要忘记为每个case加上break。不幸的是，如果你忘记，编译器不会警告你。

例如：

```
int main()    // you can switch only on integers, etc.
{
    cout << "Do you like fish?\n";
    string s;
    cin >> s;
    switch (s) { // error: the value must be of integer, char, or enum type
        case "no":
            // ...
            break;
        case 'yes':
            // ...
            break;
    }
}
```

要基于字符串进行选择，你必须使用if语句或map（第21章）。

switch语句会为针对一组常数进行比较生成优化后的代码。对于较大的常数集，这通常比一系列if语句产生更高效的代码。然而，这意味着case标签值必须是常数且互不相同。例如：

```
int main()    // case labels must be constants
{
    // define alternatives:
    int y = 'y';    // this is going to cause trouble
```

