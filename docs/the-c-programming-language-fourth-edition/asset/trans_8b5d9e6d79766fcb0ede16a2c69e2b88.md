

-   命名空间作用域：如果一个名字定义在任何函数、lambda（§11.4）、类（第16章）、enum class（§8.4.1）或其他命名空间之外的某个命名空间中，则称其为命名空间成员名。其作用域从声明点延伸到其命名空间的末尾。命名空间名也可以从其他翻译单元（§15.2）中访问。

-   全局作用域：如果一个名字定义在任何函数、类（第16章）、enum class（§8.4.1）或命名空间（§14.3.1）之外，则称其为全局名。全局名的作用域从声明点延伸到其声明所在文件的末尾。全局名也可以从其他翻译单元（§15.2）中访问。从技术上讲，全局命名空间被认为是一个命名空间，因此全局名是命名空间成员名的一个例子。

-   语句作用域：如果一个名字定义在 for-、while-、if- 或 switch- 语句的 () 部分内，则称其处于语句作用域。其作用域从声明点延伸到该语句的末尾。语句作用域中的所有名字都是局部名。

-   函数作用域：标号（§9.6）从声明点起直到函数末尾都处于作用域内。

块中某个名字的声明可以隐藏外层块中的声明或全局名。

也就是说，在一个块内，一个名字可以被重新定义为指向另一个实体。退出该块后，该名字恢复其先前的含义。例如：

```cpp
int x;
// global x
void f()
{
    int x;
    // local x hides global x
    x = 1;
    // assign to local x
    {
        int x;
        // hides first local x
        x = 2;
        // assign to second local x
    }
    x = 3;
    // assign to first local x
}
int* p = &x; // take address of global x
```

## 第6章 类型与声明

编写大型程序时，名字隐藏是不可避免的。然而，人类读者很容易注意不到某个名字已被隐藏（也称为 _被遮蔽_）。由于这类错误相对罕见，它们可能非常难以发现。因此，应尽量减少名字隐藏。

为全局变量或大型函数中的局部变量使用 `i` 和 `x` 这样的名字是自找麻烦。

被隐藏的全局名可以使用作用域解析运算符 `::` 来引用。例如：`int x;`

```cpp
void f2()
{
    int x = 1; // hide global x
    ::x = 2; // assign to global x
    x = 2; // assign to local x
    // ...
}
```

没有办法使用被隐藏的局部名。

不是类成员的名字，其作用域从声明点开始，即在完整的声明符之后、初始化式之前。这意味着一个名字甚至可以用来指定它自己的初始值。例如：

```cpp
int x = 97;
```

```cpp
void f3()
{
    int x = x; // perverse: initialize x with its own (uninitialized) value
}
```

好的编译器会在变量尚未初始化就被使用时给出警告。

不使用 :: 运算符，也有可能在一个块中用同一个名字引用两个不同的对象。例如：

```cpp
int x = 11;
void f4()
// perverse: use of two different objects both called x in a single scope
{
    int y = x; // use global x: y = 11
    int x = 22;
    y = x; // use local x: y = 22
}
```

同样，最好避免这类微妙之处。

函数参数的名字被认为是在函数的最外层块中声明的。

例如：

```cpp
void f5(int x)
{
    int x; // error
}
```

### 6.3.4 作用域

这是一个错误，因为 x 在同一作用域中被定义了两次。

在 for 语句中引入的名字是该语句的局部名字（处于语句作用域）。这使我们可以在一个函数中反复使用惯用的名字作为循环变量。例如：

```cpp
void f(vector<string>& v, list<int>& lst)
{
    for (const auto& x : v) cout << x << '\n';
    for (auto x : lst) cout << x << '\n';
    for (int i = 0; i!=v.size(); ++i) cout << v[i] << '\n';
    for (auto i : {1, 2, 3, 4, 5, 6, 7}) cout << i << '\n';
}
```

其中不包含名字冲突。

声明不允许作为 if 语句某个分支上的唯一语句（§9.4.1）。

### 6.3.5 初始化

