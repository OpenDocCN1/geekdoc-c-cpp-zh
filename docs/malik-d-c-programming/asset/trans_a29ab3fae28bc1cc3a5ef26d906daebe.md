

## 构造函数和默认参数

构造函数也可以有默认参数。在这种情况下，声明形式参数的规则与在函数中声明默认形式参数的规则相同。此外，带有默认参数的构造函数的实际参数传递遵循带有默认参数的函数的规则。（第 6 章讨论了带有默认参数的函数。）使用定义默认参数的规则，在类 clockType 的定义中，你可以用以下语句替换两个构造函数

```cpp
clockType(int, int, int);
clockType();
```

（回顾在函数原型中，形式参数的名称是可选的。）

```cpp
clockType(int = 0, int = 0, int = 0); // Line 1
```

在实现文件中，此构造函数的定义与带参数的构造函数的定义相同。

如果你用第 1 行的构造函数（带有默认参数的构造函数）替换类 clockType 的构造函数，那么你可以用零个、一个、两个或三个参数声明 clockType 对象，如下所示：

```cpp
clockType clock1; // Line 2
clockType clock2(5); // Line 3
clockType clock3(12, 30); // Line 4
clockType clock4(7, 34, 18); // Line 5
```

clock1 的成员变量初始化为 0。clock2 的成员变量 hr 初始化为 5，clock2 的变量 min 和 sec 初始化为 0。clock3 的成员变量 hr 初始化为 12，clock3 的成员变量 min 初始化为 30，clock3 的成员变量 sec 初始化为 0。clock4 的成员变量 hr 初始化为 7，clock4 的成员变量 min 初始化为 34，clock4 的成员变量 sec 初始化为 18。

使用这些约定，我们可以说，一个没有参数或所有参数都是默认参数的构造函数称为默认构造函数。

## 类和构造函数：注意事项

如前一节所述，构造函数提供对象成员变量的保证初始化。通常，默认构造函数用于将成员变量初始化为某些默认值，并且该构造函数没有参数。带参数的构造函数用于将成员变量初始化为某些特定值。

我们已经看到，如果一个类没有构造函数，那么创建的对象是未初始化的，因为 C++ 在声明变量时不会自动初始化变量。实际上，如果一个类没有构造函数，那么 C++ 会自动提供默认构造函数。但是，这个默认构造函数不会初始化正在声明的对象。

关于类和构造函数需要记住的重要事项如下：

- 如果一个类没有构造函数，C++ 会自动提供默认构造函数。但是，声明的对象仍然是未初始化的。

- 另一方面，假设一个类，比如说 dummyClass，包含带参数的构造函数，但不包含默认构造函数。在这种情况下，C++ 不会为类 dummyClass 提供默认构造函数。因此，在声明类 dummyClass 的对象时，我们必须在其声明中包含适当的参数。

以下代码进一步说明了这一点。考虑以下类的定义：

```cpp
class dummyClass
{
public:
    void print() const;
    dummyClass(int dX, int dY);

private:
    int x;
    int y;
};
```

类 dummyClass 有一个带参数的构造函数。它没有为其编写默认构造函数，C++ 也不会自动提供一个，因为至少为其编写了一个构造函数。鉴于类 dummyClass 的此定义，以下对象声明是合法的：

```cpp
dummyClass myObject(10, 25); // object declaration is legal
```

但是，因为类 dummyClass 不包含默认构造函数，以下声明是不正确的，并会生成语法错误：

```cpp
dummyClass dummyObject; // incorrect object declaration
```

因此，为了避免此类陷阱，如果一个类有构造函数，那么该类也应该包含默认构造函数。

## 数据成员的内联初始化和默认构造函数

C++11 标准允许在类中声明数据成员时对其进行初始化。例如，类 clockType 的定义也可以写成如下形式：

```cpp
class clockType
{
public:
    void setTime(int, int, int);
    void getTime(int&, int&, int&) const;
    void printTime() const;
    void incrementSeconds();
    void incrementMinutes();
    void incrementHours();
    bool equalTime(const clockType&) const;
    clockType(int, int, int); //constructor with parameters
private:
    int hr = 0;
    int min = 0;
    int sec = 0;
};
```

