

正确地，ADT的实例应*仅*通过构成公共接口的操作来操纵。我们将在本章后面更多地讨论这个问题。

C++不要求你按固定顺序声明公共和私有类成员。默认情况下，类成员是私有的；单词**公共**用于“打开”任何成员以供公共访问。一旦你这样做了，如果你希望将后续成员声明为私有，则必须插入**私有**保留字，就像我们在前面的示例中所做的那样。一个类可以包含任意数量的公共和私有部分。

关于公共与私有可访问性，我们现在可以更充分地描述C++结构体和类之间的区别。C++将结构体定义为一个类，其成员默认全部是公共的。相比之下，类的成员默认是私有的。此外，通常只使用数据——而非函数——作为结构体的成员。请注意，你*可以*将结构体成员声明为私有，并且你*可以*在结构体中包含成员函数——但那样你还不如直接使用类！因此，大多数程序员以传统的C语言方式使用结构体，作为表示记录结构的一种方式，并且仅使用类来实现ADT。

## 风格问题 声明公共和私有类成员

![](img/bd41361c8cd4e736eeb035c1237fbe0f_809_0.png)

由于类的成员默认是私有的，我们可以按如下方式编写**TimeOfDay**类的声明：

```cpp
class TimeOfDay
{
    int hours;
    int minutes;
    int seconds;
public:
    TimeOfDay();
    TimeOfDay(int hours, int minutes, int seconds);
    TimeOfDay Increment() const;
    void Write() const;
    bool Equal(TimeOfDay otherTime) const;
    bool LessThan(TimeOfDay otherTime) const;
};
```

变量hours、minutes和seconds自动为私有。本示例中的公共部分从单词public延伸到类声明的末尾。

我们倾向于将公共部分放在前面，以便将注意力集中在公共接口上，并弱化私有数据表示。这种组织类成员的风格意味着我们必须显式指示哪些成员是私有的，我们还认为这更具自我文档性。

```cpp
class TimeOfDay
{
public:
    TimeOfDay();
    TimeOfDay(int initHours, int initMinutes, int initSeconds);
    TimeOfDay Increment() const;
    void Write() const;
    bool Equal(TimeOfDay otherTime) const;
    bool LessThan(TimeOfDay otherTime) const;
private:
    int hours;
    int minutes;
    int seconds;
};
```

在这个版本中，读者立即就能看到类的公共接口，而且毫无疑问数据成员是私有的。我们在本书余下部分都使用这种风格。

## 实现成员函数

让我们来看看如何实现TimeOfDay类。还有许多微妙的细节我们尚未正式介绍，我们会在过程中指出其中一些。但不用担心：我们稍后会回到管理所有这些问题的C++规则。目前，我们想深入研究一些具体代码，以便你开始了解真实类是如何实现的。

### 构造函数

**TimeOfDay**的构造函数非常简单直接。在默认构造函数中，0被存储在每个数据字段中。

```cpp
TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}
```

在参数化构造函数中，第一个参数存储在**hours**中，第二个存储在**minutes**中，第三个存储在**seconds**中。

```cpp
TimeOfDay::TimeOfDay(int initHours, int initMinutes,
             int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}
```

请注意，类名必须位于每个函数名之前，中间出现`::`作用域解析运算符。这种格式指示函数定义属于哪个类。

### 递增

在这个函数中，我们返回一个新对象，它与当前对象相同，只是被递增了一秒。在C++中，我们也将当前对象称为*实例*，即成员函数被*应用*的对象。请记住，成员函数定义在类中；因此，当你调用其中一个时，它在其类的其他声明上下文中运行。这与我们习惯的函数执行概念不同——成员函数不是在main级别单独运行的。

我们很快将更仔细地查看成员函数执行的语义。目前，只需注意我们使用不同的术语（它被应用的实例）来提醒自己，函数正在不同的环境中执行。

**Increment**的第一步是声明函数被应用的**TimeOfDay**对象的副本。为此，我们需要调用参数化构造函数，传递当前对象的数据成员。

```cpp
TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of Instance
    TimeOfDay result(hours, minutes, seconds); // Constructor call
}
```

请注意，我们没有向**Increment**函数传递任何内容。因为它位于当前对象（实例）内部，所以它可以访问创建新对象所需的所有值。

接下来，递增（副本的）**seconds**数据成员。如果此操作使值大于59，则必须将**seconds**设置为0，并递增**minutes**数据成员。如果它使**minutes**的值大于59，则必须将其设置为0，并递增**hours**数据成员。如果**hours**数据成员大于23，则必须将其设置为0。

```cpp
result.seconds++;    // Increment seconds
if (result.seconds > 59)    // Adjust if seconds carry
{
    result.seconds = 0;
    result.minutes++;    // Adjust if minutes carry
    if (result.minutes > 59)
    {
        result.minutes = 0;
        result.hours++;    // Adjust if hours carry
        if (result.hours > 23)
            result.hours = 0;
    }
}
return result;
}
```

仔细观察在构造函数调用中访问实例成员字段的方式与访问result对象字段的方式之间的区别。我们可以直接引用实例的成员（**hours**、**minutes**、**seconds**）。但是，当我们想要访问另一个对象的成员时，必须使用点表示法，就像我们对结构体所做的那样（result.**hours**、result.**minutes**、result.**seconds**）。

等等——我们如何访问**result**对象的数据成员？它们不是私有的吗？是的，但在C++中，**私有**关键字仅限制客户端代码的访问。在类的实现中，我们被允许访问同一类中任何对象的私有成员。

### 写入

为了使时间格式统一，我们希望为每个字段打印两位数字，因此必须检查每个字段中的值是否为一位数。如果是，则必须在打印值之前打印一个0。同样，请注意没有任何内容传递给**写入**——它会自动访问实例的成员字段。

```cpp
void TimeOfDay::Write() const
{
    if (hours < 10)
        cout << '0';
    cout << hours << ':';
    if (minutes < 10)
        cout << '0';
    cout << minutes << ':';
    if (seconds < 10)
        cout << '0';
    cout << seconds;
}
```

### 小于比较

这个布尔操作比较两个**TimeOfDay**类的对象：第一个是实例，第二个通过函数参数传递。如我们在**递增**中所见，实例的数据成员可以直接访问，但另一个对象的数据成员必须使用点表示法访问。

我们如何比较时间？首先检查小时。如果相同，则检查分钟。如果相同，则检查秒。让我们以算法形式来看这个过程。

| LessThan(输入: otherTime) |
| 返回值: 布尔值 |

