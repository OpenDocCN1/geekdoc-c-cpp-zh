

那个函数 f() 可以定义为：

```cpp
void f(int x) { /* we can modify x here */ }
```

或者，我们可以将 f() 定义为：

```cpp
void f(const int x) { /* we cannot modify x here */ }
```

无论哪种情况，f() 可以或不能修改的参数都是调用者所提供内容的一个副本，因此不存在对调用上下文进行隐蔽修改的危险。

函数参数名不属于函数类型的一部分，在不同声明中也不必相同。例如：

```cpp
int& max(int& a, int& b, int& c); // return a reference to the larger of a, b, and c

int& max(int& x1, int& x2, int& x3)
{
    return (x1>x2)? ((x1>x3)?x1:x3) : ((x2>x3)?x2:x3);
}
```

在非定义的声明中为参数命名是可选的，并且常用于简化文档。相反，我们可以通过不为参数命名来指示该参数在函数定义中未被使用。例如：

```cpp
void search(table* t, const char* key, const char*)
{
    // no use of the third argument
}
```

通常，未命名参数源于代码简化或为扩展提前规划。在这两种情况下，保留该参数（尽管未使用）可确保调用者不受此更改影响。

除了函数之外，还有一些其他可以调用的东西；它们遵循为函数定义的大多数规则，例如参数传递规则（§12.2）：

-   构造函数（§3.2.2、§16.2.5）在技术上不是函数；特别地，它们不返回值，可以初始化基类和成员（§17.4），并且不能取它们的地址。
-   析构函数（§3.2.1.2、§17.2）不能被重载，也不能取它们的地址。
-   函数对象（§3.4.3、§19.2.2）不是函数（它们是对象），不能被重载，但它们的 operator() 是函数。
-   Lambda 表达式（§3.4.3、§11.4）基本上是定义函数对象的简写。

### 12.1.4 返回值

每个函数声明都包含函数返回类型的说明（构造函数和类型转换函数除外）。传统上，在 C 和 C++ 中，返回类型位于函数声明的最前面（在函数名之前）。然而，函数声明也可以使用将返回类型放在参数列表之后的语法来编写。例如，以下两个声明是等价的：

```cpp
string to_string(int a);        // prefix return type
auto to_string(int a) -> string; // suffix return type
```

也就是说，前缀 `auto` 表示返回类型放在参数列表之后。后缀返回类型前面有 `->`。

后缀返回类型的关键用途出现在返回类型依赖于参数的函数模板声明中。例如：

```cpp
template<class T, class U>
auto product(const vector<T>& x, const vector<U>& y) -> decltype(x*y);
```

然而，后缀返回语法可用于任何函数。函数的后缀返回语法与 lambda 表达式语法（§3.4.3、§11.4）之间存在明显的相似性；遗憾的是，这两种构造并不完全相同。

不返回值的函数具有 `void` 的“返回类型”。

必须从声明为 `void` 以外的函数中返回值（不过，`main` 是特殊的；参见 §2.2.1）。相反，不能从 `void` 函数中返回值。例如：

```cpp
int f1() { }                    // error: no value returned
void f2() { }                   // OK

int f3() { return 1; }          // OK
void f4() { return 1; }         // error: return value in void function

int f5() { return; }            // error: return value missing
void f6() { return; }           // OK
```

返回值由 `return` 语句指定。例如：

```cpp
int fac(int n)
{
    return (n>1) ? n*fac(n-1) : 1;
}
```

调用自身的函数被称为*递归的*。

函数中可以有一个以上的 `return` 语句：

```cpp
int fac2(int n)
{
    if (n > 1)
        return n*fac2(n-1);
    return 1;
}
```

与参数传递的语义一样，函数返回值语义与复制初始化的语义相同（§16.2.6）。`return` 语句会初始化一个返回类型的变量。会检查返回表达式的类型是否与返回类型匹配，并执行所有标准和用户定义的类型转换。例如：

```cpp
double f() { return 1; }        // 1 is implicitly converted to double f()
```

每次调用函数时，都会创建其参数和局部（自动）变量的新副本。函数返回后，存储空间会被重用，因此绝不应返回指向局部非 `static` 变量的指针。所指向位置的内容将不可预测地改变：

