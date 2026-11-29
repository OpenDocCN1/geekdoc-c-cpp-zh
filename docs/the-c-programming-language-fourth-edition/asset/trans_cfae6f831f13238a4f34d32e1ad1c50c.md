

## 运行时类型信息

## 第 22 章

```cpp
else {
    // ... *p 不是滑块；处理其他替代方案 ...
}
```

另一方面，我们可以合法地假设引用指向一个对象（§7.7.4）。因此，对引用 `r` 执行 `dynamic_cast<T&>` 不是一个询问，而是一个断言：“`r` 引用的对象类型为 `T`。” 引用型 `dynamic_cast` 的结果会被 `dynamic_cast` 本身的实现隐式测试。如果 `dynamic_cast` 到引用的操作数不是预期的类型，将抛出 `bad_cast` 异常。例如：

```cpp
void fr(Ival_box& r)
{
    Ival_slider& is = dynamic_cast<Ival_slider&>(r);
    // r 引用了一个 Ival_slider！
    // ... 使用 is ...
}
```

失败的动态指针转换与失败的动态引用转换之间的结果差异，反映了引用和指针之间的根本区别。如果用户想要保护免受指向引用的错误转换，必须提供合适的手柄。例如：

```cpp
void g(BB_ival_slider& slider, BB_ival_dial& dial)
{
    try {
        fp(&slider); // 指向 BB_ival_slider 的指针作为 Ival_box* 传入
        fr(slider);  // 指向 BB_ival_slider 的引用作为 Ival_box& 传入
        fp(&dial);   // 指向 BB_ival_dial 的指针作为 Ival_box* 传入
        fr(dial);    // dial 作为 Ival_box 传入
    }
    catch (bad_cast) {
        // §30.4.1.1
        // ...
    }
}
```

对 `fp()` 的调用和对 `fr()` 的第一次调用将正常返回（假设 `fp()` 确实能处理 `BB_ival_dial`），但 `fr()` 的第二次调用将引发 `bad_cast` 异常，并被 `g()` 捕获。

对 `nullptr` 的显式测试很容易被意外遗漏。如果你对此感到担忧，可以编写一个转换函数，在失败时抛出异常而不是返回 `nullptr`。

### 22.2.2 多重继承

当仅使用单继承时，类及其基类构成一个以单个基类为根的树。这很简单但往往具有约束性。当使用多重继承时，没有单一的根。这本身并不会使事情复杂化太多。然而，如果一个类在继承层次结构中出现了多次，我们在引用代表该类的对象时必须稍微小心一些。

自然，我们试图保持继承层次结构尽可能简单（在我们应用程序允许的范围内，并且不再简化）。

然而，一旦构建了一个非平凡的继承层次结构，我们有时需要导航它来找到要使用的特定类。这种需求有两种变体：

- 有时，我们希望明确命名一个基类用作接口，例如，为了解决歧义或调用特定函数而不依赖虚函数机制（显式限定调用；§21.3.3）。
- 有时，我们希望给定另一个基类的指针，获取层次结构中子对象的指针，例如，从基类指针获取完整派生类对象的指针（向下转换；§22.2.1），或者从一个基类指针获取另一个基类对象的指针（横向转换；§22.2.4）。

在这里，我们考虑如何使用类型转换（强制转换）来导航类层次结构，以获得所需类型的指针。为了说明可用的机制和指导它们的规则，考虑一个包含重复基类和虚基类的格：

### 第 22.2.2 节 多重继承

```cpp
class Component : public virtual Storable { /* ... */ };

class Receiver : public Component { /* ... */ };
class Transmitter : public Component { /* ... */ };
class Radio : public Receiver, public Transmitter { /* ... */ };
```

或者图形化表示：

```text
Storable
Component
Component
Receiver
Transmitter
Radio
```

这里，一个 `Radio` 对象具有两个 `Component` 类的子对象。因此，在 `Radio` 内从 `Storable` 到 `Component` 的 `dynamic_cast` 将是模糊的，并返回 0。根本无法知道程序员想要哪一个 `Component`：

```cpp
void h1(Radio& r)
{
    Storable* ps = &r; // Radio 具有唯一的 Storable
    // ...
    Component* pc = dynamic_cast<Component*>(ps); // pc = 0; Radio 有两个 Components
    // ...
}
```

通常——并且典型地——程序员（以及查看单个翻译单元的编译器）不知道完整的类格。相反，代码是基于某些子格的知识编写的。

