

![](img/998771956065977f4779cce408a47b13_647_0.png)

将此图与 §21.3.4 中 Storable 对象的图进行比较，以了解普通继承与虚拟继承之间的区别。在继承图中，每个指定为 **虚拟** 的给定名称的基类都将由该类的单个对象表示。另一方面，每个未指定 **虚拟** 的基类都将有自己的子对象来表示它。

为什么有人想要使用包含数据的虚拟基类？我可以想到类层次结构中两个类共享数据的三种明显方式：

- 1. 将数据设为非本地（在类之外作为全局变量或命名空间变量）。
- 2. 将数据放在基类中。
- 3. 在某处分配一个对象，并给这两个类各一个指针。

选项 [1]，非本地数据，通常是不好的选择，因为我们无法控制哪些代码访问数据以及如何访问。它打破了所有封装性和局部性的概念。

选项 [2]，将数据放在基类中，通常是最简单的。然而，对于单继承，该解决方案会将有用数据（和函数）“冒泡上”到一个公共基类；通常它会“冒泡”一直到继承树的根。这意味着类层次结构中的每个成员都能访问。这在逻辑上与使用非本地数据非常相似，并且存在相同的问题。因此，我们需要一个不是树根的公共基类——也就是说，一个虚拟基类。

选项 [3]，通过指针共享对象，是有道理的。然而，此时构造函数需要为该共享对象分配内存，对其进行初始化，并向需要访问的对象提供指向该共享对象的指针。这大致就是构造函数实现虚拟基类所做的事情。

如果你不需要共享，可以不使用虚拟基类，这样你的代码通常会更好，而且通常也更简单。然而，如果你确实需要在一般类层次结构中进行共享，那么你基本上只有两种选择：使用虚拟基类，或者费力地构建自己的该想法变体。

我们可以这样表示带有虚拟基类的类的对象：

![](img/998771956065977f4779cce408a47b13_647_1.png)

指向表示虚拟基类 Storable 的共享对象的“指针”将是偏移量，并且通常可以通过将 Storable 放置在相对于 Receiver 或 Transmitter 子对象的固定位置来优化掉其中一个。每个虚拟基类的存储开销预计为一个字。

### 21.3.5.1 构造虚拟基类

使用虚拟基类可以创建复杂的格。自然，我们更希望保持格的简单，但无论我们使它们多么复杂，语言都确保虚拟基类的构造函数被调用恰好一次。此外，基类（无论是虚拟的还是非虚拟的）的构造函数在其派生类之前被调用。任何其他情况都会造成混乱（也就是说，对象可能在被初始化之前就被使用）。为了避免这种混乱，每个虚拟基类的构造函数都会从完整对象（即最派生类）的构造函数中调用（隐式或显式）。特别是，这确保了即使虚拟基类在类层次结构中被多次提及，它也只被构造一次。例如：

```cpp
struct V {
    V(int i);
    // ...
};
```

```cpp
struct A {
    A(); // default constructor
    // ...
};
```

```cpp
struct B : virtual V, virtual A {
    B(): V({ /* ... */ }) { // default constructor; must initialize base V
        // ...
    }
};
```

```cpp
class C : virtual V {
    public:
    C(int i) : V({ /* ... */ }) { // must initialize base V
        // ...
    }
};
```

```cpp
class D : virtual public B, virtual public C {
    // implicitly gets the virtual base V from B and C
    // implicitly gets virtual base A from B
    public:
    D() { /* ... */ } // error: no default constructor for C or V
    D(int i): C(i) { /* ... */ } // error: no default constructor for V
    D(int i, int j) : V(j), C(j) { /* ... */ } // OK
    // ...
};
```

请注意，D 可以且必须为 V 提供初始化器。V 未被显式提及为 D 的基类这一事实无关紧要。关于虚拟基类的知识以及初始化它的义务会“冒泡上”到最派生类。虚拟基类始终被视为其最派生类的直接基类。B 和 C 都初始化了 V 这一事实无关紧要，因为编译器不知道应该偏好哪两个初始化器中的哪一个。因此，仅使用最派生类提供的初始化器。

虚拟基类的构造函数在其派生类的构造函数之前被调用。

在实践中，这并不像我们希望的那样局部化。特别是，如果我们从 D 派生另一个类 DD，那么 DD 必须做一些工作来初始化虚拟基类。除非我们可以简单地继承 D 的构造函数（§20.3.5.1），否则这可能会很麻烦。这应该鼓励我们不要过度使用虚拟基类。

