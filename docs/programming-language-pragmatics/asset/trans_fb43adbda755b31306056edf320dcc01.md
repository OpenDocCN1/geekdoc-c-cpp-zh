

```cpp
class fn_call {
public:
    virtual void operator()() = 0;
};
void schedule_at(fn_call& fc, time t) {
    ...
}
...
void foo(int a, double b, char c) {
    ...
}
```

```cpp
class call_foo : public fn_call {
    int arg1;
    double arg2;
    char arg3;
public:
    call_foo(int a, double b, char c) : // constructor
        arg1(a), arg2(b), arg3(c) {
        // member initialization is all that is required
    }
    void operator()() {
        foo(arg1, arg2, arg3);
    }
};
```

```cpp
...
call_foo cf(3, 3.14, 'x'); // declaration/constructor call
schedule_at(cf, now() + delay);
// at some point in the future, the discrete event system
// will call cf.operator()(), which will cause a call to
// foo(3, 3.14, 'x')
```

图 10.5 子程序指针和虚方法：类 call_foo 封装了一个子程序指针以及要传递给子程序的值。它导出一个无参数子程序，可用于触发封装的调用。

- 36. 什么是抽象方法（在 C++ 中也称为纯虚方法，在 Eiffel 中称为延迟特性）？
- 37. 什么是逆赋值？为什么它需要运行时检查？
- 38. 什么是 vtable？它是如何使用的？
- 39. 什么是脆弱基类问题？
- 40. 什么是抽象（延迟）类？
- 41. 解释虚方法对对象闭包的重要性。

## 10.5 混入继承

在构建面向对象系统时，往往很难设计出一个完美的继承树，其中每个类恰好只有一个父类。一只猫可能是动物、宠物、家庭成员或宠爱对象。公司数据库中的一个小部件可能是可排序对象（来自报告系统的视角）、可绘图对象（来自窗口系统的视角）或可存储对象（来自文件系统的视角）；我们如何只选一个？

在一般情况下，我们可以想象允许一个类拥有任意数量的父类，每个父类都可以为其提供字段和方法（抽象和具体方法）。几种语言（包括 C++、Eiffel、CLOS、OCaml 和 Python）提供这种“真正的”多重继承；我们将在第 10.6 节中讨论它。不幸的是，它在语言语义和运行时实现方面都引入了相当大的复杂性。在实践中，一种更有限的机制，称为混入继承，通常就是我们真正需要的全部。

### 示例 10.51 接口的动机

以我们的小部件为例。很可能，报告系统并不真正定义什么是小部件；它只需要能够以某些明确定义的方式操作小部件——例如，对它们进行排序。同样，窗口系统可能不需要为小部件提供任何状态或功能；它只需要能够在屏幕上显示它们。为了捕获这类需求，支持混入继承的语言允许程序员定义类必须提供的接口，以便其对象可以在特定上下文中使用。对于小部件，报告系统可能会定义一个 sortable_object 接口；窗口系统可能会定义一个 graphable_object 接口；文件系统可能会定义一个 storable_object 接口。这些接口都不会提供任何实际功能：小部件类的设计者需要提供适当的实现。

实际上——正如我们在第 10.4.2 节中所指出的——接口是一个仅包含抽象方法的类——没有字段或方法体。只要它只继承自一个“真实”父类，一个类就可以“混入”任意数量的接口。如果子程序的形式参数被声明为接口类型，那么任何实现（继承自）该接口的类都可以作为相应的实际参数传递。可以合法传递的对象的类不需要有共同的类祖先。

近年来，混入已成为多重继承的一种常见方法——可以说是主导方法。尽管细节因语言而异，但接口出现在 Java、C#、Scala、Objective-C、Swift、Go、Ada 2005 和 Ruby 等语言中。

### 示例 10.52 将接口混入派生类

详述我们的小部件示例，假设我们已获得通用 Java 代码，该代码将根据某些文本字段对对象进行排序，在 Web 浏览器窗口中显示对象的图形表示（根据需要隐藏和刷新），并在字典数据结构中按名称存储对象引用。每种功能都将由一个接口表示。

