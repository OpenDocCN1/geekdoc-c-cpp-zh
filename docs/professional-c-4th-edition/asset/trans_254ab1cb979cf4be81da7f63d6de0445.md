

```
Derived derived;
Base& br = derived;
Derived& dr = static_cast<Derived&>(br);
return 0;
}
```

这些强制类型转换既适用于指针，也适用于引用。它们不适用于对象本身。

请注意，使用 static_cast() 的这些强制类型转换不执行运行时类型检查。它们允许你将任何 Base 指针转换为 Derived 指针，或将 Base 引用转换为 Derived 引用，即使 Base 在运行时实际上并不是 Derived。例如，以下代码可以编译和执行，但使用指针 d 可能导致潜在的灾难性故障，包括对象边界之外的内存覆盖。

```
Base* b = new Base();
Derived* d = static_cast<Derived*>(b);
```

要安全地执行带有运行时类型检查的强制类型转换，请使用 dynamic_cast()，本章稍后将对其进行说明。

static_cast() 并非万能。你不能将一种类型的指针 static_cast() 为另一种不相关类型的指针。如果没有可用的转换构造函数，你不能直接将一种类型的对象 static_cast() 为另一种类型的对象。你不能将 const 类型 static_cast() 为非 const 类型。你不能将指针 static_cast() 为 int。基本上，你不能做任何不符合 C++ 类型规则的事情。

## reinterpret_cast()

reinterpret_cast() 比 static_cast() 稍强大一些，但相应地也更不安全。你可以使用它来执行某些在 C++ 类型规则中不被技术允许，但在某些情况下对程序员来说可能有意义的强制类型转换。例如，你可以将一种类型的引用转换为另一种类型的引用，即使这些类型不相关。同样，你可以将一种指针类型转换为任何其他指针类型，即使它们不通过继承层次结构相关。这通常用于将指针转换为 void*。这可以隐式完成，因此不需要显式强制类型转换。但是，将 void* 转换回正确类型的指针需要 reinterpret_cast()。void* 指针只是指向内存中某个位置的指针。void* 指针没有关联任何类型信息。以下是一些示例：

```
class X {};
class Y {};

int main()
{
    X x;
    Y y;
    X* xp = &x;
    Y* yp = &y;
    // Need reinterpret cast for pointer conversion from unrelated classes
    // static_cast doesn't work.
    xp = reinterpret_cast<X*>(yp);
    // reinterpret_cast required for conversion from pointer to void*
    void* p = xp;
    // Need reinterpret cast for pointer conversion from void*
    xp = reinterpret_cast<X*>(p);
    // Need reinterpret_cast for reference conversion from unrelated classes
    // static_cast doesn't work.
    X& xx = x;
    Y& yx = reinterpret_cast<Y&>(x);
    return 0;
}
```

`reinterpret_cast()` 的一个用例是与平凡可复制类型的二进制 I/O。² 例如，你可以将此类类型的单个字节写入文件。当将文件读回内存时，你可以使用 `reinterpret_cast()` 正确解释从文件读取的字节。

但是，一般来说，你应该非常小心地使用 `reinterpret_cast()`，因为它允许你在不执行任何类型检查的情况下进行转换。

> **警告** 你也可以使用 `reinterpret_cast()` 将指针转换为整数类型，并转换回来。但是，你只能将指针转换为足够大以容纳它的整数类型。例如，尝试使用 `reinterpret_cast()` 将 64 位指针转换为 32 位整数会导致编译错误。

## dynamic_cast()

`dynamic_cast()` 对继承层次结构中的强制类型转换提供运行时检查。你可以使用它来转换指针或引用。`dynamic_cast()` 在运行时检查底层对象的运行时类型信息。如果转换没有意义，`dynamic_cast()` 返回一个空指针（针对指针版本），或抛出一个 `std::bad_cast` 异常（针对引用版本）。

例如，假设你有以下类层次结构：

```
class Base
{
    public:
    virtual ~Base() = default;
};

class Derived : public Base
{
    public:
    virtual ~Derived() = default;
};
```

以下示例展示了 `dynamic_cast()` 的正确用法：

```
Base* b;
Derived* d = new Derived();
b = d;
d = dynamic_cast<Derived*>(b);
```

