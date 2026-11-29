
```cpp
template<typename... Var>
void algo(int s, Var... v)
{
    auto helper = [&](s,...){ return s<*(h1(v...)*h2(v...)); };
    // ...
}
```

要小心，捕获很容易变得过于“聪明”。通常，捕获和参数传递之间可以二选一。在这种情况下，捕获通常输入最少，但最容易造成混淆。

### 11.4.3.1 Lambda 与生命周期

Lambda 的生命周期可能超过其调用者。如果我们将 Lambda 传递给另一个线程，或者被调用者把 Lambda 保存起来供以后使用，就会发生这种情况。例如：

```cpp
void setup(Menu& m)
{
    // ...
    Point p1, p2, p3;
    // compute positions of p1, p2, and p3
    m.add("draw triangle", [&]{ m.draw(p1, p2, p3); });    // probable disaster
    // ...
}
```

假设 **add()** 是一种向菜单添加（名称，动作）对的操作，并且 **draw()** 操作是合理的，那么我们就会留下一个定时炸弹：**setup()** 完成后，稍后——也许是几分钟后——用户按下 **绘制三角形** 按钮，而 Lambda 试图访问早已不存在的局部变量。在这种情况下，一个通过引用捕获并写入变量的 Lambda 会更糟糕。

如果 Lambda 可能比其调用者存活得更久，我们必须确保所有局部信息（如果有）都被复制到闭包对象中，并且值通过 **return** 机制（§12.1.4）或合适的参数返回。对于 **setup()** 示例，这很容易做到：

```cpp
m.add("draw triangle", [=]{ m.draw(p1, p2, p3); });
```

可以把捕获列表看作闭包对象的初始化列表，把 **[=]** 和 **[&]** 看作简写记法（§11.4.1）。

### 11.4.3.2 命名空间名称

我们不需要“捕获”命名空间变量（包括全局变量），因为它们始终可访问（只要它们在作用域内）。例如：

```cpp
template<typename U, typename V>
ostream& operator<<(ostream& os, const pair<U, V>& p)
{
    return os << "[" << p.first << "," << p.second << "]";
}
```

```cpp
void print_all(const map<string,int>& m, const string& label)
{
    cout << label << ":\n";
    for_each(m.begin(),m.end(),
             [](const pair<string,int>& p) { cout << p << '\n'; }
    );
    cout << "\n";
}
```

这里，我们不需要捕获 cout 或 pair 的输出运算符。

### 11.4.3.3 Lambda 与 this

如何从在成员函数中使用的 Lambda 访问类对象的成员？我们可以通过在捕获列表中加入 this，把类成员包含在可能被捕获的名称集合中。当我们要在成员函数的实现中使用 Lambda 时，就会这样做。例如，我们可能有一个用于构建请求并检索结果的类：

```cpp
class Request {
    function<map<string,string>(const map<string,string>&)> oper;    // operation
    map<string,string> values;                                      // arguments
    map<string,string> results;                                     // targets
public:
    Request(const string& s);                                       // parse and store request

    void execute()
    {
        [this]() { results=oper(values); };   // do oper to values yielding results
    }
};
```

成员总是按引用捕获。也就是说，[this] 意味着成员是通过 this 访问的，而不是被复制到 Lambda 中。遗憾的是，[this] 和 [=] 不兼容。这意味着不谨慎使用可能导致多线程程序中的竞态条件（§42.4.6）。

### 11.4.3.4 可变 Lambda

通常，我们不想修改函数对象（闭包）的状态，所以默认情况下不能修改。也就是说，生成的函数对象（§11.4.1）的 operator() 是一个 const 成员函数。在不太可能的情况下，如果我们想修改状态（而不是修改某个按引用捕获的变量的状态；§11.4.3），我们可以把 Lambda 声明为 mutable。例如：

```cpp
void algo(vector<int>& v)
{
    int count = v.size();
    std::generate(v.begin(),v.end(),
                  [count]() mutable { return --count; }
    );
}
```

--count 递减存储在闭包中的 v 大小的副本。

### 11.4.4 调用与返回

向 Lambda 传递参数的规则与函数的规则相同（§12.2），返回结果的规则也相同（§12.1.4）。事实上，除了捕获规则（§11.4.3）之外，大多数 Lambda 规则都借用了函数和类的规则。不过，有两个不规则之处需要注意：

- 1. 如果 Lambda 表达式不接受任何参数，可以省略参数列表。因此，最小的 Lambda 表达式是 `[]{}`。
- 2. Lambda 表达式的返回类型可以从其函数体推导出来。遗憾的是，函数并不支持这一点。

