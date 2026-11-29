
```cpp
class Satellite {
public:
    virtual Pos center() const = 0;    // center of gravity
    // ...
};

class Displayed {
public:
    virtual void draw() = 0;
    // ...
};

class Comm_sat : public Satellite, public Displayed {
public:
    Pos center() const override;    // override Satellite::center()
    void draw() override;           // override Displayed::draw()
    // ...
};
```

这确保了当一个 `Comm_sat` 分别被当作 `Comm_sat` 和 `Displayed` 处理时，会调用 `Comm_sat::center()` 和 `Displayed::draw()`。

为什么我不干脆把 `Comm_sat` 中的 `Satellite` 部分和 `Displayed` 部分完全分开呢？我本来可以把 `Comm_sat` 定义为含有一个 `Satellite` 成员和一个 `Displayed` 成员。或者，我也可以把 `Comm_sat` 定义为含有一个 `Satellite*` 成员和一个 `Displayed*` 成员，并让它的构造函数建立正确的连接。对于许多设计问题，我确实会那样做。然而，启发这个示例的系统建立在这样一个理念之上：一个带有虚函数的 `Satellite` 类，以及一个（单独设计的）带有虚函数的 `Displayed` 类。你通过派生提供自己的卫星和自己的显示对象。特别地，你必须重写 `Satellite` 的虚成员函数和 `Displayed` 的虚成员函数，以指定你自己对象的行为。在这种情况下，带有状态和实现的基类的多重继承很难避免。变通方案可能很痛苦且难以维护。

使用多重继承把两个本来不相关的类“粘”在一起，作为第三个类实现的一部分，这种做法粗糙、有效且相对重要，但并不十分有趣。基本上，它使程序员免于编写大量转发函数（以弥补我们只能重写基类中定义的函数这一事实）。这种技术不会显著影响程序的整体设计，偶尔会与隐藏实现细节的愿望相冲突。然而，一项技术并不一定非要巧妙才有用。

我通常更喜欢拥有单一的实现层次结构，以及（在需要时）若干提供接口的抽象类。这通常更灵活，并且会使得系统更易于演进。然而，你并不总能做到这一点——尤其是当你需要使用你不想修改的现有类时（例如，因为它们是别人库的一部分）。

注意，如果只有单继承，程序员在实现 `Displayed`、`Satellite` 和 `Comm_sat` 这些类时的选择会受到限制。一个 `Comm_sat` 可以是 `Satellite` 或 `Displayed`，但不能同时是两者（除非 `Satellite` 派生自 `Displayed`，或者反过来）。两种选择都会损失灵活性。

为什么会有人想要一个 `Comm_sat` 类？与某些人的猜测相反，`Satellite` 这个示例是真实的。确实曾经有——也许现在仍然有——一个程序，是按照这里用来描述多重实现继承的方式构建的。它被用来研究涉及卫星、地面站等的通信系统的设计。事实上，`Satellite` 派生自早期关于并发任务的概念。有了这样的模拟，我们可以回答有关通信流量方面的问题，确定对因暴雨而受阻的地面站的适当响应，考虑卫星连接与地面连接之间的权衡，等等。

## 21.3.3 歧义消解

两个基类可能具有同名的成员函数。例如：

```cpp
class Satellite {
public:
    virtual Debug_info get_debug();
    // ...
};

class Displayed {
public:
    virtual Debug_info get_debug();
    // ...
};
```

当使用 `Comm_sat` 时，必须消除这些函数的歧义。这可以通过用类名限定成员名来简单完成：

```cpp
void f(Comm_sat& cs)
{
    Debug_info di = cs.get_debug();    // error: ambiguous
    di = cs.Satellite::get_debug();    // OK
    di = cs.Displayed::get_debug();    // OK
}
```

然而，显式消除歧义很繁琐，因此通常最好通过在派生类中定义一个新函数来解决此类问题：

