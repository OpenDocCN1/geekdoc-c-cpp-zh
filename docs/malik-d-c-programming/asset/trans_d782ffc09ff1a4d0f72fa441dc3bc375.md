

```cpp
void testTime(const clockType& otherClock)
{
    clockType dClock;
    .
    .
    .
}
```

函数 testTime 包含一个引用参数 otherClock。参数 otherClock 使用关键字 const 声明。因此，在调用函数 testTime 时，形式参数 otherClock 接收实际参数的地址，但 otherClock 不能修改实际参数的内容。例如，执行以下语句后，myClock 的值不会被更改：

```cpp
testTime(myClock);
```

事实上，如果函数 testTime 尝试修改 otherClock，编译器将生成语法错误。

通常，如果你想将类对象声明为值参数，则应使用关键字 const 将其声明为引用参数，如前所述。

请回顾，如果形式参数是值参数，则在函数定义中，你可以更改形式参数的值。也就是说，你可以使用赋值语句更改形式参数的值（当然，这对实际参数没有影响）。但是，如果形式参数是常量引用参数，则不能在函数内使用赋值语句更改其值，也不能使用任何其他函数更改其值。因此，在函数 testTime 的定义中，你不能更改 otherClock 的值。例如，在函数 testTime 的定义中，以下内容是非法的：

```cpp
otherClock.setTime(5, 34, 56); //illegal
otherClock = dClock; //illegal
```

## 成员函数的实现

在定义类 clockType 时，我们只包含了成员函数的函数原型。为了使这些函数正常工作，我们必须编写相关算法。实现这些函数的一种方法是在类本身中提供函数定义，而不是函数原型。不幸的是，类定义将变得非常长且难以理解。提供函数原型而不是函数定义的另一个原因与信息隐藏有关；也就是说，我们想要隐藏对数据操作的细节。我们将在本章后面的“信息隐藏”部分讨论此问题。

接下来，让我们编写类 clockType 的成员函数定义。也就是说，我们将编写函数 setTime、getTime、printTime、incrementSeconds、equalTime 等的定义。因为标识符 setTime、printTime 等是类的局部标识符，我们不能在类外部（直接）引用它们。为了引用这些标识符，我们使用作用域解析运算符 ::（双冒号）。在函数定义的标题中，函数名是类名，后跟作用域解析运算符，再后跟函数名。例如，函数 setTime 的定义如下：

```cpp
void clockType::setTime(int hours, int minutes, int seconds)
{
    if (0 <= hours && hours < 24)
        hr = hours;
    else
        hr = 0;

    if (0 <= minutes && minutes < 60)
        min = minutes;
    else
        min = 0;

    if (0 <= seconds && seconds < 60)
        sec = seconds;
    else
        sec = 0;
}
```

请注意，函数 setTime 的定义会检查 hours、minutes 和 seconds 的有效值。如果这些值超出范围，则成员变量 hr、min 和 sec 将初始化为 0。现在让我们解释一下，当由 clockType 类型的对象访问时，成员函数 setTime 是如何工作的。

成员函数 setTime 是一个 void 函数，并有三个参数。因此：

- 对此函数的调用是一条独立的语句。
- 调用此函数时必须使用三个参数。

此外，请回顾，因为 setTime 是类 clockType 的成员，它可以直接访问成员变量 hr、min 和 sec，如 setTime 的定义所示。

假设 myClock 是 clockType 类型的对象（如前所述声明）。对象 myClock 有三个成员变量，如图 10-4(a) 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_711_0.png)

图 10-4 执行语句 myClock.setTime(3, 48, 52); 前后的 myClock

请考虑以下语句：

```cpp
myClock.setTime(3, 48, 52);
```

现在，函数 setTime 使用参数 3、48 和 52 被调用。因此，函数 setTime 的形式参数 hours、minutes 和 seconds 的值分别为 3、48 和 52。接下来，在语句 myClock.setTime(3, 48, 52); 中，setTime 由对象 myClock 访问。因此，函数 setTime 函数体中引用的三个变量——hr、min 和 sec——是 myClock 的三个成员变量。当函数 setTime 的函数体执行时，hours 的值被复制到 myClock.hr，minutes 的值被复制到 myClock.min，seconds 的值被复制到 myClock.sec。本质上，前一条语句中作为参数传递的值 3、48 和 52，由函数 setTime 赋给 myClock 的三个成员变量（参见函数 setTime 的函数体）。执行前一条语句后，对象 myClock 如图 10-4(b) 所示。

接下来，让我们给出类 clockType 的其他成员函数的定义。这些函数的定义简单且易于遵循：

```cpp
void clockType::getTime(int& hours, int& minutes,
                            int& seconds) const
{
    hours = hr;
    minutes = min;
    seconds = sec;
}
```

```cpp
void clockType::printTime() const
{
    if (hr < 10)
        cout << "0";
    cout << hr << ":";

    if (min < 10)
        cout << "0";
    cout << min << ":";

    if (sec < 10)
        cout << "0";
    cout << sec;
}
```

```cpp
void clockType::incrementHours()
{
    hr++;
    if (hr > 23)
        hr = 0;
}
```

```cpp
void clockType::incrementMinutes()
{
    min++;
    if (min > 59)
    {
        min = 0;
        incrementHours(); //increment hours
    }
}
```

```cpp
void clockType::incrementSeconds()
{
    sec++;
    if (sec > 59)
    {
        sec = 0;
        incrementMinutes(); //increment minutes
    }
}
```

从函数 incrementMinutes 和 incrementSeconds 的定义可以清楚地看出，类的成员函数可以调用类的其他成员函数。

函数 equalTime 具有以下定义：

```cpp
bool clockType::equalTime(const clockType& otherClock) const
{
    return (hr == otherClock.hr
        && min == otherClock.min
        && sec == otherClock.sec);
}
```

让我们看看成员函数 equalTime 是如何工作的。

假设 myClock 和 yourClock 是 clockType 类型的对象，如前所述声明。进一步假设我们有 myClock 和 yourClock，如图 10-5 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_713_0.png)

图 10-5 对象 myClock 和 yourClock

请考虑以下语句：

```cpp
if (myClock.equalTime(yourClock))
..
```

在表达式：

```cpp
myClock.equalTime(yourClock)
```

中，对象 myClock 访问成员函数 equalTime。因为 otherClock 是引用参数，实际参数 yourClock 的地址被传递给形式参数 otherClock，如图 10-6 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_713_1.png)

图 10-6 对象 myClock 和参数 otherClock

otherClock 的成员变量 hr、min 和 sec 的值分别为 14、25 和 54。换句话说，当函数 equalTime 的函数体执行时，otherClock.hr 的值为 14，otherClock.min 的值为 25，otherClock.sec 的值为 54。函数 equalTime 是 myClock 的成员。当函数 equalTime 执行时，函数 equalTime 函数体中的变量 hr、min 和 sec 是对象 myClock 的成员变量。因此，myClock 的成员 hr 与 otherClock.hr 进行比较，myClock 的成员 min 与 otherClock.min 进行比较，myClock 的成员 sec 与 otherClock.sec 进行比较。