如果为对象指定了初始化式，该初始化式就决定对象的初始值。

初始化式可以使用四种语法风格之一：

```cpp
X a1 {v};
X a2 = {v};
X a3 = v;
X a4(v);
```

其中只有第一种可以在任何场合使用，我强烈推荐使用它。它比其他几种更清晰、更不容易出错。然而，第一种形式（用于 a1）是 C++11 中新引入的，所以你在旧代码中看到的是另外三种形式。使用 = 的两种形式是你在 C 中所使用的。旧习惯难以改掉，所以我有时（不一致地）在用简单值初始化简单变量时使用 =。例如：

```cpp
int x1 = 0;
char c1 = 'z';
```

然而，比这更复杂的情况最好使用 {} 来完成。使用 {} 的初始化，即列表初始化，不允许窄化（§iso.8.5.4）。也就是说：

-   整数不能转换为无法容纳其值的另一个整数。例如，char 到 int 是允许的，但 **int** 到 **char** 不行。

-   浮点值不能转换为无法容纳其值的另一个浮点类型。例如，float 到 double 是允许的，但 **double** 到 **float** 不行。

-   浮点值不能转换为整数类型。

-   整数值不能转换为浮点类型。

例如：

```cpp
void f(double val, int val2)
{
    int x2 = val; // if val==7.9, x2 becomes 7
    char c2 = val2; // if val2==1025, c2 becomes 1
}
```

```cpp
int x3 {val}; // error : possible truncation
char c3 {val2}; // error : possible narrowing
char c4 {24}; // OK: 24 can be represented exactly as a char
char c5 {264}; // error (assuming 8-bit chars): 264 cannot be represented as a char
int x4 {2.0}; // error : no double to int value conversion
// ...
}
```

关于内置类型的转换规则，参见 §10.5。

使用 {} 初始化并没有优势，而且在使用 auto 让类型由初始化式决定时有一个陷阱。这个陷阱是：如果初始化式是一个 {}-列表，我们可能并不希望对它进行类型推导（§6.3.6.2）。例如：

```cpp
auto z1 {99}; // z1 is an initializer_list<int>
```

```cpp
auto z2 = 99; // z2 is an int
```

所以使用 auto 时优先选择 =。

可以定义一个类，使得对象既可以用一列值来初始化，也可以在给定几个并非仅仅是要存储的值的参数时进行构造。经典的例子是整数 vector：

```cpp
vector<int> v1 {99}; // v1 is a vector of 1 element with the value 99
```

```cpp
vector<int> v2(99); // v2 is a vector of 99 elements each with the default value 0
```

我使用显式调用构造函数 (99) 来得到第二种含义。大多数类型并不提供这种令人困惑的选择——即使大多数 vector 也不提供；例如：

```cpp
vector<string> v1{"hello!"}; // v1 is a vector of 1 element with the value "hello!"
```

```cpp
vector<string> v2("hello!"); // error : no vector constructor takes a string literal
```

因此，除非有强有力的理由不这样做，否则优先选择 {} 初始化而非其他方式。

空的初始化式列表 {} 用于表示希望使用默认值。例如：`int x4 {};`

```cpp
double d4 {}; // d4 becomes 0.0
```

```cpp
char* p {}; // p becomes nullptr
```

```cpp
vector<int> v4{}; // v4 becomes the empty vector
```

```cpp
string s4 {}; // s4 becomes ""
```

大多数类型都有一个默认值。对于整型，默认值是零的适当表示。对于指针，默认值是 **nullptr**（§7.2.2）。对于用户定义类型，默认值（如果有）由该类型的构造函数决定（§17.3.3）。

对于用户定义类型，直接初始化（允许隐式转换）和复制初始化（不允许隐式转换）之间可能存在区别；参见 §16.2.6。

特定种类对象的初始化在适当的地方进行讨论：

-   指针：§7.2.2、§7.3.2、§7.4

-   引用：§7.7.1（左值）、§7.7.2（右值）

-   数组：§7.3.1、§7.3.2

