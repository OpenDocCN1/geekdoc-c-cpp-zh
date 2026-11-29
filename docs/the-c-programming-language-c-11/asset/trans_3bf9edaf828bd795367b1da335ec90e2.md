
内置类型的简单聚合。或者，如果应用程序缺乏合适的“小型高效类型”，当使用过于通用且昂贵的类时，可能会导致严重的运行时和空间低效。

## 16.4 建议

- [1] 将概念表示为类；§16.1.
- [2] 将类的接口与其实现分离；§16.1.
- [3] 只有在数据真正只是数据且对数据成员没有有意义的不变量时，才使用公共数据（结构体）；§16.2.4.
- [4] 定义构造函数来处理对象的初始化；§16.2.5.
- [5] 默认将单参数构造函数声明为 explicit；§16.2.6.
- [6] 将不修改其对象状态的成员函数声明为 const；§16.2.9.
- [7] 具体类型是最简单的类种类。在适用的情况下，优先使用具体类型，而非更复杂的类和普通数据结构；§16.3.
- [8] 只有在需要直接访问类的表示时，才将函数设为成员；§16.3.2.
- [9] 使用命名空间使类与其辅助函数之间的关联显式化；§16.3.2.
- [10] 将不修改其对象值的成员函数设为 const 成员函数；§16.2.9.1.
- [11] 将需要访问类的表示但无需针对特定对象调用的函数设为静态成员函数；§16.2.12.

*此页故意留空*

## 构造、清理、复制和移动

> 无知比知识更容易滋生自信。
> – 查尔斯·达尔文

- 简介
- 构造函数和析构函数
  - 构造函数和不变量；析构函数和资源；基类和成员析构函数；
  - 调用构造函数和析构函数；虚析构函数
- 类对象初始化
  - 无构造函数的初始化；使用构造函数的初始化；默认构造函数；
  - 初始化列表构造函数
- 成员和基类初始化
  - 成员初始化；基类初始化器；委托构造函数；类内初始化器；静态成员初始化
- 复制和移动
  - 复制；移动
- 生成默认操作
  - 显式默认；默认操作；使用默认操作；删除的函数
- 建议

## 17.1 简介

本章关注对象“生命周期”的技术方面：如何创建对象、如何复制对象、如何移动对象，以及在对象消失后如何清理？什么是“复制”和“移动”的恰当定义？例如：

```
string ident(string arg)    // string passed by value (copied into arg)
{
    return arg;             // return string (move the value of arg out of ident()) to a caller
}
```

```
int main()
{
    string s1 {"Adams"};    // initialize string (construct in s1).
    s1 = ident(s1);         // copy s1 into ident
    // move the result of ident(s1) into s1;
    // s1's value is "Adams".

    string s2 {"Pratchett"}; // initialize string (construct in s2)
    s1 = s2;                // copy the value of s2 into s1
    // both s1 and s2 have the value "Pratchett".
}
```

显然，在调用 ident() 之后，s1 的值应当是 "Adams"。我们将 s1 的值复制到参数 arg 中，然后将 arg 的值从函数调用中（移回）移入 s1。接下来，我们用值 "Pratchett" 构造 s2 并将其复制到 s1 中。最后，在 main() 退出时，我们销毁变量 s1 和 s2。移动与复制的区别在于：复制后两个对象必须具有相同的值，而移动后移动源不需要保留其原始值。当源对象不会再被使用时，可以使用移动。它们特别适用于实现移动资源的概念（§3.2.1.2, §5.2）。

这里使用了几个函数：

- 用字符串字面量初始化字符串的复制构造函数（用于 s1 和 s2）
- 复制字符串的复制构造函数（复制到函数参数 arg 中）
- 移动构造函数，将字符串的值（从 arg 移出 ident()）移入保存 ident(s1) 结果的临时变量中
- 移动赋值，将字符串的值（从保存 ident(s1) 结果的临时变量移入 s1）
- 复制赋值，复制字符串（从 s2 到 s1）
- 析构函数，释放 s1 和 s2 以及保存 ident(s1) 结果的临时变量所拥有的资源

