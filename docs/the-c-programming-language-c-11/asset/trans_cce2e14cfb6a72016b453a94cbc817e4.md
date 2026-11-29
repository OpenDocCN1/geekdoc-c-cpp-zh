

效果。同样，将“实现类”BBwidget 作为 Ival_box 的成员也不是解决方案，因为一个类不能覆盖其成员的虚函数。在 Ival_box 中用 BBwidget 成员表示窗口会导致完全不同的设计，带有单独的权衡。

对某些人来说，“多重继承”这个词听起来复杂且令人生畏。然而，使用一个基类处理实现细节、另一个基类处理接口（抽象类）的做法，在所有支持继承和编译时检查接口的语言中都很常见。特别是，使用抽象类 Ival_box 几乎与在 Java 或 C# 中使用接口完全相同。

有趣的是，Ival_slider 的此声明允许应用程序代码与以前完全相同地编写。我们所做的只是以更合理的方式重新组织实现细节。

许多类在对象销毁前都需要某种形式的清理。由于抽象类 Ival_box 无法知道派生类是否需要此类清理，因此它必须假设需要。我们通过在基类中定义虚析构函数 Ival_box::~Ival_box() 并在派生类中适当覆盖它来确保正确清理。例如：

```
void f(Ival_box* p)
{
    // ...
    delete p;
}
```

delete 运算符显式销毁 p 指向的对象。我们无法确切知道 p 指向的对象属于哪个类，但得益于 Ival_box 的虚析构函数，将由该类析构函数（可选地）定义的适当清理操作得以执行。

现在可以这样定义 Ival_box 层次结构：

```
class Ival_box { /* ... */ };
class Ival_slider
    : public Ival_box, protected BBwidget { /* ... */ };
class Ival_dial
    : public Ival_box, protected BBwidget { /* ... */ };
class Flashing_Ival_slider
    : public Ival_slider
    { /* ... */ };
class Popup_Ival_slider
    : public Ival_slider { /* ... */ };
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_633_0.png)

我使用虚线表示受保护的继承（§20.5.1）。普通用户无法访问受保护的基类，因为它们被（正确地）视为实现的一部分。

## 21.2.3 替代实现

这种设计比传统设计更简洁、更易于维护——且效率不降低。然而，它仍未解决版本控制问题：

```
class Ival_box { /* ... */ }; // common
class Ival_slider
: public Ival_box, protected BBwidget { /* ... */ }; // for BB
class Ival_slider
: public Ival_box, protected CWwidget { /* ... */ }; // for CW
// ...
```

即使两个用户界面系统本身可以共存，也没有办法让用于 BBwidget 的 Ival_slider 与用于 CWwidget 的 Ival_slider 共存。明显的解决方案是定义几个不同名称的 Ival_slider 类：

```
class Ival_box { /* ... */ };
class BB_Ival_slider
: public Ival_box, protected BBwidget { /* ... */ };
class CW_Ival_slider
: public Ival_box, protected CWwidget { /* ... */ };
// ...
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_634_0.png)

为了进一步将我们面向应用程序的 Ival_box 类与实现细节隔离，我们可以从 Ival_box 派生一个抽象 Ival_slider 类，然后再从该类派生特定于系统的 Ival_sliders：

```
class Ival_box { /* ... */ };
class Ival_slider
: public Ival_box { /* ... */ };
class BB_Ival_slider
: public Ival_slider, protected BBwidget { /* ... */ };
class CW_Ival_slider
: public Ival_slider, protected CWwidget { /* ... */ };
// ...
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_634_1.png)

通常，我们可以通过利用实现层次结构中更具体的类来做得更好。例如，如果“Big Bucks Inc.”系统有一个滑块类，我们可以直接从 BBSlider 派生我们的 Ival_slider：

```
class BB_Ival_slider
    : public Ival_slider, protected BBSlider { /* ... */ };
class CW_Ival_slider
    : public Ival_slider, protected CWslider { /* ... */ };
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_635_0.png)

当我们的抽象与用于实现的系统所提供的抽象差异不大时（这并不罕见），这一改进就变得显著。在这种情况下，编程归结为在相似概念之间进行映射。从此类 BBwidget 等通用基类派生的情况则很少发生。

完整的层次结构将由我们原始的面向应用程序的概念接口层次结构组成，这些接口表现为派生类：

```
class Ival_box { /* ... */ };
class Ival_slider
    : public Ival_box { /* ... */ };
class Ival_dial
    : public Ival_box { /* ... */ };
class Flashing_Ival_slider
    : public Ival_slider { /* ... */ };
class Popup_Ival_slider
    : public Ival_slider { /* ... */ };
```

