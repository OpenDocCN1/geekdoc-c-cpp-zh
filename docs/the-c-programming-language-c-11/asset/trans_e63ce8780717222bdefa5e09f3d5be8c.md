

或者图形表示：

![](img/998771956065977f4779cce408a47b13_652_0.png)

令人惊讶的是，一种设计相对于另一种设计并没有根本的运行时或空间优势。不过，存在逻辑差异。在复制的 `Ival_slider` 设计中，`BB_popup_ival_slider` 不能隐式转换为 `Ival_slider`（因为这会产生歧义）：

```
void f(Ival_slider* p);
void g(BB_popup_ival_slider* p)
{
    f(p); // error: Popup_ival_slider::Ival_slider or BB_ival_slider::Ival_slider?
}
```

另一方面，可以构建合理的场景，其中虚基设计所暗示的共享会导致从基类进行转换时出现歧义（§22.2）。不过，这类歧义很容易处理。

我们如何为接口在虚基类和复制基类之间做出选择？当然，大多数时候我们没有选择，因为必须符合现有设计。当我们有选择时，可以考虑（令人惊讶的是）复制基解决方案往往会导致略小的对象（因为不需要支持共享的数据结构），并且我们通常从“虚拟构造函数”或“工厂函数”（§21.2.4）获取接口对象。例如：

```
Popup_ival_slider* popup_slider_factory(args)
{
    // ...
    return new BB_popup_ival_slider(args);
    // ...
}
```

从实现（这里是 `BB_popup_ival_slider`）到其直接接口（这里是 `Popup_ival_slider`）不需要显式转换。

### 21.3.6.1 重写虚基函数

派生类可以重写其直接或间接虚基类的虚函数。特别是，两个不同的类可能重写虚基类的不同虚函数。这样，多个派生类可以为虚基类所呈现的接口贡献实现。例如，`Window` 类可能具有 `set_color()` 和 `prompt()` 函数。在这种情况下，`Window_with_border` 可能重写 `set_color()` 作为控制颜色方案的一部分，而 `Window_with_menu` 可能重写 `prompt()` 作为控制用户交互的一部分：

```
class Window {
// ...
virtual void set_color(Color = 0); // set background color
virtual void prompt() = 0;
};

class Window_with_border : public virtual Window {
// ...
void set_color(Color) override; // control background color
};

class Window_with_menu : public virtual Window {
// ...
void prompt() override; // control user interactions
};

class My_window : public Window_with_menu, public Window_with_border {
// ...
};
```

如果不同的派生类重写同一个函数怎么办？只有当某个重写类派生自重写该函数的每个其他类时，这才是允许的。也就是说，一个函数必须重写所有其他函数。例如，My_window 可以重写 prompt() 以改进 Window_with_menu 提供的功能：

```
class My_window : public Window_with_menu, public Window_with_border {
// ...
void prompt() override; // don't leave user interactions to base
};
```

或者图形表示：

![](img/998771956065977f4779cce408a47b13_653_0.png)

如果两个类重写基类函数，但其中没有一个重写另一个，则类层次结构是错误的。原因是没有单个函数可以用于为所有调用提供一致的含义，而不论它们使用哪个类作为接口。或者，使用实现术语，无法构建虚函数表，因为在完整对象上对该函数的调用将是歧义的。例如，如果 §21.3.5 中的 Radio 没有声明 write()，那么 Receiver 和 Transmitter 中的 write() 声明在定义 Radio 时会导致错误。与 Radio 一样，此类冲突通过向最派生类添加重写函数来解决。

为虚基类提供部分（但不是全部）实现的类通常称为 mixin。

## 21.4 建议

- [1] 使用 `unique_ptr` 或 `shared_ptr` 以避免忘记 `delete` 使用 `new` 创建的对象；§21.2.1。
- [2] 避免在旨在作为接口的基类中使用数据成员；§21.2.1.1。
- [3] 使用抽象类来表达接口；§21.2.2。
- [4] 为抽象类提供虚析构函数以确保正确清理；§21.2.2。
- [5] 使用 `override` 在大型类层次结构中明确重写；§21.2.2。
- [6] 使用抽象类来支持接口继承；§21.2.2。
- [7] 使用带有数据成员的基类来支持实现继承；§21.2.2。
- [8] 使用普通多重继承来表达特性的并集；§21.3。
- [9] 使用多重继承将实现与接口分离；§21.3。
- [10] 使用虚基来表示层次结构中某些（但不是所有）类共有的内容；§21.3.5。

## 运行时类型信息

> 过早优化是万恶之源。
> – Donald Knuth.

> 另一方面，
> 我们不能忽视效率。
> – Jon Bentley

- 简介
- 类层次结构导航 dynamic_cast；多重继承；static_cast 和 dynamic_cast；恢复接口
- 双重分派和访问者 双重分派；访问者
- 构造和析构
- 类型识别
- 扩展类型信息
- RTTI 的用途与滥用
- 建议

### 22.1 简介

一般而言，一个类是由一组基类构建而成的。这样的类格通常称为类层次结构。我们努力设计类，使用户无需过分关注类是由其他类组成的方式。特别是，虚调用机制确保当我们在对象上调用函数 f() 时，无论层次结构中哪个类提供了调用所用的 f() 声明，无论哪个类定义了它，都会调用同一个函数。本章解释了如何仅根据基类提供的接口来获取关于完整对象的信息。

### 22.2 类层次结构导航

§21.2 中定义的 Ival_boxes 的一个合理用途是将它们交给一个控制屏幕的系统，并在发生某些活动时让该系统将对象交还给应用程序。我们将控制屏幕的 GUI 库和操作系统设施的组合称为系统。在系统和应用程序之间来回传递的对象通常称为小部件或控件。许多用户界面的工作方式就是这样。从语言角度来看，重要的是系统不知道我们的 Ival_boxes。系统的接口是用系统自己的类和对象来指定的，而不是我们应用程序的类。这是必要且恰当的。然而，这确实有一个不愉快的副作用：我们丢失了关于传递给系统并后来返回给我们的对象类型的信息。

找回对象“丢失”的类型要求我们以某种方式询问对象以揭示其类型。

对对象的任何操作都要求我们拥有适合该对象的指针或引用。因此，在运行时检查对象类型最明显且最有用的操作是一种类型转换：如果对象是预期类型，则返回有效指针；否则返回空指针。dynamic_cast 运算符正是如此。例如，假设“系统”使用指向发生活动的 BBwindow 的指针调用 my_event_handler()。然后它可能使用 Ival_box 的 do_something() 调用我的应用程序代码：

```
void my_event_handler(BBwindow* pw)
{
    if (auto pb = dynamic_cast<Ival_box*>(pw)) { // does pw point to an Ival_box?
        // ...
        int x = pb->get_value(); // use the Ival_box
        // ...
    }
    else { // ... oops! cope with unexpected event ... }
}
```

解释这里发生的事情的一种方式是，dynamic_cast 将用户界面系统的面向实现的语言转换为应用程序的语言。重要的是要注意示例中未提及的内容：对象的实际类型。该对象将是一种特定的 Ival_box，例如 Ival_slider，由一种特定的 BBwindow 实现，例如 BBslider。在“系统”和应用程序之间的这种交互中，既没有必要也不希望使对象的实际类型显式化。接口的存在是为了表示交互的要点。特别是，设计良好的接口隐藏了非必要的细节。

从图形上看，pb=dynamic_cast<Ival_box*>(pw) 的操作可以表示如下：

![](img/998771956065977f4779cce408a47b13_656_0.png)

