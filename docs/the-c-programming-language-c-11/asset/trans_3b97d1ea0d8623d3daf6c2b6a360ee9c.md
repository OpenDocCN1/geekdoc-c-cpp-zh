

## 6.3.4 作用域

声明将名称引入作用域；也就是说，名称只能在程序文本的特定部分使用。

- 局部作用域：在函数（第 12 章）或 lambda（§11.4）中声明的名称称为局部名称。其作用域从声明点延伸至声明所在块的末尾。块是由一对 {} 分隔的代码段。函数和 lambda 的参数名称在其函数或 lambda 的最外层块中被视为局部名称。

- 类作用域：如果名称在类外的任何函数、类（第 16 章）、枚举类（§8.4.1）或其他命名空间之外定义，则称为成员名称（或类成员名称）。其作用域从类声明的开头 {} 延伸至类声明的末尾。

- 命名空间作用域：如果名称在命名空间（§14.3.1）外的任何函数、lambda（§11.4）、类（第 16 章）、枚举类（§8.4.1）或其他命名空间之外定义，则称为命名空间成员名称。其作用域从声明点延伸至其命名空间的末尾。命名空间名称也可从其他翻译单元（§15.2）访问。

- 全局作用域：如果名称在任何函数、类（第 16 章）、枚举类（§8.4.1）或命名空间（§14.3.1）之外定义，则称为全局名称。全局名称的作用域从声明点延伸至其声明所在文件的末尾。全局名称也可从其他翻译单元（§15.2）访问。从技术上讲，全局命名空间被视为一个命名空间，因此全局名称是命名空间成员名称的一个示例。

- 语句作用域：如果名称在 for、while、if 或 switch 语句的 () 部分内定义，则该名称处于语句作用域中。其作用域从声明点延伸至其语句的末尾。语句作用域中的所有名称都是局部名称。

- 函数作用域：标签（§9.6）从其声明点起直到函数末尾均在作用域内。

在块中对名称的声明可以隐藏封闭块中的声明或全局名称。也就是说，名称可以在块内重新定义以引用不同的实体。退出块后，名称恢复其先前的含义。例如：

```cpp
int x;                    // global x

void f()
{
    int x;                // local x hides global x
    x = 1;                // assign to local x
    {
        int x;            // hides first local x
        x = 2;            // assign to second local x
    }
    x = 3;                // assign to first local x
}

int* p = &x;              // take address of global x
```

在编写大型程序时，隐藏名称是不可避免的。然而，人类读者很容易忽略名称已被隐藏（也称为 _遮蔽_）。由于此类错误相对罕见，因此可能非常难以发现。因此，应尽量减少名称隐藏。将 `i` 和 `x` 这样的名称用于全局变量或大型函数中的局部变量，就是在自找麻烦。

隐藏的全局名称可以使用作用域解析运算符 `::` 来引用。例如：

```cpp
int x;

void f2()
{
    int x = 1; // hide global x
    ::x = 2; // assign to global x
    x = 2; // assign to local x
    // ...
}
```

无法使用隐藏的局部名称。

非类成员名称的作用域从其声明点开始，即在完整的声明符之后、初始化器之前。这意味着名称甚至可以用于指定其自身的初始值。例如：

```cpp
int x = 97;

void f3()
{
    int x = x; // perverse: initialize x with its own (uninitialized) value
}
```

如果变量在初始化之前被使用，好的编译器会发出警告。

可以在不使用 `::` 运算符的情况下，在块中使用单个名称引用两个不同的对象。例如：

```cpp
int x = 11;

void f4() // perverse: use of two different objects both called x in a single scope
{
    int y = x; // use global x: y = 11
    int x = 22;
    y = x; // use local x: y = 22
}
```

同样，此类微妙之处最好避免。

函数参数的名称被视为在函数的最外层块中声明。

例如：

```cpp
void f5(int x)
{
    int x; // error
}
```

这是一个错误，因为 x 在同一作用域中被定义了两次。

在 for 语句中引入的名称局限于该语句（在语句作用域中）。这使我们可以在函数中反复使用常规名称作为循环变量。例如：

