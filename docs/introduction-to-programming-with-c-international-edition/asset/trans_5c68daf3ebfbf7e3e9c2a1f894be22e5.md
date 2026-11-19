

```cpp
int channel;
int volumeLevel;  // Default volume level is 1
bool on;    // By default TV is off

TV()
{
  channel = 1;  // Default channel is 1
  volumeLevel = 1;  // Default volume level is 1
  on = false;  // By default TV is off
}

void turnOn()
{
  on = true;
}

void turnOff()
{
  on = false;
}

void setChannel(int newChannel)
{
  if (on && newChannel >= 1 && newChannel <= 120)
    channel = newChannel;
}

void setVolume(int newVolumeLevel)
{
  if (on && newVolumeLevel >= 1 && newVolumeLevel <= 7)
    volumeLevel = newVolumeLevel;
}

void channelUp()
{
  if (on && channel < 120)
    channel++;
}

void channelDown()
{
  if (on && channel > 1)
    channel--;
}

void volumeUp()
{
  if (on && volumeLevel < 7)
    volumeLevel++;
}

void volumeDown()
{
  if (on && volumeLevel > 1)
    volumeLevel--;
}

int main()
{
  TV tv1;
  tv1.turnOn();
  tv1.setChannel(30);
  tv1.setVolume(3);

  TV tv2;
  tv2.turnOn();
  tv2.channelUp();
  tv2.channelUp();
  tv2.volumeUp();

  cout << "tv1's channel is " << tv1.channel
       << " and volume level is " << tv1.volumeLevel << endl;
  cout << "tv2's channel is " << tv2.channel
       << " and volume level is " << tv2.volumeLevel << endl;

  return 0;
}
```

tv1的频道为30，音量级别为3
tv2的频道为3，音量级别为2

注意：如果电视未开启，频道和音量级别不会更改。在更改频道或音量级别之前，会检查当前值，以确保频道和音量级别在正确范围内。

程序在第67行和第72行创建两个对象，并调用对象上的函数来执行设置频道和音量级别以及增加频道和音量的操作。程序在第78–81行显示对象的状态。函数使用类似tv1.turnOn()的语法调用（第66行）。数据字段使用类似tv1.channel的语法访问（第78行）。

这些示例让您初步了解了类和对象。您可能对构造函数和对象、访问数据字段以及调用对象的函数有许多疑问。后续章节将详细讨论这些问题。

## 9.4 构造函数

构造函数在创建对象时被调用。

构造函数是一种特殊的函数，具有三个特点：

- 构造函数必须与类本身具有相同的名称。
- 构造函数没有返回类型——甚至不是void。
- 构造函数在创建对象时被调用。构造函数起到初始化对象的作用。

构造函数与定义类的名称完全相同。与常规函数一样，构造函数可以重载（即，具有相同名称但不同签名的多个构造函数），这使得用不同的数据值集构造对象变得容易。在构造函数前加上void关键字是一个常见的错误。例如，

```
void Circle()
{
}
```

大多数C++编译器会报告错误，但有些会将其视为常规函数，而不是构造函数。

构造函数用于初始化数据字段。数据字段radius没有初始值，因此必须在构造函数中对其进行初始化（清单9.1中的第13行和第19行）。请注意，变量（局部或全局）可以在一条语句中声明并初始化，但作为类成员，数据字段不能在声明时初始化。例如，将清单9.1中的第8行替换为以下内容是错误的：

```
double radius = 5; // Wrong for data field declaration
```

类通常提供一个不带参数的构造函数（例如Circle()）。这样的构造函数称为无参数构造函数或无参构造函数。

类可以在没有构造函数的情况下定义。在这种情况下，一个具有空函数体的无参数构造函数会在类中隐式定义。这称为默认构造函数，如果类中没有显式定义构造函数，则会自动提供它。

数据字段可以在构造函数中使用以下语法的初始化列表进行初始化：

```
ClassName(parameterList)
{
    : datafield1(value1), datafield2(value2) // Initializer list
    ...
    // Additional statements if needed
}
```

初始化列表用value1初始化datafield1，用value2初始化datafield2。例如，

![](img/a3e51f581794c1a71fc8822a36605679_372_0.png)

(b)中的构造函数不使用初始化列表，实际上比(a)中的更直观。但是，使用初始化列表是初始化没有无参数构造函数的对象数据字段所必需的。这是配套网站Supplement IV.E中涵盖的高级主题。

## 9.5 构造和使用对象

> 对象的数据和函数可以通过对象名称通过点（.）运算符来访问。

创建对象时会调用构造函数。使用无参数构造函数创建对象的语法是

```
ClassName objectName;
```

例如，以下声明通过调用Circle类的无参数构造函数创建名为circle1的对象。

```
Circle circle1;
```

使用带参数的构造函数创建对象的语法是

```
ClassName objectName(arguments);
```

例如，以下声明通过调用`Circle`类的构造函数并指定半径5.5来创建名为`circle2`的对象。

```
Circle circle2(5.5);
```

在面向对象术语中，对象的成员是指其数据字段和函数。新创建的对象在内存中分配。创建对象后，可以使用点运算符（.），也称为对象成员访问运算符，来访问其数据并调用其函数：

- objectName.dataField引用对象中的数据字段。
- objectName.function(arguments)调用对象上的函数。

例如，`circle1.radius`引用`circle1`中的半径，`circle1.getArea()`在`circle1`上调用`getArea`函数。函数作为对象上的操作被调用。

数据字段`radius`被称为实例成员变量或简称实例变量，因为它依赖于特定实例。出于同样的原因，函数`getArea`被称为实例成员函数或实例函数，因为您只能在特定实例上调用它。调用实例函数的对象称为调用对象。

> **注意**
> 定义自定义类时，将类名中每个单词的首字母大写——例如，类名`Circle`、`Rectangle`和`Desk`。C++库中的类名使用小写。对象的命名方式与变量相同。

关于类和对象的以下几点值得注意：

- 您可以使用原始数据类型定义变量。您也可以使用类名声明对象名。从这个意义上说，类也是一种数据类型。
- 在C++中，您可以使用赋值运算符=将一个对象的内容复制到另一个对象。默认情况下，一个对象的每个数据字段都会复制到另一个对象的对应字段中。例如，

```
circle2 = circle1;
```

这将`circle1`中的半径复制到`circle2`。复制后，`circle1`和`circle2`仍然是两个不同的对象，但具有相同的半径。
- 对象名类似于数组名。一旦声明了对象名，它就代表一个对象。它不能被重新赋值以代表另一个对象。从这个意义上说，对象名是一个常量，尽管对象的内容可能会发生变化。成员复制可以更改对象的内容，但不能更改其名称。
- 对象包含数据并可以调用函数。这可能会让您认为对象非常大。但实际上并非如此。数据在对象中物理存储，但函数不存储。由于函数由同一类的所有对象共享，编译器仅创建一个副本以供共享。您可以使用`sizeof`函数找出对象的实际大小。例如，以下代码显示对象`circle1`和`circle2`的大小。它们的大小为8，因为数据字段`radius`是`double`，占用8个字节。

```
Circle circle1;
Circle circle2(5.0);
cout << sizeof(circle1) << endl;
cout << sizeof(circle2) << endl;
```

