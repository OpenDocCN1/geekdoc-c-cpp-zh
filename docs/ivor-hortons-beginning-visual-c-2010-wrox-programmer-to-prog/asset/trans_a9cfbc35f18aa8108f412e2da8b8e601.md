

```
CMessage& operator=(CMessage& aMess)
{
    cout << "Message move assignment operator function called." << endl;
    text = std::move(aMess.text);
    return *this; // Return a reference to last operand
}
```

`std::move()` 函数在 `utility` 头文件中声明，因此你需要向示例中添加一条针对它的 `#include` 指令。如果你重新编译程序并再次执行它，输出将显示你现在从两个修改过的函数中得到了 `CText` 移动赋值运算符函数被调用。

## 类模板

你在第 6 章中已经看到，可以定义一个函数模板，它会根据所接受参数的类型或返回值的类型自动生成函数。C++ 为类提供了类似的机制。类模板本身并不是一个类，而是一种类的“配方”，编译器会使用它来生成类的代码。如图 8-5 所示，它类似于函数模板——你通过指定模板中尖括号内出现的参数（本例中为 T）的类型来确定你想要生成的类。这样做会生成一个特定的类，称为类模板的一个实例。从模板创建类的过程称为实例化模板。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_518_0.png)

图 8-5

当你为特定类型实例化模板类的对象时，会生成相应的类定义，因此你可以从一个类模板生成任意数量的不同类。通过查看示例，你将很好地了解这在实践中是如何工作的。

## 定义类模板

我将选择一个简单的示例来说明如何定义和使用类模板，并且不会过分担心误用可能导致的错误，以免使事情复杂化。假设你想定义一些类，用于存储若干数据样本，并且每个类都要提供一个 Max() 函数来确定存储样本中的最大值。这个函数将与你在第 6 章函数模板讨论中看到的函数类似。你可以定义一个类模板，它将生成一个名为 CSamples 的类，用于存储你想要的任何类型的样本：

```
template <class T>
class CSamples
{
public:
    // Constructor definition to accept an array of samples
    CSamples(const T values[], int count)
    {
        m_Free = count < 100 ? count : 100; // Don't exceed the array
        for(int i = 0; i < m_Free; i++)
            m_Values[i] = values[i]; // Store count number of samples
    }

    // Constructor to accept a single sample
    CSamples(const T& value)
    {
        m_Values[0] = value; // Store the sample
        m_Free = 1; // Next is free
    }

    // Default constructor
    CSamples() : m_Free(0) { } // Nothing stored, so first is free

    // Function to add a sample
    bool Add(const T& value)
    {
        bool OK = m_Free < 100; // Indicates there is a free place
        if(OK)
            m_Values[m_Free++] = value; // OK true, so store the value
        return OK;
    }

    // Function to obtain maximum sample
    T Max() const
    {
        // Set first sample or 0 as maximum
        T theMax = m_Free ? m_Values[0] : 0;

        for(int i = 1; i < m_Free; i++) // Check all the samples
            if(m_Values[i] > theMax)
                theMax = m_Values[i]; // Store any larger sample
        return theMax;
    }

private:
    T m_Values[100];       // Array to store samples
    int m_Free;             // Index of free location in m_Values
};
```

为了表明你正在定义模板而不是普通类，你需要在 `class` 关键字和类名 `CSamples` 之前，插入尖括号内的 `template` 关键字和类型参数 `T`。这基本上与你在第 6 章中定义函数模板时使用的语法相同。参数 `T` 是类型变量，在你声明类对象时会被特定类型替换。在类定义中，无论参数 `T` 出现在哪里，都会被你在对象声明中指定的类型替换；这样就创建了与该类型对应的类定义。你可以指定任何类型（基本数据类型或类类型），但当然，它在类模板的上下文中必须有意义。你用来从模板实例化类的任何类类型，都必须定义模板成员函数将与这些对象一起使用的所有运算符。例如，如果你的类没有实现 `operator<()`，那么它将无法与上面的 `CSamples` 类模板一起使用。通常，如果你需要，可以在类模板中指定多个参数。我将在本章稍后再回到这种可能性。

回到示例，存储样本的数组类型指定为 `T`。因此，当你声明 `CSamples` 对象时，该数组将是你为 `T` 指定的任何类型的数组。如你所见，你还在类的两个构造函数以及 `Add()` 和 `Max()` 函数中使用了类型 `T`。当你使用模板实例化类对象时，这些出现的位置也会被替换。

构造函数支持创建空对象、包含单个样本的对象，以及用样本数组初始化的对象。`Add()` 函数允许一次向对象添加一个样本。你也可以重载此函数以添加一个样本数组。类模板包含一些基本措施，以防止在 `Add()` 函数和接受样本数组的构造函数中超出 `m_Values` 数组的容量。

如前所述，理论上，你可以创建处理任何数据类型的 `CSamples` 类对象：类型 `int`、类型 `double`，或你定义的任何类类型。在实践中，这并不意味着它一定会按预期编译和运行。这完全取决于模板定义的内容，通常，模板只适用于特定范围的类型。例如，`Max()` 函数隐式假设正在处理的任何类型中都可用 `>` 运算符。如果没有，你的程序将无法编译。显然，你通常会定义一个对某些类型有效而对其他类型无效的模板，但无法限制应用于模板的类型。

## 模板成员函数

你可能希望将类模板成员函数的定义放在模板定义之外。这种语法并不特别直观，因此让我们来看看如何操作。你以通常的方式在类模板定义中放置函数声明。例如：

```
template <class T>
class CSamples
{
    // Rest of the template definition...
    T Max() const; // Function to obtain maximum sample
    // Rest of the template definition...
}
```

这声明了 Max() 函数作为类模板的成员，但未对其定义。你现在需要为成员函数的定义创建一个单独的函数模板。你必须使用模板类名称加上尖括号中的参数来标识函数模板所属的类模板：

```
template<class T>
CSamples<T>::Max() const
{
    // Set first sample or 0 as maximum
    T theMax = m_Free ? m_Values[0] : 0;
    for(int i = 1; i < m_Free; i++) // Check all the samples
        if(m_Values[i] > theMax)
            theMax = m_Values[i]; // Store any larger sample
    return theMax;
}
```

你在第 6 章中已经见过函数模板的语法。由于这个函数模板是针对带有参数 T 的类模板的成员，因此这里的函数模板定义应与类模板定义具有相同的参数。在此例中只有一个参数——T——但通常可以有多个。如果类模板有两个或更多参数，那么定义成员函数的每个模板也会有相同数量的参数。

请注意，你只在作用域解析运算符之前放置参数名 T 和类名。这是必要的——参数对于标识从模板生成的函数所属的类至关重要。类型将是 CSamples<T>，无论你在创建类模板实例时为 T 分配什么类型。你的类型被代入类模板以生成类定义，并被代入函数模板以生成类的 Max() 函数定义。从类模板生成的每个类都需要有自己的 Max() 函数定义。

在类模板定义之外定义构造函数或析构函数非常相似。你可以编写接受样本数组的构造函数定义，如下所示：

```
template<class T>
CSamples<T>::CSamples(const T values[], int count)
{
    m_Free = count < 100 ? count : 100; // Don't exceed the array
    for(int i = 0; i < m_Free; i++) // Store count number of samples
        m_Values[i] = values[i];
}
```

构造函数所属的类在模板中以与普通成员函数相同的方式指定。请注意，构造函数名称不需要参数