```cpp
void f(vector<string>& v, list<int>& lst)
{
    for (const auto& x : v) cout << x << '\n';
    for (auto x : lst) cout << x << '\n';
    for (int i = 0; i != v.size(); ++i) cout << v[i] << '\n';
    for (auto i : {1, 2, 3, 4, 5, 6, 7}) cout << i << '\n';
}
```

这不包含名称冲突。

if 语句（§9.4.1）的分支上不允许仅将声明作为唯一语句。

## 6.3.5 初始化

如果为对象指定了初始化器，则该初始化器决定对象的初始值。初始化器可以使用四种语法样式之一：

```cpp
X a1 {v};
X a2 = {v};
X a3 = v;
X a4(v);
```

其中，只有第一种可以在每种上下文中使用，我强烈推荐其使用。它比替代方案更清晰且不易出错。然而，第一种形式（用于 a1）是 C++11 中的新特性，因此其他三种形式是你在旧代码中看到的形式。两种使用 = 的形式是你在 C 中使用的形式。旧习惯难以改变，因此我有时（不一致地）在用简单值初始化简单变量时使用 =。例如：

```cpp
int x1 = 0;
char c1 = 'x';
```

然而，比这复杂得多的任何事情最好使用 {} 进行处理。使用 {} 的初始化，即列表初始化，不允许窄化（§8.5.4）。具体来说：

- 整数不能转换为无法容纳其值的另一个整数。例如，char 到 int 是允许的，但 int 到 char 不允许。
- 浮点值不能转换为无法容纳其值的另一个浮点类型。例如，float 到 double 是允许的，但 double 到 float 不允许。
- 浮点值不能转换为整数类型。
- 整数值不能转换为浮点类型。

例如：

```cpp
void f(double val, int val2)
{
    int x2 = val; // if val==7.9, x2 becomes 7
    char c2 = val2; // if val2==1025, c2 becomes 1
}
```

```cpp
int x3 {val};                // error: possible truncation
double c3 {val2};           // error: possible narrowing

char c4 {24};               // OK: 24 can be represented exactly as a char
char c5 {264};              // error (assuming 8-bit chars): 264 cannot be represented as a char

int x4 {2.0};               // error: no double to int value conversion
```

有关内置类型的转换规则，请参见 §10.5。

使用 auto 根据初始化器确定类型时，使用 {} 初始化没有优势，且存在一个陷阱。陷阱在于，如果初始化器是 {} 列表，我们可能不希望推导其类型（§6.3.6.2）。例如：

```cpp
auto z1 {99};               // z1 is an initializer_list<int>
auto z2 = 99;                // z2 is an int
```

因此，使用 auto 时优先使用 =。

可以定义一个类，使对象可以通过值列表进行初始化，或者通过一对不是简单存储值的参数进行构造。经典示例是整数向量：

```cpp
vector<int> v1 {99};        // v1 is a vector of 1 element with the value 99
vector<int> v2{99};         // v2 is a vector of 99 elements each with the default value 0
```

我使用显式调用构造函数 {99} 来获得第二种含义。大多数类型不提供如此令人困惑的替代方案——即使大多数向量也不提供；例如：

```cpp
vector<string> v1{"hello"}; // v1 is a vector of 1 element with the value "hello"
vector<string> v2{"hello"}; // error: no vector constructor takes a string literal
```

因此，除非有充分理由不这样做，否则优先使用 {} 初始化而非替代方案。

空初始化列表 {} 用于指示需要默认值。例如：

```cpp
int x4 {};                  // x4 becomes 0
double d4 {};               // d4 becomes 0.0
char* p {};                 // p becomes nullptr
vector<int> v4{};           // v4 becomes the empty vector
string s4 {};              // s4 becomes ""
```

大多数类型都有默认值。对于整数类型，默认值是零的合适表示。对于指针，默认值是 nullptr（§7.2.2）。对于用户定义类型，默认值（如果有）由类型的构造函数（§17.3.3）确定。

对于用户定义类型，直接初始化（允许隐式转换）和复制初始化（不允许隐式转换）之间可能存在区别；参见 §16.2.6。
特定类型对象的初始化在适当位置讨论：
- 指针：§7.2.2, §7.3.2, §7.4
- 引用：§7.7.1（左值），§7.7.2（右值）

