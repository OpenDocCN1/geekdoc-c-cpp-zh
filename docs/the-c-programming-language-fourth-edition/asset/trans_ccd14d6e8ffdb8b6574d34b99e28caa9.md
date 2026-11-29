

像公共数据一样，数据不易重构，因为没有好的方法找到所有使用位置。因此，保护数据（protected data）成为软件维护的一个问题。

幸运的是，你不必使用保护数据；私有（private）是类中的默认访问权限，通常也是更好的选择。根据我的经验，将大量信息放置在公共基类中供派生类直接使用，始终存在其他替代方案。

然而，这些反对意见对于保护成员函数来说并不重要；将操作指定为 protected 是供派生类使用的一种良好方式。§21.2.2 中的 `Ival_slider` 就是一个例子。如果该示例中的实现类是私有的，进一步的派生将不可行。另一方面，使提供实现细节的基类变为 public 会招致错误和误用。

## 20.5.2 对基类的访问权限

与成员类似，基类可以被声明为 private、protected 或 public。例如：`class X : public B { /* ... */ };`

```cpp
class Y : protected B { /* ... */ };
```

```cpp
class Z : private B { /* ... */ };
```

不同的访问说明符服务于不同的设计需求：

- **public** 派生使派生类成为其基类的子类型。例如，X 是 B 的一种。这是最常见的派生形式。
- **private** 基类在通过限制基类的接口来定义类以提供更强保证时最有用。例如，**B** 是 **Z** 的实现细节。§25.3 中添加类型检查的指向**指针的 Vector** 模板（其基类为 `Vector<void*>`）是一个很好的例子。
- **protected** 基类在进一步派生是常态的类层次结构中很有用。与 **private** 派生类似，**protected** 派生用于表示实现细节。§21.2.2 中的 **Ival_slider** 是一个很好的例子。

基类的访问说明符可以省略。在这种情况下，基类默认为 **class** 的私有基类和 **struct** 的公共基类。例如：

```cpp
class XX : B { /* ... */ };
// B is a private base
```

```cpp
struct YY : B { /* ... */ };
// B is a public base
```

人们期望基类是 **public** 的（即表达子类型关系），因此对于 **class** 来说，省略基类的访问说明符可能会令人惊讶，但对于 **struct** 则不会。

基类的访问说明符控制对基类成员的访问以及从派生类类型到基类类型的指针和引用转换。考虑一个从基类 **B** 派生的类 **D**：

- 如果 B 是 **private** 基类，其公共和保护成员只能被 **D** 的成员函数和友元使用。只有 **D** 的友元和成员才能将 `D*` 转换为 `B*`。
- 如果 B 是 **protected** 基类，其公共和保护成员只能被 **D** 的成员函数和友元以及从 **D** 派生的类的成员函数和友元使用。只有 **D** 的友元和成员以及从 **D** 派生的类的友元和成员才能将 `D*` 转换为 `B*`。
- 如果 B 是 **public** 基类，其公共成员可被任何函数使用。此外，其保护成员可被 **D** 的成员和友元以及从 **D** 派生的类的成员和友元使用。任何函数都可以将 `D*` 转换为 `B*`。

这基本上重申了成员访问的规则（§20.5）。在设计类时，我们选择基类的访问权限的方式与选择成员的方式相同。关于示例，请参见 §21.2.2 中的 `Ival_slider`。

### 20.5.2.1 多继承与访问控制

如果在多继承格（§21.3）中可以通过多条路径到达基类的名称，则如果通过任何一条路径都可访问，它就是可访问的。例如：

```cpp
struct B {
    int m;
    static int sm;
    // ...
};
```

```cpp
class D1 : public virtual B { /* ... */ };
class D2 : public virtual B { /* ... */ };
class D12 : public D1, private D2 { /* ... */ };
D12* pd = new D12;
B* pb = pd;
// OK: accessible through D1
int i1 = pd->m;
// OK: accessible through D1
```

如果一个实体可以通过几条路径到达，我们仍然可以无歧义地引用它。例如：

