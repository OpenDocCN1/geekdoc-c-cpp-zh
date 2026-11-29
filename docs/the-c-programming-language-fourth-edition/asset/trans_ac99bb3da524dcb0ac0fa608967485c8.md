
## 22.2 类层次结构导航

§21.2 中定义的 Ival_boxes 的一个合理用法是：把它们交给一个控制屏幕的系统，每当发生某些活动时，该系统就把对象交还给应用程序。我们将控制屏幕的 GUI 库与操作系统设施的组合称为*系统*。在系统与应用之间来回传递的对象通常被称为*部件*或*控件*。许多用户界面就是这样工作的。

从语言的角度来看，重要的是系统并不知道我们的 Ival_boxes。

系统的接口是用系统自身的类和对象来描述的，而不是用我们应用的类。这是必要且恰当的。然而，它确实有一个令人不快的效果：我们丢失了关于传给系统、之后又返回给我们的对象的类型信息。

要恢复对象的“丢失”类型，我们需要以某种方式要求对象揭示其类型。

对对象进行任何操作都要求我们在对象上有一个合适类型的指针或引用。因此，在运行时检查对象类型的最明显、最有用的操作就是一个类型转换操作：如果对象是指望的类型，它返回一个有效指针；如果不是，则返回空指针。dynamic_cast 运算符正是这样做的。例如，假设“系统”用一个指向 BBwindow 的指针调用 my_event_handler()，此时已发生了某个活动。那么我就可以使用 Ival_box 的 do_something() 来调用我的应用代码：

```cpp
void my_event_handler(BBwindow* pw)
{
    if (auto pb = dynamic_cast<Ival_box*>(pw)) // does pw point to an Ival_box?
    {
        int x = pb->get_value(); // use the Ival_box
        // ...
    }
    else
    {
        // ...oops! cope with unexpected event ...
    }
}
```

解释这里所发生事情的一种方式，是**dynamic_cast** 从用户界面系统的面向实现的语言翻译到应用的语言。重要的是要注意这个例子中*没有*提到的东西：对象的实际类型。该对象将是某种特定的 **Ival_box**，比如说一个 **Ival_slider**，由某种特定的 **BBwindow** 实现，比如说一个 **BBSlider**。在“系统”与应用之间的这种交互中，把对象的实际类型显式化既没有必要，也不可取。接口的存在是为了表示一次交互的要点。特别地，一个设计良好的接口会隐藏非本质的细节。

用图形表示，`pb = dynamic_cast<Ival_box*>(pw)` 的动作可以像这样表示：`pw`

BB_ival_slider

- BBwindow
- Ival_box
- pb
- BBslider
- Ival_slider

来自 `pw` 和 `pb` 的箭头表示指向所传递对象的指针，而其余箭头表示所传递对象的不同部分之间的继承关系。

在运行时使用类型信息，按惯例称为“运行时类型信息”，常缩写为 RTTI。

由于习惯上把继承树画成从根向下生长，从基类到派生类的转换常被称为向下转换（downcast）。类似地，从派生类到基类的转换称为向上转换（upcast）。从基类到兄弟类的转换，比如从 BBwindow 到 Ival_box 的转换，称为交叉转换（crosscast）。

### 22.2.1 dynamic_cast

dynamic_cast 运算符接受两个操作数：一个用 < 和 > 括起来的类型，以及一个用 ( 和 ) 括起来的指针或引用。先考虑指针的情形：`dynamic_cast<T*>(p)`

如果 p 的类型是 T*，或者是类型 D*，其中 T 是 D 的基类，那么结果就完全等同于我们简单地把 p 赋给一个 T*。例如：

```cpp
class BB_ival_slider : public Ival_slider, protected BBSlider {
    // ...
};

void f(BB_ival_slider* p)
{
    Ival_slider* pi1 = p; // OK
    Ival_slider* pi2 = dynamic_cast<Ival_slider*>(p); // OK
    BBSlider* pbb1 = p; // error: BBSlider is a protected base
    BBSlider* pbb2 = dynamic_cast<BBSlider*>(p); // OK: pbb2 becomes nullptr
}
```

这种情形（向上转换）是索然无味的。不过，令人安心的是，dynamic_cast 不会允许意外地违反 private 和 protected 基类的保护。由于用作向上转换的 dynamic_cast 完全等同于一次简单赋值，因此它不产生任何开销，并且对其词法上下文敏感。

