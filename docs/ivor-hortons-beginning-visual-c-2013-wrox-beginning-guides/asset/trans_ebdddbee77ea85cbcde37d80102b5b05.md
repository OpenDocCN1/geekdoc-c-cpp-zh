

构造函数中，aMess 参数是一个左值，因为它有名称，尽管我们可以确定传递给函数的参数是一个右值。这意味着 aMess.m_Text 也是一个左值。如果不是这样，将会调用 CMessage 拷贝构造函数。

同样的问题也出现在这条语句中：

```cpp
motto = motto1 + motto2;
```

如果你查看此输出，你会发现当为 CMessage 对象调用移动赋值运算符时，会出现完全相同的问题。参数的 m_Text 成员被拷贝了，而实际上本可以移动它。

为了修复这些低效问题，你需要一种方法，在 CMessage 类的移动赋值和移动构造函数中强制将 aMess.m_Text 变为右值。实用程序库头文件贴心地为你提供了 std::move() 函数，它正好能完成你想要的操作。该函数会将你传递给它的任何参数作为右值返回。你可以这样修改 CMessage 移动构造函数：

```cpp
CMessage::CMessage(CMessage&& aMess)
{
    cout << "CMessage move constructor called." << endl;
    m_Text = std::move(aMess.m_Text);
}
```

现在，用于设置新对象 m_Text 成员的赋值语句右侧是一个右值，因此将调用 CText 类中的移动赋值运算符函数，而不是拷贝赋值运算符函数。

你可以以类似的方式修改移动赋值运算符函数：

```cpp
CMessage& operator=(CMessage&& aMess)
{
    cout << "CMessage move assignment operator function called." << endl;
    m_Text = std::move(aMess.m_Text);
    return *this; // Return a reference to 1st operand
}
```

std::move() 函数在 utility 头文件中声明，因此你应该在示例中为此添加一个 #include 预处理指令。这个版本是下载中的 Ex8_09A.cpp。如果你再次编译并运行该程序，输出将显示你现在从修改过的两个函数中得到了 CText 移动赋值运算符函数的调用。在类中实现移动构造函数和移动赋值运算符被称为移动语义。

## 默认类成员

牢记编译器可能为类提供的所有默认内容很有用。假设你像这样定义一个类：

```cpp
class MyClass
{
public:
    int data {};
};
```

只有一个数据成员，你可能觉得这个类能做的事情很少，但编译器会提供一些成员。如果你不指定它们，编译器将提供以下定义：

- 默认构造函数：
  ```cpp
  MyClass() {}
  ```
- 执行逐成员拷贝的拷贝构造函数：
  ```cpp
  MyClass(const MyClass& obj) {/* Copy members */}
  ```
- 定义如下的析构函数：
  ```cpp
  ~MyClass() {}
  ```
- 执行逐成员拷贝的默认赋值运算符：
  ```cpp
  MyClass& operator=(const MyClass& obj) {/* Copy members */}
  ```

如果你定义了任何构造函数，默认构造函数将不会被提供。如果你不希望默认拷贝构造函数和赋值运算符生效，则必须自行定义它们。如果你不希望它们被包含在类中，可以使用 = delete 将其标记为删除。你可以使用 default 关键字指定包含编译器提供的默认成员，因此你可以这样定义 MyClass：

```cpp
class MyClass
{
public:
    int data {};
    MyClass() = default; // No-arg constructor
    MyClass(const MyClass& obj) = default; // Copy constructor
    MyClass& operator=(const MyClass& obj) = default; // Assignment operator
    ~MyClass() = default; // Destructor
};
```

以这种方式指定这些成员表明你有意包含它们。

> **警告** Visual C++ 目前尚未实现为类自动提供默认移动构造函数和移动赋值运算符。你无法使用 default 关键字为类生成这些成员，因此需要时必须自行定义它们。这与最新语言标准不一致，后者规定这些成员应默认生成。

## 类模板

你在第 6 章中看到，可以定义一个函数模板，它根据所接受参数的类型或返回值的类型自动生成函数。类也有类似的机制。类模板不是一个类，而是一种用于类的“配方”，编译器使用它来生成类定义。如图 8-4 所示，它类似于函数模板——你通过为模板尖括号中出现的参数（本例中为 T）提供类型来指定一个类。这会生成一个特定的类，称为模板的实例

或特化。从模板创建类的过程称为实例化模板。与函数模板一样，类模板可以有多个参数。

![](img/a15a882028969bf2beb78a417e3d0eec_402_0.png)

图 8-4

当你为每个模板参数提供类型实参来实例化类模板时，会生成一个类定义，因此你可以从单个模板生成任意数量的不同类。类模板的主要用途是定义库类，特别是组织和存储对象集合的容器类。

你通常不会为单个应用程序定义模板，因此不需要经常定义自己的类模板。然而，标准库大量使用了类模板，理解模板的定义方式和工作原理非常重要，因为使用它们存在潜在的陷阱。你将在第 10 章中了解定义容器类的模板。理解类模板的定义方式及其实际工作原理的一个好方法是查看一个示例。

### 定义类模板

我将选择一个简单的示例，不会过分担心误用可能导致的错误而使事情复杂化。假设你想定义能够存储某种类型的多个数据值的类，并提供一个 max() 函数来返回存储值中的最大值。你可以定义一个模板来生成 CSamples 类，用于存储任意类型的样本：

```cpp
template <class T>
class CSamples
{
public:
// Constructor definition to accept an array of samples
CSamples(const T values[], int count)
{
    m_Next = count < maxSamples ? count : maxSamples; // Don't exceed the array
    for(int i{}; i < m_Next; i++)
        m_Values[i] = values[i]; // Store count samples
}

// Constructor to accept a single sample
CSamples(const T& value)
{
    m_Values[0] = value; // Store the sample
    m_Next = 1; // Next is free
}

CSamples() = default; // Default constructor

// Function to add a sample
bool add(const T& value)
{
    bool OK (m_Next < maxSamples); // Indicates there is a free place
    if(OK)
    {
        m_Values[m_Next++] = value; // OK true, so store the value
        return OK;
    }
}

// Function to obtain maximum sample
T max() const
{
    // Set first sample as maximum
    T theMax {m_Values[0]};

    for(int i{1}; i < m_Next; i++) // Check all the samples
        if(m_Values[i] > theMax)
            theMax = m_Values[i]; // Store any larger sample
    return theMax;
}

private:
static const size_t maxSamples {100}; // Maximum number of samples
T m_Values[maxSamples]; // Array to store samples
int m_Next {}; // Index of next free location
};
```

template 关键字表示你正在定义一个模板。其后是尖括号中的类型参数 T，位于 class 关键字和类名之前。这与你用于函数模板的语法基本相同。你可以使用 typename 代替 class 来指定参数。

当你定义此类型的对象时，编译器会为特定的 T 创建 CSamples<T> 类的定义。在模板定义中出现的 T 处，都将被你在对象声明中指定的类型所替换；这会创建与该类型实参对应的类定义。你可以为 T 指定任何类型（基本数据类型或类类型），但它必须