在这个类定义中，数据成员 hr、min 和 sec 既被声明又被初始化。这称为数据成员的内联初始化，在许多情况下消除了声明默认构造函数的需要。当不带参数声明类 clockType 的对象时，则对象使用内联初始化的值进行初始化。如果带参数声明对象，则带参数的构造函数会覆盖默认值。例如，考虑以下语句：

```cpp
clockType myTime;
clockType yourTime(3, 40, 18);
```

myTime 的 hr、min 和 sec 均设置为 0，而 yourTime 的 hr、min 和 sec 分别设置为 3、40 和 18。

在编写本书时，我们用来创建和测试代码的编译器尚未实现 C++11 的此功能。因此，我们将继续在类定义中包含默认构造函数。

## 类对象（变量）数组和构造函数

如果一个类有构造函数，并且你声明了该类对象的数组，那么该类应该有默认构造函数。默认构造函数通常用于初始化每个（数组）类对象。

例如，如果你声明一个包含 100 个类对象的数组，那么为每个组件指定不同的构造函数是不切实际的（如果不是不可能的话）。（我们将在本节末尾进一步说明这一点。）

假设你有 100 名按小时计薪的员工，你需要跟踪他们的到达和离开时间。你可以声明两个数组——arrivalTimeEmp 和 departureTimeEmp——每个包含 100 个组件，其中每个组件都是 clockType 类型的对象。

考虑以下语句：

```cpp
clockType arrivalTimeEmp[100];      // Line 1
```

第 1 行的语句创建对象数组 arrivalTimeEmp[0]、arrivalTimeEmp[1]、...、arrivalTimeEmp[99]，如图 10-8 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_728_0.png)

你现在可以使用类 clockType 的函数来操作每个员工的时间。例如，以下语句将第 50 名员工的到达时间（即 hr、min 和 sec）分别设置为 8、5 和 10（参见图 10-9）。

```cpp
arrivalTimeEmp[49].setTime(8, 5, 10); // Line 2
```

![](img/aa84ba351d82a9d82a66bc1df372151c_728_1.png)

要输出每个员工的到达时间，你可以使用一个循环，例如如下所示：

```cpp
for (int j = 0; j < 100; j++) // Line 3
{
   cout << "Employee " << (j + 1)
        << " arrival time: ";
   arrivalTimeEmp[j].printTime(); // Line 4
   cout << endl;
}
```

第 4 行的语句以 hr:min:sec 的形式输出员工的到达时间。

要跟踪每个员工的离开时间，你可以使用数组 departureTimeEmp。

同样，你可以使用数组来管理姓名列表或其他对象。

在结束关于类对象数组的讨论之前，我们想指出以下几点。本节开头指出，如果你声明一个类对象数组，并且该类有构造函数，那么该类应该有默认构造函数。编译器使用默认构造函数来初始化对象数组。如果数组大小很大，那么为每个对象指定一个不同的带参数的构造函数是不切实际的。对于小型数组，我们可以设法为每个对象指定一个不同的带参数的构造函数。

例如，以下语句声明 clocks 为一个包含两个组件的数组。第一个组件的成员变量分别初始化为 8、35 和 42。第二个组件的成员变量分别初始化为 6、52 和 39。

```cpp
clockType clocks[2] = {clockType(8, 35, 42), clockType(6, 52, 39)};
```

事实上，表达式 clockType (8, 35, 42) 创建类 clockType 的一个匿名对象；将其成员变量分别初始化为 8、35 和 42；然后使用成员复制来初始化对象 clocks[0]。

考虑以下语句，它创建对象 myClock 并将其成员变量分别初始化为 10、45 和 38。这就是我们创建和初始化对象的方式。事实上，语句：

```cpp
clockType myClock(10, 45, 38);
```

等效于语句：

```cpp
clockType myClock = clockType(10, 45, 38);
```

但是，第一个语句更高效。它不需要先创建一个匿名对象，然后再进行成员复制来初始化 myClock。

我们在这里强调的主要观点，也是我们在前一节中讨论过的观点如下：为了避免任何陷阱，如果一个类有构造函数，那么它也应该有默认构造函数。

## 析构函数

与构造函数一样，析构函数也是函数。此外，与构造函数一样，析构函数没有类型。也就是说，它既不是返回值的函数，也不是 void 函数。但是，一个类只能有一个析构函数，并且析构函数没有参数。析构函数的名称是波浪号字符（~），后跟类名。例如，类 clockType 的析构函数名称为：

```cpp
~clockType();
```

