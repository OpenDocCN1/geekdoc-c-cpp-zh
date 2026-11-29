

更糟的是，前置条件测试（或不变式测试）很容易分散到其他代码中，因此更难发现，也更容易出错。我们想要的是一种可识别的机制来检查断言。下面给出一种（可能略显过度精细的）机制，用于表达各种断言以及对失败的各种响应。首先，我定义一些机制，用于决定何时测试以及断言失败时该做什么：

```cpp
namespace Assert {
enum class Mode { throw_, terminate_, ignore_ };
constexpr Mode current_mode = CURRENT_MODE;
constexpr int current_level = CURRENT_LEVEL;
constexpr int default_level = 1;
constexpr bool level(int n)
{ return n<=current_level; }
struct Error : runtime_error {
Error(const string& p) :runtime_error(p) {}
};
// ...
}
```

其思想是，只要断言的“级别”低于或等于 current_level，就进行测试。如果断言失败，则使用 current_mode 在三种备选方案中进行选择。current_level 和 current_mode 是常量，因为除非我们已经决定要这样做，否则不为断言生成任何代码。

可以设想 CURRENT_MODE 和 CURRENT_LEVEL 在程序的构建环境中设置，可能作为编译器选项。

程序员将使用 Assert::dynamic() 来做出断言：

```cpp
namespace Assert {
// ...
string compose(const char* file, int line, const string& message)
// compose message including file name and line number
{
    ostringstream os ("");
    os << file << "," << line << "): " << message; return os.str();
}
}
```

## 362 异常处理

### 第 13 章

```cpp
template<bool condition =level(default_level), class Except = Error>
void dynamic(bool assertion, const string& message ="Assert::dynamic failed")
{
    if (assertion)
    return;

    if (current_mode == Assert_mode::throw_)
    throw Except{message};
    if (current_mode == Assert_mode::terminate_)
    std::terminate();
}
```

```cpp
template<>
void dynamic<false, Error>(bool, const string&)
// do nothing
{
}
```

```cpp
void dynamic(bool b, const string& s)
// default action
{
dynamic<true, Error>(b,s);
}
```

```cpp
void dynamic(bool b)
// default message
{
dynamic<true, Error>(b);
}
}
```

我选择 Assert::dynamic 这个名字（意为“在运行时求值”），以与 static_assert（意为“在编译时求值”）形成对比；§2.4.3.3）。

还可以使用进一步的实现技巧来尽量减少生成的代码量。

或者，如果需要更大的灵活性，我们可以在运行时进行更多测试。这个 Assert 不是标准的一部分，这里主要用它来说明问题和实现技术。我怀疑对断言机制的需求差异太大，单一机制无法到处适用。

我们可以这样使用 Assert::dynamic：

```cpp
void f(int n)
// n should be in [1:max]
{
Assert::dynamic<Asser t::level(2),Asser t::Error>(
(n<=0 || max<n), Assert::compose(__FILE__,__LINE__,"rang e
problem");
// ...
}
```

__FILE__ 和 __LINE__ 是在源代码中出现的位置展开的宏（§12.6.2）。我不能通过把它们放在 Assert 的实现中（它们本应属于那里）来对用户隐藏它们。

Assert::Error 是默认异常，因此我们不必显式提及它。同样，如果我们愿意使用默认断言级别，就不必显式提及级别：

### 第 13.4 节

### 强制不变式

```cpp
void f(int n)
// n should be in [1:max)
{
Assert::dynamic((n<=0 ||
max<n),Assert::compose(__FILE__,__LINE__,"range problem");
// ...
}
```

我不建议过分纠结于表达断言所需的文本量，但通过使用命名空间指令（§14.2.3）和默认消息，我们可以将其减到最少：

```cpp
void f(int n)
// n should be in [1:max]
{
dynamic(n<=0||max<n);
// ...
}
```

可以通过构建选项（例如控制条件编译）和/或程序代码中的选项来控制所执行的测试以及对测试的响应。这样，你可以拥有一个进行大量测试并进入调试器的系统调试版本，以及一个几乎不进行任何测试的生产版本。

我个人倾向于在程序的最终（发布）版本中至少保留一些测试。例如，对于 Assert，显而易见的约定是标记为零级的断言将始终被检查。对于持续开发和维护的大型程序，我们永远找不到最后一个 bug。此外，即使其他一切都能完美运行，保留一些“健全性检查”来处理硬件故障也可能是明智的。

只有最终完整系统的构建者才能决定失败是否可接受。

库或可重用组件的编写者通常没有无条件终止的余地。我将其理解为，对于通用库代码，报告错误——最好通过抛出异常——是必不可少的。

像往常一样，析构函数不应抛出异常，因此不要在析构函数中使用会抛出异常的 Assert()。

### 13.5 抛出和捕获异常

本节从语言技术角度介绍异常。

#### 13.5.1 抛出异常

我们可以抛出任何可复制或可移动的类型的异常。例如：

```cpp
class No_copy {
No_copy(const No_copy&) = delete;
// prohibit copying (§17.6.4)
};

class My_error {
// ...
};
```

364 异常处理

第 13 章

```cpp
void f(int n)
{
switch (n) {
case 0:
throw My_error{};
// OK
case 1:
throw No_copy{};
// error : can't copy a No_copy
case 2:
throw My_error;
// error : My_error is a type, rather than an object
}
}
```

捕获的异常对象（§13.5.2）原则上是被抛出对象的一个副本（尽管允许优化器尽量减少复制）；也就是说，throw x; 会用 x 初始化一个 x 类型的临时变量。这个临时变量在捕获之前可能还会被复制几次：异常从被调用函数传回调用函数，直到找到合适的处理程序。异常的类型用于在某个 try 块的 catch 子句中选择处理程序。异常对象中的数据——如果有的话——通常用于生成错误消息或帮助恢复。将异常从抛出点“沿栈向上”传递给处理程序的过程称为栈展开。在每个退出的作用域中，都会调用析构函数，以便每个完全构造的对象都被正确销毁。例如：

```cpp
void f()
{
string name {"Byron"};
try {
string s = "in";
g0();
}
catch (My_error) {
// ...
}
}
void g0()
{
string s = "excess";
{
string s = "or";
h0();
}
}
void h0()
{
string s = "not";
throw My_error{};
string s2 = "at all";
}
```

在 h() 中抛出后，所有已构造的字符串都会按构造的逆序被销毁："not" , "or" , "excess" , "in" , 但不包括控制线程从未到达的 "at all" , 也不包括未受影响的 "Byron" 。

### 第 13.5.1 节

### 抛出异常

由于异常在被捕获之前可能被复制多次，我们通常不会在其中放入大量数据。包含几个单词的异常非常常见。异常传播的语义就是初始化的语义，因此具有移动语义的类型（例如字符串）的对象抛出时并不昂贵。一些最常见的异常不携带任何信息；类型名称足以报告错误。例如：

```cpp
struct Some_error {};

void fct()
{
    // ...
    if (something_wrong)
        throw Some_error{};
}
```

标准库中有一个小型的异常类型层次结构（§13.5.2），可以直接使用，也可以用作基类。例如：

```cpp
struct My_error2 : std::runtime_error {
	const char* what() const noexcept { return "My_error2"; }
};
```

标准库异常类（例如 runtime_error 和 out_of_range）接受一个字符串参数作为构造函数参数，并有一个虚函数 what()，它会原样返回该字符串。

例如：

```cpp
void g(int n)
// throw some exception
{
	if (n)
		throw std::runtime_error{"I give up!"};
	else
		throw My_error2{};
}

void f(int n)
// see what exception g() throws
{
	try {
		void g(n);
```

