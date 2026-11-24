

看到几辆不同的汽车，整个游戏自然会提供更多。接下来，在 6 中，你会看到一个工厂函数 CreateCar，它可以根据索引创建不同的汽车。此方法对我们的示例至关重要。它了解各种具体汽车类型。基于一个整数值，CreateCar 返回在堆上分配的具体汽车。也许此方法由构建环境创建，具体取决于我们赛车游戏的版本。

有了游戏的这部分最小内容，让我们假设游戏中有一个显示最快可用汽车的对话框。一个专用函数 FastestCar，通过实例化每个可用汽车的对象并比较速度来确定汽车。显然，速度最高的就是最快的汽车。清单 12.11 显示了一个实现。

```cpp
int FastestCar()
{
   int max = -1;
   int maxId = -1;
   for(int i = 0; i < 3; ++i) {
      auto car = CreateCar(i);
      if(car->speed() > max) {
         max = car->speed();
         maxId = i;
      }
      delete car;
   }
   return maxId;
}
```

该方法非常简单，但它给出了我们想要的数字，以后可以用来显示最快的汽车。这种方法的缺点是，哪辆汽车最快的信息在编译时就已确定。无需浪费运行时间。正是在这里，我们可以应用 C++20 提供的所有新编译时元素，正如清单 12.12（第 313 页）所展示的那样。

```cpp
struct Car { // Base class for all cars
    virtual ~Car() = default;
    constexpr virtual int speed() const = 0;
};

// Various concrete cars with individual speed
struct Mercedes : Car {
    constexpr int speed() const override { return 5; }
};
struct Toyota : Car {
    constexpr int speed() const override { return 6; }
};
struct Tesla : Car {
    constexpr int speed() const override { return 9; }
};

// A factory function to create a car
constexpr Car* CreateCar(int i)
{
    switch(i) {
    case 0: return new Mercedes();
    case 1: return new Toyota();
    case 2: return new Tesla();
    }
    return nullptr;
}
```

我们首先在基类 Car 的虚拟抽象方法 speed 中添加 constexpr。与构造函数类似，当编译器提供实现时，析构函数是隐式 constexpr 的。因此，无需更改虚拟默认析构函数。

同样，对于基类中的 speed，所有派生类中重写的方法也都标记为 constexpr。

剩下要做的是将 CreateCar 和 FastestCar 标记为 constexpr。后者在清单 12.13（第 314 页）中显示，尽管这一更改不言而喻。

```cpp
constexpr int FastestCar()
{
    int max = -1;
    int maxId = -1;
    for(int i = 0; i < 3; ++i) {
        const auto* car = CreateCar(i);
        if(car->speed() > max) {
            max = car->speed();
            maxId = i;
        }
        delete car;
    }
    return maxId;
}
```

就这样。我们现在可以在编译时使用 FastestCar 并确定最快汽车的索引。存储此索引，并在运行时准备好该值，无需额外开销或计算时间。

之所以可能，是因为在 C++20 中我们可以拥有

- constexpr 析构函数；
- constexpr 的虚拟函数；
- constexpr 函数中的动态内存分配。

唯一的警告是 CreateCar 返回的原始指针。令人遗憾的是，std::unique_ptr 在 C++20 中不是 constexpr 的。在生产代码中，我可能会编写一个微小的自定义 unique_ptr 来整理我的代码。清单 12.14 展示了这如何更改代码。

```cpp
constexpr unique_ptr<Car> CreateCar(int i)
{
    switch(i) {
        case 0: return new Mercedes{};
        case 1: return new Toyota();
        case 2: return new Tesla();
    }

    return nullptr;
}

constexpr int FastestCar()
{
    int max = -1;
    int maxId = -1;
    for(int i = 0; i < 3; ++i) {
    if(auto car = CreateCar(i); car->speed() > max) {
        max = car->speed();
        maxId = i;
    }
    }

return maxId;
}
```

我非常希望在 C++23 中，你可以编写如清单 12.14（第 314 页）所示的代码。

## 12.5 consteval：在编译时保证执行操作

C++20 为编译时世界带来了一个新关键字：consteval。此关键字可用于标记函数，强制编译器始终在编译时对其求值。如果输入值不允许这样做，你会得到编译器错误。总的来说，consteval 的工作方式与 constexpr 完全相同，那里不允许的所有语句在 consteval 函数中也不允许。与 constexpr 的重大区别在于，consteval 没有双重性质。我们现在有能力区分三种情况：