对引用进行以下 dynamic_cast() 会导致抛出异常：

```
Base base;
Derived dr;
Base& br = base;
try {
    Derived& dr = dynamic_cast<Derived&>(br);
} catch (const bad_cast&) {
    cout << "Bad cast!" << endl;
}
}
```

请注意，你可以使用 static_cast() 或 reinterpret_cast() 沿继承层次结构向下执行相同的转换。dynamic_cast() 的区别在于它执行运行时（动态）类型检查，而 static_cast() 和 reinterpret_cast() 即使转换有误也会执行转换。

如第 10 章所讨论，运行时类型信息存储在对象的虚表中。因此，要使用 dynamic_cast()，你的类必须至少有一个虚方法。如果你的类没有虚表，尝试使用 dynamic_cast() 会导致编译错误。例如，Microsoft VC++ 会给出以下错误：

```
error C2683: 'dynamic_cast' : 'MyClass' is not a polymorphic type.
```

## 强制类型转换总结

下表总结了不同情况下应使用的强制类型转换。

| 情况 | 强制类型转换 |
|---|---|
| 移除 const 属性 | const_cast() |
| 语言支持的显式转换（例如，int 到 double，int 到 bool） | static_cast() |
| 用户定义的构造函数或转换支持的显式转换 | static_cast() |
| 一个类的对象到另一个（不相关）类的对象 | 无法完成 |
| 同一继承层次结构中一个类的对象指针到另一个类的对象指针 | 推荐使用 dynamic_cast()，或使用 static_cast() |
| 同一继承层次结构中一个类的对象引用到另一个类的对象引用 | 推荐使用 dynamic_cast()，或使用 static_cast() |
| 类型指针到不相关类型指针 | reinterpret_cast() |
| 类型引用到不相关类型引用 | reinterpret_cast() |
| 函数指针到函数指针 | reinterpret_cast() |

## 作用域解析

作为 C++ 程序员，你需要熟悉 *作用域* 的概念。你程序中的每个名称，包括变量、函数和类名，都位于某个作用域中。你使用命名空间、函数定义、由花括号分隔的块和类定义来创建作用域。在 `for` 循环的初始化语句中初始化的变量作用域限于该 `for` 循环，在该 `for` 循环之外不可见。同样，C++17 为 `if` 和 `switch` 语句引入了初始化器；参见第 1 章。在这样的初始化器中初始化的变量作用域限于 `if` 或 `switch` 语句，在该语句之外不可见。当你尝试访问变量、函数或类时，名称首先在最近的封闭作用域中查找，然后是下一个作用域，依此类推，直到 *全局作用域*。任何不在命名空间、函数、由花括号分隔的块或类中的名称都被假定位于全局作用域。如果在全局作用域中找不到，此时编译器会生成未定义符号错误。

有时，作用域中的名称会隐藏其他作用域中的相同名称。其他时候，你想要的作用域不是程序中特定行的默认作用域解析的一部分。如果你不想对名称使用默认作用域解析，可以使用作用域解析运算符 `::` 将名称与特定作用域限定。例如，要访问类的 *静态* 方法，一种方法是在方法前加上类名（其作用域）和作用域解析运算符。第二种方法是通过该类的对象访问 `static` 方法。以下示例演示了这些选项。示例定义了一个带有静态 `get()` 方法的类 `Demo`，一个全局作用域的 `get()` 函数，以及一个位于 `NS` 命名空间中的 `get()` 函数。

```
class Demo
{
public:
    static int get() { return 5; }
};

int get() { return 10; }

namespace NS
{
    int get() { return 20; }
}
```

全局作用域没有名称，但你可以单独使用作用域解析运算符（不带名称前缀）来专门访问它。不同的 `get()` 函数可以按以下方式调用。在此示例中，代码本身位于 `main()` 函数中，该函数始终位于全局作用域：

```
int main()
{
    auto pd = std::make_unique<Demo>();
    Demo d;

    std::cout << pd->get() << std::endl; // prints 5
    std::cout << d.get() << std::endl; // prints 5
    std::cout << NS::get() << std::endl; // prints 20
    std::cout << Demo::get() << std::endl; // prints 5
    std::cout << ::get() << std::endl; // prints 10
    std::cout << get() << std::endl; // prints 10

    return 0;
}
```

