
cerr << '\n';
if (severity) exit(severity);
}

此后，它必须使用列表记法来调用。例如：

switch (argc) {
case 1:
error(0,{argv[0]});
break;
case 2:
error(0,{argv[0],argv[1]});
break;
default:
error(1,{argv[0],"with",to_string(argc-1),"arguments"});
}

# 第12章

# 324 函数

整型到字符串的转换函数 `to_string()` 由标准库提供（§36.3.5）。

如果我不必模仿 C 风格，我会通过将容器作为单一参数传递来进一步简化代码：

```cpp
void error(int severity, const vector<string>& err) // 几乎与之前相同
{
for (auto& s : err)
cerr << s << ' ';
cerr << '\n';
if (severity) exit(severity);
}
```

```cpp
vector<string> arguments(int argc, char* argv[]) // 打包参数
{
vector<string> res;
for (int i = 0; i!=argc; ++i)
res.push_back(argv[i]);
return res;
}
```

```cpp
int main(int argc, char* argv[])
{
auto args = arguments(argc,argv);
error((args.size()<2)?0:1,args);
// ...
}
```

辅助函数 `arguments()` 非常简单，`main()` 和 `error()` 也很简单。`main()` 和 `error()` 之间的接口更加通用，因为它现在传递了所有参数。这将允许后续对 `error()` 进行改进。使用 `vector<string>` 比使用任何数量的未指定参数都更不容易出错。

### 12.2.5 默认参数

一般函数需要的参数往往比处理简单情况所需的要多。特别是，构造对象的函数（§16.2.5）通常提供多种选项以增强灵活性。考虑 §3.2.1.1 中的 `complex` 类：

```cpp
class complex {
double re, im;
public:
complex(double r, double i) :re{r}, im{i} {}
// 从两个标量构造复数
complex(double r) :re{r}, im{0} {}
// 从一个标量构造复数
complex() :re{0}, im{0} {}
// 默认复数：{0,0}
// ...
};
```

`complex` 构造函数的作用相当简单，但从逻辑上讲，有三个函数（在此，是构造函数）执行本质上相同的任务，这有点奇怪。此外，对于许多类来说，构造函数所做的工作更多，且这种重复性很常见。我们可以通过将其中一个构造函数视为“真正的那个”并向前转发来应对这种重复性（§17.4.3）：

```cpp
complex(double r, double i) :re{r}, im{i} {}
// 从两个标量构造复数

complex(double r) :complex(r,0) {}
// 从一个标量构造复数

complex() :complex(0,0) {}
// 默认复数：{0,0}
```

假设我们想为 `complex` 添加一些调试、跟踪或收集统计信息的代码；现在我们只有一个地方可以这样做。然而，这可以进一步简化为：

```cpp
complex(double r =0, double i =0) :re{r}, im{i} {}
// 从两个标量构造复数
```

这清楚地表明，如果用户提供的参数少于所需的两个参数，则使用默认值。

具有单个构造函数加上一些简写记法的目的现在是明确的。

默认参数在函数声明时进行类型检查，在调用时求值。例如：

```cpp
class X {
public:
static int def_arg;
void f(int=def_arg);
// ...
};
int X::def_arg = 7;

void g(X& a)
{
a.f(); // 可能是 f(7)
a.def_arg = 9;
a.f(); // f(9)
}
```

可以改变值的默认参数最好避免使用，因为它们会引入微妙的上下文依赖性。

只能为尾随参数提供默认参数。例如：
```cpp
int f(int, int =0, char* =nullptr); // 正确
int g(int =0, int =0, char*); // 错误
int h(int =0, int, char* =nullptr); // 错误
```

请注意，`*` 和 `=` 之间的空格是重要的（`*=` 是赋值运算符；§10.3）：
```cpp
int nasty(char*=nullptr); // 语法错误
```

在同一作用域内的后续声明中，不能重复或更改默认参数。

例如：
```cpp
void f(int x = 7);
void f(int = 7);
// 错误：不能重复默认参数
void f(int = 8);
// 错误：不同的默认参数
```

# 326 函数

```cpp
void g()
{
    void f(int x = 9);
    // 正确：此声明隐藏了外部的声明
    // ...
}
```