如果 Lambda 函数体没有 `return` 语句，则该 Lambda 的返回类型是 `void`。如果 Lambda 函数体只由一条 `return` 语句组成，则该 Lambda 的返回类型是 `return` 表达式的类型。如果两者都不是，我们就必须显式提供返回类型。例如：

```cpp
void g(double y)
{
    [&](int x) { return x+y; };          // return type is void
    auto z1 = [=](int x) { return x+y; }; // return type is double
    auto z2 = [=,y] { if (y) return 1; else return 2; }; // error: body too complicated
    auto z3 = [y]() { return 1 ? 2 : 3; };    // for return type deduction
    auto z4 = [=,y]()->int { if (y) return 1; else return 2; }; // OK: explicit return type
}
```

使用后缀返回类型记法时，我们不能省略参数列表。

### 11.4.5 Lambda 的类型

为了允许对 Lambda 表达式进行优化的版本，Lambda 表达式的类型未定义。不过，它被定义为 §11.4.1 中所示风格函数对象的类型。这种类型称为闭包类型，是 Lambda 独有的，因此没有两个 Lambda 具有相同的类型。如果两个 Lambda 具有相同的类型，模板实例化机制可能会陷入混乱。Lambda 是一种局部类类型，具有构造函数和 `const` 成员函数 `operator()()`。除了将 Lambda 用作参数外，我们还可以用它初始化声明为 `auto` 或 `std::function<R(AL)>` 的变量，其中 R 是 Lambda 的返回类型，AL 是其参数类型列表（§33.5.3）。

例如，我可能会尝试编写一个 Lambda 来反转 C 风格字符串中的字符：

```cpp
auto rev = [](char* b, char* e)
    { if (1<e-b) { swap(b,--e); rev(++b,e); } };    // error
```

然而，这是不可能的，因为在 `auto` 变量的类型被推导出来之前，我不能使用它。相反，我可以引入一个名称，然后使用它：

```cpp
void f(string& s1, string& s2)
{
    function<void(char* b, char* e)> rev =
        [&](char* b, char* e) { if (1<e-b) { swap(b,--e); rev(++b,e); } };

    rev(&s1[0],&s1[0]+s1.size());
    rev(&s2[0],&s2[0]+s2.size());
}
```

现在，rev 的类型在使用之前就已指定。
如果我们只是想给 Lambda 命名，而不是递归使用它，auto 可以简化事情：

```cpp
void g(vector<string>& vs1, vector<string>& vs2)
{
    auto rev = [](char* b, char* e) { while (b<e) swap(*b++, *--e); };

    rev(&vs1[0],&vs1[0]+vs1.size());
    rev(&vs2[0],&vs2[0]+vs2.size());
}
```

不捕获任何内容的 Lambda 可以赋给适当类型的函数指针。例如：

```cpp
double (*p1)(double) = [](double a) { return sqrt(a); };        // error: the lambda captures
double (*p2)(double) = [&](double a) { return sqrt(a); };       // error: argument types do not match
double (*p3)(int) = [](int a) { return sqrt(a); };
```

## 11.5 显式类型转换

有时，我们必须把一个类型的值转换为另一个类型的值。许多（可以说太多了）这样的转换会根据语言规则隐式完成（§2.2.2，§10.5）。例如：

```cpp
double d = 1234567890;    // integer to floating-point
int i = d;                // floating-point to integer
```

在其他情况下，我们必须显式进行。

出于逻辑和历史原因，C++ 提供了便利性和安全性各不相同的显式类型转换操作：

- 构造，使用 {} 记法，提供新值的类型安全构造（§11.5.1）
- 命名转换，提供各种程度的“糟糕”转换：
  - `const_cast` 用于获取对声明为 `const` 的事物的写访问权限（§7.5）
  - `static_cast` 用于逆转明确定义的隐式转换（§11.5.2）
  - `reinterpret_cast` 用于改变位模式的含义（§11.5.2）
  - `dynamic_cast` 用于动态检查的类层次结构导航（§22.2.1）
- C 风格强制转换，提供任意命名转换以及这些转换的一些组合（§11.5.3）
- 函数式记法，为 C 风格强制转换提供另一种记法（§11.5.4）

我按照我的偏好和使用安全性对这些转换进行了排序。

除了 {} 构造记法之外，我不能说我喜欢其中任何一种，但至少 `dynamic_cast` 是运行时检查的。对于两个标量数值类型之间的转换，我倾向于使用一个自制的显式转换函数 `narrow_cast`，在值可能被收窄的地方使用它：