```cpp
int* fp()
{
    int local = 1;
    // ...
    return &local;  // bad
}
```

使用引用时也会发生类似的错误：

```cpp
int& fr()
{
    int local = 1;
    // ...
    return local;   // bad
}
```

幸运的是，编译器可以很容易地对返回局部变量的引用发出警告（大多数编译器都会这样做）。不存在 `void` 值。然而，`void` 函数的调用可以用作 `void` 函数的返回值。例如：

```cpp
void g(int& p);

void h(int& p)
{
    // ...
    return g(p);   // OK: equivalent to "g(p); return;"
}
```

在编写返回类型是模板参数的模板函数时，这种返回形式有助于避免特殊情况。

`return` 语句是退出函数的五种方式之一：

-   执行 `return` 语句。
-   函数“落到末尾”；也就是说，仅仅到达函数体的末尾。这只允许在未声明返回值的函数（即 `void` 函数）和 `main()` 中使用，在 `main()` 中落到末尾表示成功完成（§12.1.4）。
-   抛出未在本地捕获的异常（§13.5）。
-   由于在 `noexcept` 函数中抛出异常且未在本地捕获而终止（§13.5.1.1）。
-   直接或间接调用不返回的系统函数（例如 `exit()`；§15.4）。

不正常返回的函数（即不通过 `return` 或“落到末尾”）可以标记为 `[[noreturn]]`（§12.1.7）。

### 12.1.5 内联函数

函数可以定义为 `inline`。例如：

```cpp
inline int fac(int n)
{
    return (n<2) ? 1 : n * fac(n-1);
}
```

`inline` 说明符是对编译器的一个提示，它应尝试为 `fac()` 的调用内联生成代码，而不是只放置一次函数代码然后通过通常的函数调用机制进行调用。聪明的编译器可以为调用 `fac(6)` 生成常量 `720`。相互递归的内联函数、根据输入决定是否递归的内联函数等的可能性，使得无法保证内联函数的每次调用都实际被内联。编译器的聪明程度无法通过立法来规定，因此一个编译器可能生成 `720`，另一个生成 `6`（`fac(6)`），还有一个生成未内联的调用 `fac(6)`。如果你希望保证某个值在编译时计算，请将其声明为 `constexpr`，并确保其求值中使用的所有函数都是 `constexpr`（§12.1.6）。

为了在没有异常聪明的编译和链接设施的情况下使内联成为可能，内联函数的定义——而不仅仅是声明——必须在作用域内（§15.2）。`inline` 说明符不影响函数的语义。特别地，内联函数仍然具有唯一的地址，内联函数的 `static` 变量（§12.1.8）也是如此。

如果内联函数在多个翻译单元中定义（例如，通常是因为它在头文件中定义；§15.2.2），那么它在不同翻译单元中的定义必须相同（§15.2.3）。

### 12.1.6 `constexpr` 函数

一般来说，函数不能在编译时求值，因此不能在常量表达式中调用（§2.2.3、§10.4）。通过将函数指定为 `constexpr`，我们表示希望它在给定常量表达式作为参数时可用于常量表达式。例如：

```cpp
constexpr int fac(int n)
{
    return (n>1) ? n*fac(n-1) : 1;
}

constexpr int f9 = fac(9);        // must be evaluated at compile time
```

当 `constexpr` 用于函数定义时，它表示“在给定常量表达式作为参数时应可用于常量表达式。”当用于对象定义时，它表示“在编译时求值初始化器。”例如：

```cpp
void f(int n)
{
    int f5 = fac(5);              // may be evaluated at compile time
    int fn = fac(n);              // evaluated at run time (n is a variable)

    constexpr int f6 = fac(6);    // must be evaluated at compile time
    constexpr int fm = fac(n);    // error: can't guarantee compile-time evaluation (n is a variable)

    char a[fac(4)];               // OK: array bounds must be constants and fac() is constexpr
    char a2[fac(n)];              // error: array bounds must be constants and n is a variable

    // ...
}
```

为了在编译时求值，函数必须足够简单：`constexpr` 函数必须