在嵌套作用域中声明一个名称，使该名称隐藏外部作用域中同名的声明，这是容易出错的。

### 12.3 重载函数

通常，给不同的函数起不同的名字是个好主意，但当不同的函数在概念上对不同类型的对象执行相同的任务时，给它们起相同的名字可能更方便。对不同类型的操作使用相同的名称称为重载。该技术已经用于 C++ 中的基本操作。也就是说，加法只有一个名称，`+`，但它可用于添加整数和浮点类型的值以及这些类型的组合。这个想法很容易扩展到由程序员定义的函数。例如：

```cpp
void print(int);
// 打印一个 int
void print(const char*); // 打印一个 C 风格字符串
```

就编译器而言，同名的函数唯一的共同点就是该名称。 presumably，这些函数在某种意义上是相似的，但语言并不限制或协助程序员。因此，重载的函数名称主要是一种表示上的便利。

对于具有约定俗成的名称（如 `sqrt`、`print` 和 `open`）的函数，这种便利意义重大。

当名称具有语义重要性时，这种便利变得至关重要。例如，对于诸如 `+`、`*` 和 `<<` 之类的运算符，在构造函数（§16.2.5、§17.1）的情况下，以及在通用编程（§4.5、第32章）中。

模板提供了一种系统的方法来定义重载函数的集合（§23.5）。

#### 12.3.1 自动重载解析

当调用函数 *fct* 时，编译器必须确定要调用名为 *fct* 的哪个函数。这是通过将所有作用域中称为 *fct* 的函数的实际参数的类型与形参的类型进行比较来完成的。其想法是调用与参数最匹配的函数，如果没有函数是最匹配的，则给出编译时错误。例如：`void print(double);`

```cpp
void print(long);

void f()
{
print(1L); // print(long)
print(1.0); // print(double)
print(1); // 错误，歧义：是 print(long(1)) 还是 print(double(1))？
}
```

为了近似我们对合理的概念，按顺序尝试一系列标准：

- [1] 精确匹配；即，使用无转换或仅平凡转换的匹配（例如，数组名到指针，函数名到函数指针，以及 *T* 到 `const T`）
- [2] 使用提升进行匹配；即，整型提升（bool 到 int，char 到 int，short 到 int，以及它们的无符号对应物；§10.5.1）以及 float 到 double
- [3] 使用标准转换进行匹配（例如，int 到 double，double 到 int，double 到 long double，Derived* 到 Base*（§20.2），T* 到 void*（§7.2.1），int 到 unsigned int（§10.5））
- [4] 使用用户定义转换进行匹配（例如，double 到 complex<double>；§18.4）
- [5] 使用函数声明中的省略号 ... 进行匹配（§12.2.4）

如果在找到匹配的最高级别找到两个匹配项，则调用被视为歧义而拒绝。解析规则如此详尽，主要是为了考虑 C 和 C++ 中内置数值类型的详尽规则（§10.5）。例如：

```cpp
void print(int);
void print(const char*);
void print(double);
void print(long);
void print(char);
void h(char c, int i, short s, float f)
{
print(c); // 精确匹配：调用 print(char)
print(i); // 精确匹配：调用 print(int)
print(s); // 整型提升：调用 print(int)
print(f); // float 到 double 提升：print(double)
print('a'); // 精确匹配：调用 print(char)
print(49); // 精确匹配：调用 print(int)
print(0); // 精确匹配：调用 print(int)
print("a"); // 精确匹配：调用 print(const char*)
print(nullptr); // nullptr_t 到 const char* 提升：调用 print(const char*)
}
```

调用 `print(0)` 会调用 `print(int)`，因为 0 是 int。调用 `print('a')` 会调用 `print(char)`，因为 'a' 是 char（§6.2.3.2）。区分转换和提升的原因是，我们希望优先选择安全的提升（如 char 到 int），而不是不安全的转换（如 int 到 char）。另见 §12.3.5。

重载解析与所考虑函数的声明顺序无关。

函数模板通过对基于一组参数的特化结果应用重载解析规则来处理（§23.5.3）。对于使用 {} 列表的情况（初始化列表优先；§12.2.3、§17.3.4.1）以及右值引用模板参数（§23.5.2.1），有单独的重载规则。

