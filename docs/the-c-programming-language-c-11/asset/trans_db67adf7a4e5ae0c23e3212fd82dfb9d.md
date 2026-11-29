

```
std::cout << *s++;
}
throw std::runtime_error("extra arguments provided to printf");
}
```

这个 printf() 会查找并打印第一个非格式参数，“剥离”该参数，然后递归调用自身。当没有更多非格式参数时，它会调用第一个（更简单的）printf()。普通字符（即，不是 % 格式说明符）会被直接打印。

对 << 的重载取代了格式说明符中（可能有误的）“提示”的使用。如果一个参数有为其定义 << 的类型，则打印该参数；否则，该调用不进行类型检查，程序将永远无法运行。% 后的格式字符不被使用。我可以想象此类字符的类型安全用途，但本示例的目的不是设计完美的 printf()，而是解释可变参数模板。

Args... 定义了所谓的参数包。参数包是一系列（类型/值）对，你可以从第一个开始“剥离”参数。当带有两个或更多参数调用 printf() 时

```
void printf(const char* s, T value, Args... args);
```

会被选中，第一个参数作为 s，第二个作为 value，其余（如果有）被打包到参数包 args 中以供后续使用。在调用 printf(s, args...) 时，参数包 args 被展开，args 的第一个元素被选为 value，且 args 比上一次调用少一个元素。此过程持续到 args 为空，因此我们调用：

```
void printf(const char*);
```

如果我们真的想这么做，可以检查 printf() 格式指令，例如 %s。例如：

```
template<typename T, typename... Args> // variadic template argument list: one or more arguments
void printf(const char* s, T value, Args... args) // function argument list: two or more arguments
{
    while (s && *s) {
        if (*s == '%') { // a format specifier or %%
            switch (*++s) {
            case '%': // not format specifier
                break;
            case 's':
                if (is<C_style_string<T>>() && is_list<T>())
                    throw runtime_error("Bad printf() format");
                break;
            case 'd':
                if (is_integral<T>()) throw runtime_error("Bad printf() format");
                break;
            case 'g':
                if (is_floating_point<T>()) throw runtime_error("Bad printf() format");
                break;
            }
        }
    }
}
```

```
std::cout << value; // use first non-format argument
return print(args...); // do a recursive call with the tail of the argument list
}
std::cout << args...;
}
throw std::runtime_error("extra arguments provided to print!");
}
```

标准库提供了 `std::is_integral` 和 `std::is_floating_point`，但你需要自己实现 `is_C_style_string`。

## 28.6.2 技术细节

如果你熟悉函数式编程，你会发现 `print()` 示例（§28.6）是一种相当标准技术的不寻常表示法。如果不熟悉，这里有一些可能有帮助的最小技术示例。首先，我们可以声明并使用一个简单的可变参数模板函数：

```
template<typename... Types>
void f(Types... args); // variadic template function
```

也就是说，f() 是一个可以用任意数量的任意类型参数调用的函数：

- `f(); // OK: args contains no arguments`
- `f(1); // OK: args contains one argument: int`
- `f(2, 1.0); // OK: args contains two arguments: int and double`
- `f(2, 1.0, "Hello"); // OK: args contains three arguments: int, double, and const char*`

可变参数模板使用 ... 表示法定义：

```
template<typename... Types>
void f(Types... args); // variadic template function
```

Types 声明中的 typename... 指定 Types 是一个模板参数包。args 类型中的 ... 指定 args 是一个函数参数包。每个 args 函数参数的类型是对应的 Types 模板参数。我们可以使用 class...，其含义与 typename... 相同。省略号 (...) 是一个独立的词法标记，因此你可以在其前后放置空格。该省略号可以出现在语法的许多不同位置，但它始终表示“零个或多个某物的出现”）。将参数包视为编译器已记住类型的一系列值。例如，我们可以图形化表示 <'c',127,string("Bob"),3.14> 的参数包：

| char | int | string | double |
|---|---|---|---|
| 'c' | 127 | "Bob" | 3.14 |

这通常被称为元组。C++ 标准未指定内存布局。例如，它可能与这里所示相反（最后一个元素位于最低内存地址；§28.5）。然而，这是一种紧凑而非链式的表示。要访问一个值，我们需要从开头开始，逐步找到我们想要的内容。Tuple 的实现演示了该技术（§28.5）。我们可以找到第一个元素的类型并使用它进行访问，然后可以（递归地）继续处理下一个参数。如果需要，我们可以使用类似于 Tuple（以及 std::tuple；§28.6.4）的 get<k> 来实现索引访问的外观，但不幸的是，没有直接的语言支持。

如果你有一个参数包，可以通过在其后放置 ... 将其展开为元素序列。例如：

```
template<typename T, typename... Args>
void print(const char* s, T value, Args... args)
{
    // ...
    return print(++s, args...); // do a recursive call with the elements of args as arguments
    // ...
}
```

将参数包展开为其元素不仅限于函数调用。例如：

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
X<B,By,Bz> x3(2,3,4);
```

在这里，Bases... 表示 X 有零个或多个基类。在初始化 X 时，构造函数需要 Bases 可变参数模板参数中指定的类型的零个或多个值。这些值逐个传递给相应的基类初始化器。

我们可以使用省略号表示“零个或多个某物的元素”，在大多数需要元素列表的地方（§iso.14.5.3），例如：

- A template argument list
- A function argument list
- An initializer list
- A base specifier list
- A base or member initializer list
- A sizeof... expression

sizeof... 表达式用于获取参数包中的元素数量。例如，我们可以为元组定义一个构造函数，前提是给定一个 pair 且元组元素数量为二：

```
template<typename... Types>
class tuple {
    // ...
    template<typename T, typename U, typename = Enable_if<sizeof...(Types)==2>
    tuple(const pair<T,U>&);
};
```

## 28.6.3 转发

可变参数模板的主要用途之一是从一个函数向另一个函数进行转发。考虑如何编写一个函数，它接受要调用的“某物”以及可能为空的参数列表，将这些参数作为参数传递给“某物”：

```
template<typename F, typename... T>
void call(F& f, T&... t)
{
	f(forward<T>(t)...);
}
```

这非常简单，也不是假设性的示例。标准库的 thread 使用这种技术的构造函数（§5.3.1，§42.2.2）。我使用推导的模板参数类型的按值引用传递，以便能够正确地区分值和左值（§23.5.2.1），并使用 std::forward() 来利用这一点（§35.5.1）。T&... 中的 ... 读作“接受零个或多个 && 参数，每个参数的类型为对应的 T”。forward<T>(t)... 中的 ... 读作“转发来自 t 的零个或多个参数”。

我为要调用的“某物”的类型使用了模板参数，因此 call() 可以接受函数、函数指针、函数对象和 lambda 表达式。

我们可以测试 call()：

```
void g0()
{
	cout << "g0()\n";
}
```

```
template<typename T>
void g1(const T& t)
{
	cout << "g1(): " << t << '\n';
}
```

```
void g1id(double t)
{
	cout << "g1id(): " << t << '\n';
}
```

```
template<typename T, typename T2>
void g2(const T& t, T2& t2)
{
	cout << "g2(): " << t << ' ' << t2 << '\n';
}
```

```
void test()
{
	call(g0);
	call(g1);		// error: too few arguments
```

