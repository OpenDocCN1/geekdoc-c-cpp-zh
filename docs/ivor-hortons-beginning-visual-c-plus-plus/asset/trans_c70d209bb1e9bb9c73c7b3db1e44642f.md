

## 工作原理

```
int inches;

public:
// Create a height from inches value
Height(int ins)
{
    feet = ins/12;
    inches = ins%12;
}

// Create a height from feet and inches
Height(int ft, int ins) : feet(ft), inches(ins)
}

int main(array<System::String ^> ^args)
{
    Height myHeight(Height(6,3));
    Height^ yourHeight(Height(70));
    Height hisHeight(*yourHeight);

    Console::WriteLine("My height is {0}", myHeight);
    Console::WriteLine("Your height is {0}", yourHeight);
    Console::WriteLine("His height is {0}", hisHeight);
    return 0;
}
```

执行此程序将产生以下输出：

```
My height is Height
Your height is Height
His height is Height
```

嗯，输出有点单调，也许不如我们期望的那样，但我们稍后再回到这个问题。在 main() 函数中，你使用以下语句创建三个变量：

```
Height myHeight(Height(6,3));
Height^ yourHeight(Height(70));
Height hisHeight(*yourHeight);
```

第一个变量是 Height 类型，因此表示 6 英尺 3 英寸高度的对象被分配在栈上。第二个变量是 Height^ 类型的句柄，因此表示 5 英尺 10 英寸高度的对象是在 CLR 堆上创建的。第三个变量是另一个栈变量，是 yourHeight 引用的对象的副本。因为 yourHeight 是一个句柄，你必须对其取消引用才能将其赋值给 hisHeight 变量，结果是 hisHeight 包含 yourHeight 引用的对象的副本。值类类型的变量始终包含一个唯一对象，因此两个这样的变量不能引用同一个对象；将一个值类类型的变量赋值给另一个总是涉及复制。当然，多个句柄可以引用同一个对象，将一个句柄的值赋值给另一个句柄只是将地址（或 `nullptr`）从一个复制到另一个，以便两个对象引用同一个对象。

输出由三次 `Console::WriteLine()` 函数调用产生。不幸的是，输出不是值类对象的值，而只是类名。这是怎么发生的？期望输出值是过于乐观了——毕竟，编译器怎么知道它们应该如何呈现？`Height` 对象包含两个值——哪一个应该作为值呈现？类必须有一种方法来在此上下文中使值可用。

## 类中的 ToString() 函数

你定义的每个 C++/CLI 类都有一个 `ToString()` 函数——我将在第 9 章讨论类继承时解释这是如何实现的——它返回一个句柄，指向一个应该表示类对象的字符串。编译器会安排在需要对象的字符串表示时调用对象的 `ToString()` 函数，如果需要，你也可以显式调用它。例如，你可以这样写：

```
double pi(3.142);
Console::WriteLine(pi.ToString());
```

这将 pi 的值作为字符串输出，提供字符串的是在 `System::Double` 类中定义的 `ToString()` 函数。当然，即使不显式调用 `ToString()` 函数，你也会得到相同的输出。

在 `Height` 类中获得的 `ToString()` 函数的默认版本只是输出类名，因为无法事先知道你的类类型的对象应该返回什么字符串值。要在前面的示例中让 `Console::WriteLine()` 函数输出适当的值，你必须向 `Height` 类添加一个 `ToString()` 函数，以你想要的形式呈现对象的值。

添加 `ToString()` 函数后，类的样子如下：

```
// Class representing a height
value class Height
{
private:
  // Records the height in feet and inches
  int feet;
  int inches;
public:
  // Create a height from inches value
  Height(int ins)
  {
    feet = ins/12;
    inches = ins%12;
  }
  // Create a height from feet and inches
  Height(int ft, int ins) : feet(ft), inches(ins)
  // Create a string representation of the object
  virtual String^ ToString() override
  {
      return feet + L" feet " + inches + L" inches";
  };
}
```

ToString() 返回类型前的 virtual 关键字和函数参数列表后的 override 关键字的组合表示，此版本的 ToString() 函数重写了类中默认存在的函数版本。你将在第 9 章中了解更多相关内容。我们新版本的 ToString() 函数现在输出一个表示英尺和英寸高度的字符串。如果将此函数添加到前面示例的类定义中，编译并执行程序时，你将得到以下输出：

```
My height is 6 feet 3 inches
Your height is 5 feet 10 inches
His height is 5 feet 10 inches
```

这更符合你之前期望的结果。从输出可以看出，WriteLine() 函数可以很高兴地处理你通过 Height 句柄引用的 CLR 堆上的对象，以及在栈上创建的 myHeight 和 hisHeight 对象。

## 字段字面量

你用于在英尺和英寸之间转换的因子 12 有些令人困扰。这是所谓的“魔术数字”的一个示例，阅读代码的人必须猜测或推断其意义和来源。在这种情况下，12 很明显，但在许多情况下，计算中数值常数的来源并不那么明显。C++/CLI 具有字段字面量设施，用于向类中引入命名常量，这将解决此问题。以下是如何从 Height 类的单参数构造函数代码中消除魔术数字：

```
value class Height
{
private:
    // Records the height in feet and inches
    int feet;
    int inches;
    literal int inchesPerFoot = 12;
public:
    // Create a height from inches value
    Height(int ins)
    {
        feet = ins / inchesPerFoot;
        inches = ins % inchesPerFoot;
    }
    // Create a height from feet and inches
    Height(int ft, int ins) : feet(ft), inches(ins)
    // Create a string representation of the object
    virtual String^ ToString() override
    {
        return feet + L" feet " + inches + L" inches";
    };
}
```

现在，构造函数使用 inchesPerFoot 名称而不是 12，因此对正在发生的事情毫无疑问。

只要用于指定值的字段名称首先定义，你就可以用其他字段字面量来定义字段字面量的值。例如：

```
value class Height
{
    // Other code...
    literal int inchesPerFoot = 12;
    literal double millimetersPerInch = 25.4;
    literal double millimetersPerFoot = inchesPerFoot*millimetersPerInch;
    // Other code...
}
```

在这里，你将字段字面量 millimetersPerFoot 的值定义为另外两个字段字面量的乘积。如果将 millimetersPerFoot 字段的定义移动到位于另外两个字段之前或其中一个之前，代码将无法编译。

字段字面量只能用常数整数值、枚举值或字符串进行初始化；这显然将字段字面量的可能类型限制为以这种方式可以初始化的类型。你还应该注意，不能使用函数表示法来初始化字段字面量。如果这样做，编译器会认为你正在指定一个函数。当然，字段字面量不能更改。如果你尝试更改 Height 类中 inchesPerFoot 的值，你将从编译器得到以下错误消息：

> "error C3891: 'Height::inchesPerFoot'：字段数据成员不能用作左值"

## 定义引用类类型

引用类在功能上可与原生 C++ 类相比，并且没有值类的限制。但是，与原生 C++ 类不同，引用类没有默认复制构造函数或默认赋值运算符。如果你的类需要支持其中任何一个运算符，你必须显式添加一个函数来提供该功能——你将在下一章中了解如何操作。