例如，程序员可能只知道 `Radio` 的 `Transmitter` 部分并编写：

```cpp
void h2(Storable* ps) // ps 可能指向或不指向 Component
{
    if (Component* pc = dynamic_cast<Component*>(ps)) {
        // 我们有一个组件！
    }
    else {
        // 它不是一个 Component
    }
}
```

对于指向 `Radio` 对象指针的模糊性，通常无法在编译时检测。

这种运行时模糊性检测仅对虚基类是必要的。对于普通基类，在向下转换（即，朝向派生类；§22.2）时，给定的转换总是有唯一的子对象（或者没有）。与虚基类等价的模糊性发生在向上转换（即，朝向基类）时，但这样的模糊性会在编译时被捕获。

### 22.2.3 static_cast 和 dynamic_cast

`dynamic_cast` 可以从多态虚基类转换到派生类或兄弟类（§22.2.1）。`static_cast`（§11.5.2）不检查它转换的对象，因此它不能：

```cpp
void g(Radio& r)
{
    Receiver* prec = &r;
    // Receiver 是 Radio 的普通基类
    Radio* pr = static_cast<Radio*>(prec); // 正常，未检查
    pr = dynamic_cast<Radio*>(prec);       // 正常，运行时检查

    Storable* ps = &r;
    // Storable 是 Radio 的虚基类
    pr = static_cast<Radio*>(ps); // 错误 : 不能从虚基类转换
    pr = dynamic_cast<Radio*>(ps); // 正常，运行时检查
}
```

`dynamic_cast` 需要一个多态操作数，因为非多态对象中没有存储可用于查找其作为基类的对象的信息。特别是，一种布局约束由其他语言（如 Fortran 或 C）确定的类型的对象可以作为虚基类。对于这种类型的对象，只有静态类型信息可用。然而，提供运行时类型识别所需的信息包括实现 `dynamic_cast` 所需的信息。

为什么有人想要使用 `static_cast` 进行类层次结构导航？使用 `dynamic_cast` 会伴随运行时代价（§22.2.1）。更重要的是，有数百万行代码是在 `dynamic_cast` 可用之前编写的。这些代码依赖于其他方式来确保转换有效，因此 `dynamic_cast` 所做的检查被视为冗余。然而，这样的代码通常使用 C 风格强制转换（§11.5.3）编写；通常晦涩的错误仍然存在。只要可能，使用更安全的 `dynamic_cast`。

编译器不能假设 `void*` 指向的内存的任何内容。这意味着 `dynamic_cast`——必须查看对象以确定其类型——不能从 `void*` 转换。为此，需要 `static_cast`。例如：

```cpp
Radio* f1(void* p)
{
    Storable* ps = static_cast<Storable*>(p); // 信任程序员
    return dynamic_cast<Radio*>(ps);
}
```

`dynamic_cast` 和 `static_cast` 都尊重 `const` 和访问控制。例如：

```cpp
class Users : private set<Person> { /* ... */ };

void f2(Users* pu, const Receiver* pcr)
{
    static_cast<set<Person>*>(pu);  // 错误 : 访问违规
    dynamic_cast<set<Person>*>(pu); // 错误 : 访问违规

    static_cast<Receiver*>(pcr);  // 错误 : 不能移除 const
    dynamic_cast<Receiver*>(pcr); // 错误 : 不能移除 const

    Receiver* pr = const_cast<Receiver*>(pcr); // 正常
    // ...
}
```

使用 `static_cast` 或 `reinterpret_cast` 不可能转换到私有基类，并且“移除 const”（或 `volatile`）需要 `const_cast`（§11.5.2）。即使那样，只有当对象最初未声明为 `const`（或 `volatile`）时（§16.2.9），使用结果才是安全的。

### 22.2.4 恢复接口

从设计角度来看，`dynamic_cast`（§22.2.1）可以被视为一种询问对象是否提供特定接口的机制。

作为一个例子，考虑一个简单的对象输入/输出系统。用户希望从流中读取对象，确定它们是预期的类型，然后使用它们。例如：

```cpp
void user()
{
    // ... 打开假设包含形状的文件，并将 ss 附加为该文件的 istream ...
    unique_ptr<Io_obj> p {get_obj(ss)}; // 从流中读取对象

    if (auto sp = dynamic_cast<Shape*>(p.get())) {
        sp->draw(); // 使用 Shape
        // ...
```

