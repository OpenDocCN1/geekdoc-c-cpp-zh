

### EXAMPLE

```
BankAccount::BankAccount(int dollars, int cents,
                   double rate)
         : balance(dollars + 0.01*cents), interest_rate(rate)
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout <<
            "Illegal values for money or interest rate.\n";
        exit(1);
    }
}
```

请注意，初始化值可以用构造函数参数来表示。

### 调用构造函数

当声明对象时，构造函数会自动被调用，但在声明对象时必须为构造函数提供参数。构造函数也可以显式调用，以便为类变量创建新对象。

### 语法（当你有构造函数时，用于对象声明）

```
Class_Name Object_Name(Arguments_for_Constructor);
```

### 示例

```
BankAccount account1(100, 2.3);
```

### 语法（用于显式构造函数调用）

```
Object = Constructor_Name(Arguments_For_Constructor);
```

### 示例

```
account1 = BankAccount(200, 3.5);
```

构造函数必须与其所属的类具有相同的名称。因此，在上述语法描述中，Class_Name 和 Constructor_Name 是相同的标识符。

如果对象是作为动态变量创建的，也可以指定初始化器。

```
BankAccount *myAcct; myAcct = new BankAccount(300, 4.2);
```

### 编程提示 始终包含默认构造函数

C++ 不会总为你定义的类生成默认构造函数。如果你不提供任何构造函数，编译器将生成一个什么都不做的默认构造函数。如果声明了类对象，将调用此构造函数。另一方面，如果你为一个类提供了至少一个构造函数定义，那么 C++ 编译器将不会生成其他构造函数。每次你声明该类型的对象时，C++ 都会查找合适的构造函数定义来使用。如果你在不使用构造函数参数的情况下声明一个对象，C++ 将查找默认构造函数，如果你没有定义默认构造函数，则它找不到任何可用的构造函数。例如，假设你按如下方式定义一个类：

```
class SampleClass
{
public:
   SampleClass(int parameter1, double parameter2);
      Constructor that requires two arguments
   void doStuff();
private:
   int data1;
   double data2;
};
```

你应该将以下方式视为声明 SampleClass 类型对象并调用该类构造函数的合法方式：

```
SampleClass my_object(7, 7.7);
```

然而，你可能会惊讶地发现，以下方式是非法的：

```
SampleClass your_object;
```

编译器将此声明解释为包含对无参数构造函数的调用，但不存在零参数构造函数的定义。你必须要么在 your_object 的声明中添加两个参数，要么添加一个无参数构造函数的构造函数定义。

可用无参数调用的构造函数称为默认构造函数，因为它适用于在不指定任何参数的情况下声明对象的默认情况。由于你有时可能希望在不提供任何构造函数参数的情况下声明对象，因此你应该始终包含一个默认构造函数。SampleClass 的以下重新定义版本包含一个默认构造函数：

```
class SampleClass
{
public:
SampleClass(int parameter1, double parameter2);
SampleClass(); Default constructor
void do_stuff();
private:
int data1; <---
double data2;
};
```

如果你以这种方式重新定义 SampleClass 类，那么之前的 your_object 声明将是合法的。

如果你不希望默认构造函数初始化任何成员变量，可以在实现时简单地给它一个空函数体。以下构造函数定义完全合法。调用时它什么也不做，只是让编译器满意：

```
SampleClass::SampleClass()
{
//Do nothing.
}
```

请注意，如果使用 new 运算符将类创建为动态变量，则会调用默认构造函数。

### 陷阱 无参数构造函数

如果名为 BankAccount 的类的构造函数有两个形式参数，你声明对象并向构造函数提供参数，方式如下：

```
BankAccount account1(100, 2.3);
```

要调用无参数构造函数，你自然会认为应该按如下方式声明对象：

```
BankAccount account2(); // THIS WILL CAUSE PROBLEMS.
```

毕竟，当你调用一个没有参数的函数时，你会包含一对空括号。然而，对于构造函数来说这是错误的。此外，这可能不会产生错误消息，因为它确实有一个非预期的含义。编译器会认为这段代码是名为 account2 的函数的函数声明，该函数不接受参数并返回 BankAccount 类型的值。

当你声明对象并希望 C++ 使用无参数构造函数时，不要包含括号。使用无参数构造函数声明 account2 的正确方式如下：

```
BankAccount account2;
```

然而，如果你在赋值语句中显式调用构造函数，则确实使用括号。如果定义和声明如显示 10.6 所示，那么以下代码将把 account1 的账户余额设置为 $0.00，并将利率设置为 0.0%：

```
account1 = BankAccount();
```

### 无参数构造函数

当你声明对象并希望调用零参数构造函数时，不包含任何括号。例如，要声明对象并向构造函数传递两个参数，你可以执行以下操作：

```
BankAccount account1(100, 2.3);
```

然而，如果你希望使用零参数构造函数，请按如下方式声明对象：

```
BankAccount account1;
```

你不应按如下方式声明对象：

```
BankAccount account1(); //INCORRECT DECLARATION
```

（问题是，此语法声明了一个名为 account1 的函数，该函数返回 BankAccount 对象且没有参数。）

## 自我测试练习

22. 假设你的程序包含以下类定义（以及成员函数的定义）：

```
class YourClass
{
public:
    YourClass(int new_info, char more_new_info);
    YourClass();
    void do_stuff();
private:
    int information;
    char more_information;
};
```

以下哪些是合法的？

- YourClass an_object(42, 'A');
- YourClass another_object;
- YourClass yet_another_object();
- an_object = YourClass(99, 'B');
- an_object = YourClass();
- an_object = YourClass;

23. 你将如何修改显示 10.4 中 DayOfYear 类的定义，使其拥有两个版本的（重载的）构造函数？一个版本应有两个 int 形式参数（一个用于月份，一个用于日期），并应将私有成员变量设置为表示该月份和日期。另一个版本不应有任何形式参数，并应将表示的日期设置为 1 月 1 日。在两个构造函数中均不使用构造函数初始化部分来完成此操作。

24. 重做上一练习，但这次使用构造函数初始化部分来初始化每个构造函数中的所有成员函数。

## 10.3 抽象数据类型

> 我们都知道——《泰晤士报》也知道——但我们假装不知道。
> 弗吉尼亚·伍尔夫，《星期二或星期一》

像 int 这样的数据类型具有某些指定的值，例如 0、1、-1、2 等等。你倾向于认为数据类型就是这些值，但对这些值的操作与值本身同样重要。没有操作，你就无法对这些值做任何有意义的事情。这