```cpp
class X1 : public B { /* ... */ };
class X2 : public B { /* ... */ };
class XX : public X1, public X2 { /* ... */ };
XX* pxx = new XX;
int i1 = pxx->m;
// error, ambiguous: XX::X1::B::m or XX::X2::B::m?
int i2 = pxx->sm;
// OK: there is only one B::sm in an XX (sm is a static member)
```

## 20.5.3 using 声明与访问控制

using 声明（§14.2.2, §20.3.5）不能用于获取额外信息的访问权限。它只是一种使可访问信息更易于使用的机制。另一方面，一旦获得访问权限，就可以授权给其他用户。例如：

```cpp
class B {
private:
    int a;
protected:
    int b;
public:
    int c;
};
class D : public B {
public:
    using B::a;
    // error : B::a is private
    using B::b;
    // make B::b publicly available through D
};
```

当 using 声明与 private 或 protected 派生结合使用时，可用于指定对类通常提供的部分而非全部设施的接口。例如：

```cpp
class BB : private B {
    // give access to B::b and B::c, but not B::a
public:
    using B::b;
    using B::c;
};
```

另见 §20.3.5。

## 20.6 指向成员的指针

指向成员的指针是一种类似偏移量的构造，允许程序员间接引用类的成员。`->*` 和 `.*` 运算符可以说是 C++ 中最专业且最少使用的运算符。使用 `->`，我们可以通过命名来访问类的成员 m：`p->m`。使用 `->*`，我们可以访问一个成员（概念上）其名称存储在指向成员的指针 ptom 中：`p->*ptom`。

这允许我们将成员的名称作为参数传递来访问成员。在这两种情况下，p 必须是适当类对象的指针。

指向成员的指针不能赋值给 `void*` 或其他普通指针。空指针（例如，`nullptr`）可以赋值给指向成员的指针，然后表示“无成员”。

### 20.6.1 指向成员函数的指针

许多类提供了简单的、非常通用的接口，旨在以几种不同的方式调用。例如，许多“面向对象”的用户界面定义了一组请求，屏幕上表示的每个对象都应该准备好响应这些请求。此外，这些请求可以直接从程序发出，也可以间接发出。考虑这个想法的一个简单变体：

```cpp
class Std_interface {
public:
    virtual void start() = 0;
    virtual void suspend() = 0;
    virtual void resume() = 0;
    virtual void quit() = 0;
    virtual void full_size() = 0;
    virtual void small() = 0;
    virtual ~Std_interface() {}
};
```

每个操作的确切含义由调用它的对象定义。通常，在发出请求的人或程序与接收请求的对象之间有一层软件。

理想情况下，这种中间软件层不应该需要了解 `resume()` 和 `full_size()` 等个别操作的细节。如果是这样，每当操作变更时，中间层就必须更新。因此，这种中间层只是将从请求源到接收者的表示要调用的操作的数据进行传输。

做到这一点的一种简单方法是发送表示要调用的操作的 `string`。例如，为了调用 `suspend()`，我们可以发送字符串 `"suspend"`。但是，必须有人创建该字符串，并且必须有人对其进行解码以确定它对应哪个操作 – 如果有的话。

通常，这看起来既间接又繁琐。相反，我们可能只需发送表示该操作的整数。例如，`2` 可能用于表示 `suspend()`。然而，虽然整数对机器处理可能很方便，但对人来说可能会变得相当晦涩。我们仍然必须编写代码来确定 `2` 意味着 `suspend()` 并调用 `suspend()`。

然而，我们可以使用指向成员的指针来间接引用类的成员。考虑 `Std_interface`。如果我想为某个对象调用 `suspend()` 而不直接提及 `suspend()`，我需要指向 `Std_interface::suspend()` 的指向成员的指针。我还需要指向我想要挂起的对象的指针或引用。考虑一个琐碎的例子：

```cpp
using Pstd_mem = void (Std_interface::*)(); // pointer-to-member type
void f(Std_interface* p)
{
    Pstd_mem s = &Std_interface::suspend;
    // pointer to suspend()
    p->suspend(); // direct call
    p->*s(); // call through pointer to member
}
```

可以通过对完全限定的类成员名称应用取地址运算符 `&` 来获得 `指向成员的指针`，例如 `&Std_interface::suspend`。类型“指向类 X 成员的指针”的变量使用 `X::*` 形式的声明符进行声明。

