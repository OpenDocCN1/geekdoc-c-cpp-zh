

```
    std::cout << value;                // use first non-format argument
    return printf(++s, args...);       // do a recursive call with the tail of the argument list
}

std::cout << s++;
}
throw std::runtime_error("extra arguments provided to printf");
}
```

标准库提供了 `std::is_integral` 和 `std::is_floating_point`，但 `is_C_style_string` 得由你自己来构造。

### 28.6.2 技术细节

如果你熟悉函数式编程，你可能会觉得 **printf()** 示例（§28.6）是一种不寻常的记法，用来表达一种相当标准的技术。如果不熟悉，下面是一些可能有所帮助的最简技术示例。首先，我们可以声明并使用一个简单的可变参数模板函数：

```
template<typename... Types>
void f(Types... args);    // variadic template function
```

也就是说，**f()** 是一个可以用任意数量、任意类型的实参调用的函数：

```
f();                // OK: args contains no arguments
f(1);                // OK: args contains one argument: int
f(2, 1.0);           // OK: args contains two arguments: int and double
f(2, 1.0, "Hello");  // OK: args contains three arguments: int, double, and const char*
```

可变参数模板使用 `...` 记法定义：

```
template<typename... Types>
void f(Types... args);   // variadic template function
```

在 **Types** 的声明中，`typename...` 指定 **Types** 是一个*模板参数包*。**args** 的类型中的 `...` 指定 **args** 是一个*函数参数包*。每个 **args** 函数实参的类型是对应的 **Types** 模板实参。我们可以使用 `class...`，其含义与 `typename...` 相同。省略号（`...`）是一个独立的词法记号，因此你可以在它前后放置空白。省略号可以出现在文法的许多不同位置，但它始终表示“某个东西的零次或多次出现”。可以把参数包看作编译器已经记住其类型的一串值序列。例如，我们可以用图形方式表示 `{'c',127,string("Bob"),3.14}` 的参数包：

| char | int | string | double |
|---|---|---|---|
| 'c' | 127 | "Bob" | 3.14 |

这通常称为*元组*。内存布局并未由 C++ 标准规定。例如，它可能与此处所示相反（最后一个元素位于最低内存地址；§28.5）。不过，它是一种密集的、而非链式的表示。要取到一个值，我们需要从头开始，逐步推进到我们想要的位置。Tuple 的实现演示了这种技术（§28.5）。我们可以找到第一个元素的类型并用它来访问，然后可以（递归地）继续处理下一个实参。如果我们愿意，我们可以用类似 get<b> 的东西为 Tuple（以及 std::tuple；§28.6.4）提供带索引访问的外观，但不幸的是，语言层面没有直接支持。

如果你有参数包，可以在其后放置一个 ... 将其展开为它的元素序列。例如：

```
template<typename T, typename... Args>
void print(const char* s, T value, Args... args)
{
    // ...
    return print(++s, args...);  // do a recursive call with the elements of args as arguments
    // ...
}
```

将参数包展开为其元素并不限于函数调用。例如：

```
template<typename... Bases>
class X : public Bases... {
public:
    X(const Bases&... b) : Bases(b)... { }
};
```

```
X<> x0;
X<B> x1(1);
X<B,By> x2(2,3);
X<Bx,By,Bz> x3(2,3,4);
```

这里，Bases... 表示 X 有零个或多个基类。当要初始化一个 X 时，构造函数需要零个或多个值，其类型由 Bases 可变参数模板实参指定。这些值逐一传递给相应的基类初始化器。

在需要元素列表的大多数地方（§iso.14.5.3），我们可以用省略号表示“某个东西的零个或多个元素”，例如：

-   模板实参列表
-   函数实参列表
-   初始化器列表
-   基类说明符列表
-   基类或成员初始化器列表
-   sizeof... 表达式

sizeof... 表达式用于获取参数包中元素的数量。例如，我们可以为元组定义一个构造函数，它接受一个 pair，前提是元组元素的数量为二：

```
template<typename... Types>
class tuple {
    ...
    template<typename T, typename U, typename = Enable_if<sizeof...(Types)==2>>
    tuple(const pair<T,U>&);
};
```

### 28.6.3 转发

可变参数模板的主要用途之一是从一个函数向另一个函数转发。考虑如何编写一个函数，它接受要调用的某个东西，以及一个可能为空、要作为实参传给该“某个东西”的实参列表：

```
template<typename F, typename... T>
void call(F&& f, T&&... t)
{
    f(std::forward<T>(t)...);
}
```

这相当简单，而且并非假设性的例子。标准库的 **thread** 就有使用这种技术的构造函数（§5.3.1、§4.2.2）。我使用对推导出的模板实参类型的引用传递，以便能够正确区分右值和左值（§23.5.2.1），并使用 **std::forward**() 来利用这一点（§35.5.1）。**T&&...** 中的 ... 读作“接受零个或多个 **&&** 实参，每个实参的类型都是相应的 **T** 的类型”。**forward<T>(t)...** 中的 ... 读作“转发来自 **t** 的零个或多个实参”。

我为要调用的“某个东西”的类型使用了模板实参，这样 **call()** 就可以接受函数、函数指针、函数对象和 lambda。

我们可以测试 **call()**：

```
    void g0()
    {
        cout << "g0()\n";
    }

    template<typename T>
    void g1(const T& t)
    {
        cout << "g1(" << t << ")\n";
    }

    void g1d(double t)
    {
        cout << "g1d(" << t << ")\n";
    }

    template<typename T, typename T2>
    void g2(const T& t, T2&& t2)
    {
        cout << "g2(" << t << ',' << t2 << ")\n";
    }

    void test()
    {
        call(g0);           // error: too few arguments
        call(g1);
    }

call(g1<int>, 1);
call(g1<const char*>, "hello");
call(g1<double>, 1.2);
call(g1d, 1.2);
call(g1d, "No way!"); // error: wrong argument type for g1d()
call(g1d, 1.2, "I can't count"); // error: too many arguments for g1d()
call(g2<double, string>, 1, "world!");

int i = 99; // testing with lvalues
const char* p = "Trying";
call(g2<double, string>, i, p);

call([](int i) { cout << "i = " << i << "\n"; });
call([](int i) { cout << "10: " << i << "\n"; }, 17);
call([](int i) { cout << "1: " << i << "\n"; });
```

我必须明确指定要传递哪个模板函数的特化，因为 `call()` 无法从其他实参的类型推断出该使用哪一个。

### 28.6.4 标准库的 tuple

§28.5 中简单的 `Tuple` 有一个明显的弱点：它最多只能处理四个元素。本节给出标准库 `tuple` 的定义（来自 <tuple>，§34.2.4.2），并解释实现它所用的技术。`std::tuple` 与我们简单的 `Tuple` 之间的关键区别在于，前者使用可变参数模板来消除对元素数量的限制。以下是关键定义：

```
template<typename Head, typename... Tail>
class tuple<Head, Tail...>
: private tuple<Tail...> { // here is the recursion
/*
Basically, a tuple stores its head (first (type,value) pair)
and derives from the tuple of its tail (the rest of the (type/value) pairs).
Note that the type is encoded in the type, not stored as data
*/

typedef tuple<Tail...> inherited;
public:

constexpr tuple() { } // default: the empty tuple

// Construct tuple from separate arguments:
tuple(Add_const_reference<Head>& v, Add_const_reference<Tail>... vtail)
: m_head(v), inherited(vtail...) { }

// Construct tuple from another tuple:
template<typename... VValues>
tuple(const tuple<VValues...>& other)
: m_head(other.head()), inherited(other.tail()) { }
```