dynamic_cast 的目的是处理编译器无法确定转换正确性的情形。在这种情况下，`dynamic_cast<T*>(p)` 会查看 p 所指向的对象（如果有的话）。如果该对象属于类 T，或者有一个唯一的类型为 T 的基类，那么 dynamic_cast 返回一个指向该对象的 T* 类型指针；否则返回 nullptr。如果 p 的值是 nullptr，`dynamic_cast<T*>(p)` 返回 nullptr。注意这里的要求：转换必须指向一个唯一确定的对象。可以构造出这样的例子：转换失败并返回 nullptr，因为 p 所指向的对象有多个表示类型 T 的基类的子对象（§22.2）。

为了执行向下转换或交叉转换，dynamic_cast 要求指针或引用指向多态类型。例如：

```cpp
class My_slider: public Ival_slider {
    // polymorphic base (Ival_slider has virtual functions)
    // ...
};

class My_date : public Date {
    // base not polymorphic (Date has no virtual functions)
    // ...
};

void g(Ival_box* pb, Date* pd)
{
    My_slider* pd1 = dynamic_cast<My_slider*>(pb); // OK
    My_date* pd2 = dynamic_cast<My_date*>(pd); // error: Date not polymorphic
}
```

要求指针的类型是多态的，简化了 dynamic_cast 的实现，因为这很容易找到一个地方来保存关于对象类型所必需的信息。典型的实现会把一个指向类型信息的指针放在对象所属类的虚函数表中（§3.2.3），从而把一个“类型信息对象”（§22.5）附加到对象上。例如：

```text
My_slider:
...
vptr
vtbl:
...
type_info:
"My_slider"
type_info:
bases
"Ival_slider"
My_slider::get_value()
```

虚线箭头表示一个偏移量，它使得仅给定一个指向多态子对象的指针就能找到完整对象的起始位置。显然，dynamic_cast 可以被高效地实现。所涉及的无非是对表示基类的几个 type_info 对象进行比较；不需要代价高昂的查找或字符串比较。

从逻辑的角度来看，把 dynamic_cast 限制在多态类型上也是有道理的。

也就是说，如果一个对象没有虚函数，那么在不知道其确切类型的情况下就不能安全地操作它。因此，应当注意不要让这样的对象进入其类型未知的环境中。如果其类型是已知的，我们就不需要用到 dynamic_cast。

dynamic_cast 的目标类型不必是多态的。这使我们能够把一个具体类型包装在一个多态类型中，比如说，为了通过对象 I/O 系统（§22.2.4）进行传输，然后再

```cpp
class Io_obj {
    // base class for object I/O system
    virtual Io_obj* clone() = 0;
};
```

“解包”该具体类型。例如：

```cpp
class Io_date : public Date, public Io_obj {};
void f(Io_obj* pio)
{
    Date* pd = dynamic_cast<Date*>(pio);
    // ...
}
```

转换为 void* 的 dynamic_cast 可用于确定多态类型对象起始地址。例如：

```cpp
void g(Ival_box* pb, Date* pd)
{
    void* pb2 = dynamic_cast<void*>(pb); // OK
    void* pd2 = dynamic_cast<void*>(pd); // error: Date not polymorphic
}
```

在派生类对象中表示某个基类（如 Ival_box）的对象，不一定是该最派生类对象中的第一个子对象。因此，pb 不一定与 pb2 持有相同的地址。

这样的转换只在与非常底层的函数交互时有用（只有这类函数才处理 void*）。不存在从 void* 出发的 dynamic_cast（因为那样就无法知道在哪里找到 vptr；§22.2.2.3）。

### 22.2.1.1 转换为引用的 dynamic_cast

要获得多态行为，必须通过指针或引用来操作对象。

当 dynamic_cast 用于指针类型时，nullptr 表示失败。对于引用来说，这既不可行也不可取。

给定一个指针结果，我们必须考虑结果为 nullptr 的可能性，也就是说，该指针没有指向任何对象。因此，指针的 dynamic_cast 的结果应当总是被显式地测试。对于指针 p，`dynamic_cast<T*>(p)` 可以看作这样一个问题：“p 所指向的对象（如果有的话）是类型 T 吗？”例如：

```cpp
void fp(Ival_box* p)
{
    if (Ival_slider* is = dynamic_cast<Ival_slider*>(p)) {
        // does p point to an Ival_slider?
        // ... use is ...
    }
}
```