- 1 consteval：仅编译时。如果函数无法在编译时求值，或函数在编译时路径中包含禁止的语句，则会出现编译错误。

- 2 constexpr：编译时或运行时。取决于输入值以及结果值是否在编译时使用，它会在编译时求值，但也可以在运行时执行。

- 3 无属性：常规运行时函数。仅在运行时执行。

![](img/bbaff37bce544830ce49dff9e08d5e59_316_0.png)

图 12.1：不同编译时修饰符的分类。

图 12.1 显示了上述描述的可视化表示。

在希望确保某个函数的代码永远不会进入二进制文件，或希望值在编译时计算的场景中，使用 consteval 非常有用。

### 12.5.1 as_const：consteval 的一个用例

从 constexpr 中，你可能知道，拥有一个 constexpr 函数只是其中一部分。要强制在编译时执行，函数需要被强制进行编译时求值。实现此目的的方法是将函数的结果赋给一个 constexpr 变量，如清单 12.15 所示。

```cpp
constexpr int ExpensiveCalculation(int base)
{
    return base + 1; // Well, ... expensive
}
```

```cpp
void Use()
{
    auto        value1 = ExpensiveCalculation(2);  // run-time
    constexpr auto value2 = ExpensiveCalculation(2); // compile-time

    //++value2;   Doesn't compile, value2 is const
}
```

在清单 12.15（第 316 页）中，① 是运行时调用，因为该值在编译时不需要。你的编译器和优化器可能会持不同意见并无论如何给出结果，但从标准角度来看，且不押注于优化能力，② 在运行时被调用。

这就是为什么我们通常将变量设为 constexpr，正如 ③ 所示。我们实际上强制编译器在编译时评估变量的值。除了变量上 constexpr 关键字的额外字符外，这种方法没问题……只要你不需要以后更改变量。这就是 ④ 所示的内容，由于递增无法编译，这行代码只是一个注释。原因是 constexpr 变量隐含 const。你可以使用 C++ Insights 来查看这里发生了什么。

借助 consteval 和缩写函数模板（参见第 1.9 节，第 34 页），我们可以构建一个方便的小助手 as_constant：

```cpp
consteval auto as_constant(auto v)
{
    return v;
}
```

使用此助手，我们拥有超能力，可以做到以下几点：

```cpp
auto value2 = as_constant(ExpensiveCalculation(2)); // compile-time
++value2;   Compiles
```

因为 consteval 始终在编译时求值，我们可以将任何 constexpr 函数或常量值传递给 as_constant，从而强制对其进行编译时求值。可爱的结果是，我们可以摆脱变量的 constexpr，这使我们能够以后修改 value2，因为该变量不再是隐式 const。

as_const 有一个警告。此助手不仅要求构造函数是 constexpr，析构函数也必须是 constexpr。

### 12.5.2 为编译时检查强制编译时求值

虽然 as_constant 助手有其好处，但我希望进一步探讨如何使用 consteval 来改进你的代码。让我们假设我们想要构建一个字符串格式化函数 format，如清单 12.18 所示。

```cpp
template<class... Args>
string format(std::string_view fmt, const Args&... args);
```

format 函数是一个典型的可变参数模板，帮助我们保持类型安全。我们面临的一个问题是如何确保格式字符串与参数匹配。对于像 printf 这样的标准化元素，编译器会在编译时进行此类检查，并在发现格式说明符与类型不匹配时发出警告。问题在于，它们只能对已知的函数和类型执行此操作。对于我们的自定义 format 函数，它们无法做到，因为它们无法知道这里的 std::string_view（标准框 3.1，第 117 页）是否真正表示格式字符串。此外，当我们添加自定义格式说明符时，它们也会丢失。我们可以使用各种编译器特定属性来教会编译器这一点。这种方法需要额外的知识，并使代码依赖于编译器。更关键的是，我们必须记住这一步！难道不应该告诉编译器这种无人会注意的检查吗？

能够在我们用来编写其余代码的语言中编写此类检查是有益的，代码共享也是如此。如果我们仍然需要运行时检查，为什么要费心编写编译时检查呢？让我们通过稍微修改 format 的签名，或者更准确地说是格式字符串来解决这个问题，如清单 12.19 所示。

```cpp
template<class... Args>
string format(format_string<Args...> fmt, const Args&... args);
```