构造函数的这个逻辑问题在析构函数中不存在。它们只是按构造顺序的逆序调用（§20.2.2）。特别是，虚拟基类的析构函数被调用恰好一次。

### 21.3.5.2 仅调用一次虚拟类成员

在为带有虚拟基类的类定义函数时，程序员通常无法知道基类是否会与其他派生类共享。在实现要求每次调用派生函数时都恰好调用一次基类函数的服务时，这可能是一个问题。在需要时，程序员可以模拟构造函数所使用的方案，即仅从最派生类调用虚拟基类函数。例如，假设我们有一个基本 Window 类，它知道如何绘制其内容：

```cpp
class Window {
public:
    // basic stuff
    virtual void draw();
};
```

此外，我们有各种装饰窗口和添加设施的方式：

```cpp
class Window_with_border : public virtual Window {
    // border stuff
protected:
    void own_draw(); // display the border
public:
    void draw() override;
};
```

```cpp
class Window_with_menu : public virtual Window {
    // menu stuff
protected:
    void own_draw(); // display the menu
public:
    void draw() override;
};
```

own_draw() 函数不需要是虚拟的，因为它们旨在从虚拟 draw() 函数内部调用，该函数“知道”它被调用的对象的类型。

由此，我们可以组合一个合理的 Clock 类：

```cpp
class Clock : public Window_with_border, public Window_with_menu {
    // clock stuff
protected:
    void own_draw(); // display the clock face and hands
public:
    void draw() override;
};
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_650_0.png)

现在可以使用 own_draw() 函数定义 draw() 函数，以便任何 draw() 的调用者都能让 Window::draw() 被调用恰好一次。这与调用 draw() 的 Window 类型无关：

```cpp
void Window_with_border::draw()
{
    Window::draw();
    own_draw(); // display the border
}
```

```cpp
void Window_with_menu::draw()
{
    Window::draw();
    own_draw(); // display the menu
}
```

```cpp
void Clock::draw()
{
    Window::draw();
    Window_with_border::own_draw();
    Window_with_menu::own_draw();
    own_draw(); // display the clock face and hands
}
```

请注意，限定调用（例如 Window::draw()）不使用虚拟调用机制。相反，它直接调用显式命名的函数，从而避免可怕的无限递归。从虚拟基类向派生类的强制转换在 §22.2 中讨论。

### 21.3.6 复制基类与虚拟基类

使用多重继承为表示纯接口的抽象类提供实现会影响程序的设计方式。类 BB_val_slider（§21.2.3）就是一个示例：

```cpp
class BB_ival_slider
    : public ival_slider,   // interface
      protected BBSlider    // implementation
{
    // implementation of functions required by ival_slider and BBSlider; using facilities from BBSlider
};
```

在这个示例中，两个基类在逻辑上扮演不同的角色。一个基类是提供接口的公共抽象类，另一个是提供实现“细节”的受保护具体类。这些角色既体现在类的风格中，也体现在所提供的访问控制（§20.5）中。在这里，使用多重继承几乎是必不可少的，因为派生类需要重写来自接口和实现的虚拟函数。

例如，再次考虑 §21.2.1 中的 `ival_box` 类。最终（§21.2.2），我将所有 `ival_box` 类设为抽象类，以反映它们作为纯接口的角色。这样做使我能够将所有实现细节放在特定的实现类中。此外，所有实现细节的共享都是在用于实现的窗口系统的经典层次结构中完成的。

- 当使用抽象类（不带任何共享数据）作为接口时，我们有选择：
  - 复制接口类（类层次结构中每次提及一个对象）。
  - 将接口类设为 `virtual` 以在层次结构中提及它的所有类之间共享一个简单对象。

将 `ival_slider` 用作虚拟基类，我们得到：

```cpp
class BB_ival_slider
    : public virtual ival_slider, protected BBSlider { /* ... */ };
class Popup_ival_slider
    : public virtual ival_slider { /* ... */ };
class BB_popup_ival_slider
    : public virtual Popup_ival_slider, protected BB_ival_slider { /* ... */ };
```

或者以图形表示：

![](img/998771956065977f4779cce408a47b13_651_0.png)

很容易想象从 `Popup_ival_slider` 派生出更多接口，以及从这些类和 `BB_popup_ival_slider` 派生出更多实现类。

然而，我们还有使用复制的 `ival_slider` 对象的替代方案：

```cpp
class BB_ival_slider
    : public ival_slider, protected BBSlider { /* ... */ };
class Popup_ival_slider
    : public ival_slider { /* ... */ };
class BB_popup_ival_slider
    : public Popup_ival_slider, protected BB_ival_slider { /* ... */ };
```