接着是针对各种图形用户界面系统的此层次结构的实现，表现为派生类：

```
class BB_Ival_slider
    : public Ival_slider, protected BBSlider { /* ... */ };
class BB_Flashing_Ival_slider
    : public Flashing_Ival_slider, protected BBwidget_with_bells_and_whistles { /* ... */ };
class BB_Popup_Ival_slider
    : public Popup_Ival_slider, protected BBSlider { /* ... */ };
class CW_Popup_Ival_slider
    : public Ival_slider, protected CWslider { /* ... */ };
// ...
```

使用明显的缩写，此层次结构可以以图形表示如下：

![](img/998771956065977f4779cce408a47b13_636_0.png)

原始的 Ival_box 类层次结构看起来保持不变，被实现类所包围。

### 21.2.3.1 批评

抽象类设计灵活，处理起来几乎与依赖定义用户界面系统的公共基类的等效设计一样简单。在后一种设计中，窗口类是树的根。在前一种设计中，原始应用程序类层次结构看起来保持不变，作为提供其实现的类的根。从应用程序的角度来看，这些设计在强意义上是等价的，即在两种情况下，几乎所有代码都可以保持不变并以相同的方式工作。无论哪种情况，大多数时候你都可以查看 `Ival_box` 类族而无需关心与窗口相关的实现细节。例如，如果我们从一个类层次结构切换到另一个，就不需要重新编写 §21.2.1 中的 `interact()` 了。

无论哪种情况，当用户界面系统的公共接口发生变化时，每个 `Ival_box` 类的实现都必须重写。然而，在抽象类设计中，几乎所有用户代码都受到实现层次结构变化的保护，在发生此类变化后无需重新编译。当实现层次结构的供应商发布新的“近乎兼容”版本时，这一点尤其重要。此外，与经典层次结构的用户相比，抽象类层次结构的用户被锁定在专有实现中的危险更小。`Ival_box` 抽象类应用层次结构的用户不会意外地使用实现中的功能，因为只有 `Ival_box` 层次结构中明确指定的功能才可访问；不会从实现特定的基类隐式继承任何内容。

这一思路的逻辑结论是一个系统，对用户而言表现为抽象类层次结构，并由经典层次结构实现。换句话说：

- 使用抽象类来支持接口继承（§3.2.3, §20.1）。
- 使用带有虚函数实现的基类来支持实现继承（§3.2.3, §20.1）。

## 21.2.4 本地化对象创建

大部分应用程序可以使用 `Ival_box` 接口编写。此外，如果派生接口演变为提供比普通 `Ival_box` 更多的功能，那么大部分应用程序可以使用 `Ival_box`、`Ival_slider` 等接口编写。然而，对象的创建必须使用特定于实现的名称，例如 `CW_Ival_dial` 和 `BB_Flashing_Ival_slider`。我们希望尽量减少出现此类特定名称的位置，并且除非系统地进行，否则对象创建很难本地化。

像往常一样，解决方案是引入一个间接层。这可以以多种方式实现。一种简单的方法是引入一个抽象类来表示一组创建操作：

```
class Ival_maker {
public:
    virtual Ival_dial* dial(int, int) = 0;     // make dial
    virtual Popup_Ival_slider* popup_slider(int, int) = 0;  // make popup slider
    // ...
};
```

对于用户应该了解的 `Ival_box` 类族中的每个接口，类 `Ival_maker` 都提供一个创建对象的函数。这样的类有时被称为 *工厂*，其函数（有些误导地）有时被称为 *虚拟构造函数*（§20.3.6）。
我们现在用从 `Ival_maker` 派生的类来表示每个用户界面系统：

```
class BB_maker : public Ival_maker {     // make BB versions
public:
    Ival_dial* dial(int, int) override;
    Popup_Ival_slider* popup_slider(int, int) override;
    // ...
};

class LS_maker : public Ival_maker {     // make LS versions
public:
    Ival_dial* dial(int, int) override;
    Popup_Ival_slider* popup_slider(int, int) override;
    // ... 
};
```

每个函数创建所需接口和实现类型的对象。例如：

```
Ival_dial* BB_maker::dial(int a, int b)
{
    return new BB_Ival_dial(a,b);
}

Ival_dial* LS_maker::dial(int a, int b)
{
    return new LS_Ival_dial(a,b);
}
```

给定一个 `Ival_maker`，用户现在可以创建对象而无需确切知道使用的是哪个用户界面系统。例如：