如果我们已经开发了一些复杂的小部件对象类，可以通过将适当的接口混入从 widget 派生的类中来利用通用代码，如图 10.6 所示。

### 10.5.1 实现

在像 Ruby、Objective-C 或 Swift 这样使用动态方法查找的语言中，接口的方法可以简单地添加到实现该接口的任何类的方法字典中。在任何需要接口类型的上下文中，常规查找机制都会找到合适的方法。在具有完全静态类型的语言中，其中方法指针预期位于已知的 vtable 偏移量处，需要新的机制。挑战归结为需要对对象有多个视图。

### 示例 10.53 混入继承的编译时实现

在图 10.6 中，方法 dictionary.insert 期望其参数有一个 storable_object 视图——一种查找参数的 get_stored_name 方法的方式。然而，get_stored_name 方法由 augmented_widget 实现，并期望其参数有一个 augmented_widget 视图——一种查找对象字段和其他方法的方式。鉴于 augmented_widget 实现了三个不同的接口，单个 vtable 无法满足要求：其第一个条目不能同时是 sortable_object、graphable_object 和 storable_object 的第一个方法。

最常见的解决方案（如图 10.7 所示）是在每个 augmented_widget 对象中包含三个额外的 vtable 指针——每个已实现的接口一个。然后，对于每个接口视图，我们可以使用一个指向对象中相应 vtable 指针出现位置的指针。该指针从对象开头的偏移量称为“this 修正”；它存储在 vtable 的开头。

假设现在我们希望对 augmented_widget 对象 w 调用 dictionary.insert，w 的地址当前在寄存器 r1 中。编译器知道 w 的 storable_object vtable 指针的偏移量 c，会在将其传递给 insert 之前将 c 加到 r1。到目前为止一切都好。当 insert 调用 storable_object.get_stored_name 时会发生什么？假设 w 的 storable_object 视图可用，例如在寄存器 r1 中，编译器将生成类似于以下内容的代码：

```
r2 = r1    --- vtable address
r3 = r2    --- this correction
3 * r1 = r1 --- address of w
call r(r2+4) --- method address
```

这里我们假设 this 修正占据 vtable 的前四个字节，而 get_stored_name 的地址紧随其后，位于表格的第一个常规插槽中。我们还假设 this 应该在寄存器 r3 中传递，并且没有其他参数。在典型的现代机器上，这段代码是两条指令（一次加载和一次减法）

```
public class widget { ...
}
interface sortable_object {
String get_sort_name();
bool less_than(sortable_object o);
// All methods of an interface are automatically public.
}
interface graphable_object {
void display_at(Graphics g, int x, int y);
// Graphics is a standard library class that provides a context
// in which to render graphical objects.
}
interface storable_object {
String get_stored_name();
}
class named_widget extends widget implements sortable_object {
public String name;
public String get_name() { return name; }
public bool less_than(sortable_object o) {
return (name.compareTo(o.get_sort_name()) < 0);
} // compareTo is a method of the standard library class String.
}
class augmented_widget extends named_widget
implements graphable_object, storable_object {
... // more data members
public void display_at(Graphics g, int x, int y) {
... // series of calls to methods of g
}
public String get_stored_name() {return name;}
}
...
class sorted_list {
public void insert(sortable_object o) { ...
public storable_object first() { ...
}
class browser_window extends Frame {
// Frame is the standard library class for windows.
public void add_to_window(graphable_object o) { ...
...
}
class dictionary {
public void insert(storable_object o) { ...
public storable_object lookup(String name) { ...
...
}
}
```

图 10.6 Java 中的接口类。通过在 named_widget 中实现 sortable_object 接口，并在 augmented_widget 中实现 graphable_object 和 storable_object 接口，我们获得了将这些类的对象传递给 sorted_list.insert、browser_window.add_to_window 和 dictionary.insert 等例程的能力。