```cpp
class Comm_sat : public Satellite, public Displayed {
public:
    Debug_info get_debug(); // override Comm_sat::get_debug() and Displayed::get_debug()
    {
        Debug_info di1 = Satellite::get_debug();
        Debug_info di2 = Displayed::get_debug();
        return merge_info(di1, di2);
    }
    // ...
};
```

在派生类中声明的函数会重写其基类中*所有*同名且同类型的函数。通常，这正是正确的做法，因为在同一个类中为具有不同语义的操作使用相同的名字通常是一个坏主意。对于*虚*函数而言，理想情况是无论使用哪个接口找到该函数，调用都具有相同的效果（§20.3.2）。

在实现重写函数时，通常需要显式限定名称，以便从基类中获得正确的版本。限定名称，例如 `Telstar::draw`，可以引用在 `Telstar` 中声明的 `draw`，也可以引用在其某个基类中声明的 `draw`。例如：

```cpp
class Telstar : public Comm_sat {
public:
    void draw()
    {
        Comm_sat::draw();     // finds Displayed::draw
        // ... own stuff ...
    }
    // ...
};
```

或者用图形表示：

![](img/5a770be110e10d07c9c365ae98349a20_642_0.png)

如果 `Comm_sat::draw` 没有解析为在 `Comm_sat` 中声明的 `draw`，编译器会递归地在其基类中查找；也就是说，它会查找 `Satellite::draw` 和 `Displayed::draw`，并在必要时查找它们的基类。如果恰好找到一个匹配，将使用该名称。否则，`Comm_sat::draw` 要么找不到，要么有歧义。

如果在 `Telstar::draw()` 中，我说的是普通的 `draw()`，结果将是对 `Telstar::draw()` 的“无限”递归调用。

我本来可以说 `Displayed::draw()`，但如果有人添加了 `Comm_sat::draw()`，代码就会微妙地出错；一般来说，引用直接基类比引用间接基类更好。我本来可以说 `Comm_sat::Displayed::draw()`，但那样是多余的。如果我说 `Satellite::draw()`，结果会是一个错误，因为 `draw` 位于类层次结构的 `Displayed` 分支上。

`get_debug()` 示例基本上假设 `Satellite` 和 `Displayed` 的至少某些部分是共同设计的。偶然获得名称、返回类型、参数类型和语义的完全匹配是极其不可能的。更有可能的是，类似的功能以不同方式提供，因此需要付出努力才能将其合并为可以一起使用的东西。我们最初可能面对两个无法修改的类 `SimObj` 和 `Widget`，它们并没有完全提供我们需要的东西，而在它们确实提供我们需要的东西的地方，也是通过不兼容的接口提供的。在这种情况下，我们可能将 `Satellite` 和 `Displayed` 设计为我们的接口类，为我们的更高级类提供一个“映射层”：

```cpp
class Satellite : public SimObj {
    // map SimObj facilities to something easier to use for Satellite simulation
public:
    virtual Debug_info get_debug();   // call SimObj::DBinf() and extract information
    // ...
};
```

```cpp
class Displayed : public Widget {
    // map Widget facilities to something easier to use to display Satellite simulation results
public:
    virtual Debug_info get_debug();   // read Widget data and compose Debug_info
    // ...
};
```

或者用图形表示：

![](img/5a770be110e10d07c9c365ae98349a20_643_0.png)

有趣的是，这正是我们在不太可能的情况下用来消除歧义的技术：两个基类提供了名称完全相同但语义不同的操作——添加一个接口层。考虑一个经典（但大多是假设性/理论性的）示例：一个涉及牛仔的电子游戏中 `draw()` 成员函数的类：

```cpp
class Window {
public:
    void draw();   // display image
    // ...
};
```

```cpp
class Cowboy {
public:
    void draw();   // pull gun from holster
    // ...
};
```

```cpp
class Cowboy_window : public Cowboy, public Window {
    // ...
};
```

我们如何重写 `Cowboy::draw()` 和 `Window::draw()`？这两个函数具有截然不同的含义（语义），但在名称和类型上完全相同；我们需要通过两个