优化器可以消除其中一些工作。例如，在这个简单的示例中，临时变量通常会被消除。但是，原则上，这些操作会被执行。

构造函数、复制和移动赋值操作以及析构函数直接支持对生命周期和资源管理的看法。对象在其构造函数完成后被视为其类型的对象，并且在其析构函数开始执行之前仍保持为该类型的对象。对象生命周期与错误之间的交互在 §13.2 和 §13.3 中进一步探讨。特别是，本章不讨论半构造和半销毁对象的问题。

对象构造在许多设计中起着关键作用。这种广泛的用途体现在支持初始化的语言特性的范围和灵活性中。

对于某个类型，构造函数、析构函数以及复制和移动操作在逻辑上并非分离的。我们必须将它们定义为一组匹配的函数，否则会遭遇逻辑或性能问题。如果类 X 有一个执行非平凡任务的析构函数，例如自由存储释放或锁释放，则该类可能需要一整套函数：

```
class X {
X(Sometype); // "ordinary constructor". create an object
X(); // default constructor
X(const X&); // copy constructor
X(X&&); // move constructor
X& operator=(const X&); // copy assignment: clean up target and copy
X& operator=(X&&); // move assignment: clean up target and move
~X(); // destructor: clean up
... ;
};
```

对象被复制或移动的情况有五种：

- 作为赋值的源
- 作为对象初始化器
- 作为函数参数
- 作为函数返回值
- 作为异常

在所有情况下，都会应用复制或移动构造函数（除非可以被优化掉）。

除了对命名对象和自由存储上的对象进行初始化外，构造函数还用于初始化临时对象（§6.4.2）以及实现显式类型转换（§11.5）。

除了“普通构造函数”之外，这些特殊成员函数可以由编译器生成；参见 §17.6。

本章充满了规则和技术细节。这些对于全面理解是必要的，但大多数人只是从示例中学习一般规则。

## 17.2 构造函数和析构函数

我们可以通过定义构造函数（§16.2.5, §17.3）来指定类对象应如何初始化。为了与构造函数相辅相成，我们可以定义析构函数，以确保在对象销毁点（例如，当它超出作用域时）进行“清理”。C++ 中一些最有效的资源管理技术依赖于构造函数/析构函数对。依赖于一对操作的其他技术也是如此，例如 do/undo、start/stop、before/after 等。例如：

```
struct Tracer {
string mess;
Tracer(const string& s) :mess(s) { clog << mess; }
Tracer() { clog << "*** <mess>"; }
};
```

```
void f(const vector<int>& v)
{
Tracer tr {"in f\n"};
for (auto x : v) {
Tracer tr {string{"v loop "}+to_string(x)+"\n"}; // §25.2.5.1
// ...
}
}
```

我们可以尝试一次调用：

```
f((2,3,5));
```

这将向日志流打印：

```
in f()
v loop 2
v loop 3
v loop 2
v loop 3
v loop 5
v loop 5
v loop 5
in f()
```

## 17.2.1 构造函数和不变量

与类同名的成员称为构造函数。例如：

```
class Vector {
public:
Vector(int s);
... 
};
```

构造函数声明指定参数列表（与函数完全相同）但没有返回类型。类名不能在类内用于普通成员函数、数据成员、成员类型等。例如：

```
struct S {
S(); // fine
void S(int); // error: no type can be specified for a constructor
int S; // error: the class name must denote a constructor
enum S { foo, bar }; // error: the class name must denote a constructor
};
```

构造函数的工作是初始化其类的一个对象。通常，该初始化必须建立类不变量，即在从类外部调用成员函数时必须保持的条件。考虑：

```
class Vector {
public:
Vector(int s);
... 
private:
double* elem; // elem points to an array of sz doubles
int sz; // sz is non-negative
};
```

这里（如常见情况一样），不变量以注释形式给出：“elem 指向一个包含 sz 个 double 的数组”和“sz 为非负数”。构造函数必须使其为真。例如：
