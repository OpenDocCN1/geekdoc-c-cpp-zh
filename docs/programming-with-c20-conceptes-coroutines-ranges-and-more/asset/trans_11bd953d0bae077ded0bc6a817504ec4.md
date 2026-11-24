
每个不同大小的缓冲区都会在该代码的二进制大小中产生开销，而这是我们不希望看到的。如果函数复杂或较长，这就会开始成为一个问题。优化器很出色，但它们也有局限性。在大型代码库中，另一个劣势是编译时间。为每个大小实例化这两个函数确实需要一些时间。这是否可接受取决于你项目的各种因素。不必担心或考虑这些劣势会好得多。

这时C++20中的一种新类型登场了：`std::span`。你可以在同名的新头文件中找到`std::span`。让我们先看看应用`std::span`后代码的样子：

```
1 bool Send(std::span<const char> data);
2 void Read(std::span<char> data);
3
4 void Use()
5 {
6     std::array<char, 1'024> buffer{};
7
8     Read(buffer);
9     Send(buffer);
10
11    // some code in-between
12
13    char buffer2[2'048]{};
14
15    Read(buffer2);
16    Send(buffer2);
17 }
```

![](img/803936c2944ddb5f3b4ce388d7d44814_276_0.png)

在这个版本中，我们可以看到，我们将`std::span`代入了Read和Send的函数签名中。模板头也消失了。在Use中，我们可以看到，span可以从`std::array`构造，也可以从char数组构造。

`std::span`提供成员数据来访问其数据，并提供size来获取数据的大小。我们可以询问span类型的对象该对象是否为空，访问第一个（front）或最后一个（back）元素，并可以通过下标运算符访问元素。`std::span`看起来和感觉上很像STL中的其他容器，但std::span与众不同。std::span，就像std::string_view（第117页的Std-Box 3.1），只是对数据的一个视图。这与std::ranges::view毫无关系。std::span只存储指向数据的指针和数据的长度。这意味着std::span所引用的数据必须比span本身存活得更久。否则，我们会遇到未定义行为（UB），因为span所指向的内存不再有效。非常重要的是要注意，std::span是一个非拥有容器！

下面我们看看std::span在内部是如何构造的：

```
template<typename T>
class Span {
  T* mData;
  size_t mSize;

public:
  // constructors
};
```

如前所述，std::span只存储指向数据的指针。相对于std::array的技巧在于，大小是在运行时的构造函数中确定的。我在此处省略了构造函数，因为它们有很多。但重要的基础是，std::span只存储来自其他地方的内存指针。只要你牢记并尊重这一点，std::span就是我们在Send和Read中所看到的那种API的绝佳类型。

## 10.5 source_location：__FUNCTION__的现代方式

在编写某种调试或日志函数时，我们常希望也能获取调用该调试或日志函数的文件名、行号和函数名信息。为了简化这里的示例，我将把日志函数作为调试和日志函数的同义词。我们在§5.6第168页已经见过一个实现，但该实现没有额外的源信息。这类函数最流行的例子大概是assert。每当条件不满足时，assert会宣布这一违规，并包含错误发生处的函数名和行号。那些不得不实现过此类日志函数的人都知道，获取这些额外信息（如行号等）需要一个技巧。

### 10.5.1 编写自定义assert函数

假设我们即将编写一个自定义Assert函数。这个assert应显示触发assert的函数名和行号，以及一条留下线索说明出了什么问题的消息。Assert还有一个条件，即只有在该条件不为真时才会发送assert消息。下面是一个可能的实现。

```
// Assert function taking function, line, condition, and message
void Assert(bool        condition,
            std::string_view msg,
            std::string_view function,
            int            line)
{
    if(not condition) {
        std::clog << function << ':';
        << line        << ' '  // followed by function and line
        << ": "        << msg   << ' '  // and the message
        << '\n';
    }
}
```

这个实现能完成任务。从可用性角度来看，代码并不算出色。用户每次使用都必须到处重复静态信息，以获取函数名和行号。我们可以通过预定义的编译器宏__FUNCTION__和__LINE__来获取它们。这些信息需要在每次调用assert时重复。该实现还存在意外提供错误信息的风险。例如，硬编码的当前行号可能被传递给Assert。重构后，这会导致指向错误的位置。当我们查看STL和C标准提供的assert时，这里并没有这两个参数。原因是assert是一个宏，它会为我们添加这些信息。我们可以为自己的Assert重建此功能：

```
// Macro wrapper to call Assert
#define ASSERT(condition, msg)
Assert(condition,
       msg,
       __FUNCTION__,
       __LINE__) // Get function and line information from caller
```

此处之所以需要宏，是因为宏是我们使用__FUNCTION__和__LINE__来获取调用者值的唯一方式。宏在编译器看到源代码之前就被预处理器替换。经过此预处理步骤后，ASSERT宏会被替换为对Assert的调用，就像我们亲自编写的那样。这是一种非常有用的技术。然而，这种技术也有几个缺点。例如，用户必须了解ASSERT宏。他们仍可能无意中使用assert函数。宏不是类型安全的，因此可能出现各种难以检测的错误。STL的assert宏利用了宏会被预处理的事实。如果未定义NDEBUG，STL assert可以在编译时被禁用。这样，整个表达式就会消失。如果你希望在发布模式下移除assert语句，这很棒。然而，在测试运行后移除代码并不总是可以接受的。例如，移除会改变软件的时序。在一些项目中，assert会永远保留，以确保时序保持不变，并且潜在的错误会导致一致的行为。在这种情况下，宏消失的好处就变成了零。我们真正想要的只是Assert函数，但能自动插入函数名和行号。

使用默认参数似乎可以解决自动插入函数名和行号参数的问题。但这种方法有两个障碍。首先，__FUNCTION__仅在函数上下文中有效，不能作为默认参数。其次，将__LINE__作为函数签名中的默认参数，会使用函数的定义行号，而不是调用函数的行号。因此，这种方法是死胡同。这就是为什么多年来我们不得不使用宏方法的原因。

### 10.5.2 使用C++20编写自定义assert函数

现在我们有了C++20，它为我们带来了一个新的头文件<source_location>，其中定义了同名类型。

```
// Assert function taking condition, message, and source location
void Assert(bool condition,
            std::string_view msg,
            std::source_location location =
                std::source_location::current())
{
if(not condition) {
    std::clog << location.function_name() << " : "
            << location.line() << " : " << msg << '\n';
}
}

void Use()
{
// A call to Assert with information of Use
Assert(1 != 2, "Not met");
}
```

乍一看，我们可以看到，在C++20中，我们不再需要用两个参数传递__FUNCTION__和__LINE__，而是可以使用source_location，它同时提供这两者的信息。我们可以默认构造一个空的source_location对象，也可以使用构造方法current。这种方法在C++世界中非常特殊，是前所未有的。std::source_location::current完成了我们以前需要宏才能做到的事情。这个函数会从调用者处获取信息！假设我们像清单10.13所示那样从Use调用Assert。Location所携带的信息是函数名Use以及在Use中调用Assert的行号。这个新元素使我们能够在不使用宏的情况下构建Assert函数。额外的好处是，这样的Assert是类型安全的，并且信息包含在一个单一对象中。除了函数名和行号，source_location还提供文件名。第281页的表10.1显示了所有成员及其与宏的关系。
