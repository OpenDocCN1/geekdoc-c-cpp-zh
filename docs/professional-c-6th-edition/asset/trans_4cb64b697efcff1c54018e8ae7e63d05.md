

const processor，最后对 processor 调用函数调用运算符。在这个示例中，如果使用 function 而不是 move_only_function 将无法工作，因为 BigDataProcessor 是移动-only 类型。

```cpp
class BigData {};

class BigDataProcessor
{
    public:
        explicit BigDataProcessor(unique_ptr<BigData> data)
            : m_data { move(data) } { }
        void operator()() const { println("Processing Big data..."); }
    private:
        unique_ptr<BigData> m_data;
};
```

```cpp
int main()
{
    auto data { make_unique<BigData>() };
    const move_only_function<void()> processor {
        BigDataProcessor { move(data) }
    };
    processor();
}
```

## Lambda 表达式

不得不创建一个函数或仿函数类，为其命名以避免与其他名称冲突，然后再使用这个名称，这对于一个本质上很简单的概念来说，是相当大的开销。在这些情况下，使用由 Lambda 表达式表示的匿名（无名）函数是一大便利。Lambda 表达式允许你内联编写匿名函数。它们的语法更简单，可以使你的代码更紧凑、更易读。Lambda 表达式很有用，可以定义内联传递给其他函数的小型回调，而不必在别处定义一个完整的函数对象，并在其重载的调用运算符中实现回调逻辑。这样，所有逻辑都保持在一个地方，更易于理解和维护。Lambda 表达式可以接受参数、返回值、可以是模板的，可以按值或按引用访问其封闭作用域中的变量，等等。这里有很多灵活性。让我们从逐步构建 Lambda 表达式的语法开始。

### 语法

让我们从一个简单的 Lambda 表达式开始。以下示例定义了一个仅将字符串写入控制台的 Lambda 表达式。Lambda 表达式以方括号 [] 开头，称为 Lambda 引导符，后跟花括号 {}，其中包含 Lambda 表达式的主体。Lambda 表达式被赋给 basicLambda 自动类型变量。第二行使用普通函数调用语法执行 Lambda 表达式。

```cpp
auto basicLambda { [] { println("Hello from Lambda"); } };
basicLambda();
```

输出如下：

Hello from Lambda

编译器会自动将任何 Lambda 表达式转换为一个函数对象，也称为 *lambda 闭包*，并赋予一个唯一的、由编译器生成的名称。对于前面的示例，Lambda 表达式被翻译为一个表现如下的函数对象。请注意，函数调用运算符是一个 `const` 成员函数，并具有 `auto` 返回类型，以便编译器根据成员函数的主体自动推导返回类型。

```cpp
class CompilerGeneratedName
{
    public:
    auto operator()() const { println("Hello from Lambda"); }
};
```

Lambda 闭包的编译器生成名称可能是类似 `__Lambda_172a` 这样奇怪的名称。你无法得知这个名称，但幸运的是，你不需要知道它的名称。

Lambda 表达式可以接受参数。参数在括号之间指定，多个参数用逗号分隔，与普通函数一样。以下是使用一个名为 `value` 的参数的示例：

```cpp
auto parametersLambda = [](int value){ println("The value is {}", value); };
parametersLambda(42);
```

如果 Lambda 表达式不接受任何参数，你可以指定空括号，也可以直接省略它们。

在这个 Lambda 表达式的编译器生成函数对象中，参数只是被翻译为重载函数调用运算符的参数：

```cpp
class CompilerGeneratedName
{
    public:
    auto operator()(int value) const { println("The value is {}", value); }
};
```

Lambda 表达式可以返回一个值。返回类型在箭头之后指定，称为 *后置返回类型*。以下示例定义了一个接受两个参数并返回它们之和的 Lambda 表达式：

```cpp
auto sumLambda = [](int a, int b) -> int { return a + b; };
int sum = sumLambda(11, 22);
```

可以省略返回类型，在这种情况下，编译器根据与函数返回类型推导相同的规则（参见第 1 章）推导 Lambda 表达式的返回类型。在前面的示例中，返回类型可以如下省略：

```cpp
auto sumLambda = [](int a, int b){ return a + b; };
int sum = sumLambda(11, 22);
```

这个 Lambda 表达式的闭包表现如下：

```cpp
class CompilerGeneratedName
{
    public:
    auto operator()(int a, int b) const { return a + b; }
};
```

返回类型推导会剥离任何引用和 const 限定符。例如，假设你有以下 Person 类：

```cpp
class Person
{
public:
    explicit Person(std::string name) : m_name { std::move(name) } {}
    const std::string& getName() const { return m_name; }
private:
    std::string m_name;
};
```

以下代码片段中 name1 的类型被推导为 string；因此，即使 getName() 返回 const string&，也会制作人名的副本。有关 decltype(auto) 的讨论，请参见第 12 章。

```cpp
Person p { "John Doe" };
decltype(auto) name1 { [] (const Person& person) { return person.getName(); } (p) };
```

你可以将后置返回类型与 decltype(auto) 结合使用，使推导的类型与 getName() 的返回类型匹配，即 const string&：

```cpp
decltype(auto) name2 { [] (const Person& person) -> decltype(auto) {
    return person.getName(); } (p) };
```

本节到目前为止的 Lambda 表达式被称为无状态，因为它们不从封闭作用域捕获任何内容。Lambda 表达式可以通过捕获其封闭作用域中的变量来变成有状态。例如，以下 Lambda 表达式捕获变量 data，以便在其主体中使用：

```cpp
double data { 1.23 };
auto capturingLambda { [data] { println("Data = {}", data); } };
```

方括号部分充当捕获块。捕获变量意味着该变量在 Lambda 表达式的主体中可用。指定空捕获块，[]，表示不捕获封闭作用域中的任何变量。当你在捕获块中只写变量名（如前面的示例所示）时，则是按值捕获该变量。

被捕获的变量成为 Lambda 闭包的数据成员。按值捕获的变量会被复制到仿函数的数据成员中。这些数据成员具有与被捕获变量相同的 const 属性。在前面的 capturingLambda 示例中，仿函数得到一个名为 data 的非 const 数据成员，因为被捕获的变量 data 是非 const 的。编译器生成的仿函数表现如下：

```cpp
class CompilerGeneratedName
{
public:
    CompilerGeneratedName(const double& d) : data { d } {}
    auto operator()() const { println("Data = {}", data); }
private:
    double data;
};
```

在以下示例中，仿函数得到一个名为 data 的 const 数据成员，因为被捕获的变量是 const 的：

```cpp
const double data { 1.23 };
auto capturingLambda { [data] { println("Data = {}", data); } };
```

如前所述，Lambda 闭包有一个默认标记为 const 的重载函数调用运算符。这意味着，即使你在 Lambda 表达式中按值捕获一个非 const 变量，Lambda 表达式也无法修改此副本。你可以通过将 Lambda 表达式指定为 mutable 来将函数调用运算符标记为非 const，如下所示：

```cpp
double data { 1.23 };
auto capturingLambda {
    [data] () mutable { data *= 2; println("Data = {}", data); } };
```

在这个示例中，非 const 变量 data 按值捕获；因此，仿函数得到一个 data 的副本作为非 const 数据成员。由于 mutable 关键字，函数调用运算符被标记为非 const，因此 Lambda 表达式的主体可以修改其 data 的副本。

你可以在变量名前加上 & 来按引用捕获它。以下示例按引用捕获变量 data，以便 Lambda 表达式可以直接更改封闭作用域中的 data：

```cpp
double data { 1.23 };
auto capturingLambda { [&data] { data *= 2; } };
```

使用这个 Lambda 表达式，编译器生成的仿函数包含一个名为 data 的数据成员，类型为 double 的引用。当你按引用捕获变量时，必须确保在执行 Lambda 表达式时引用仍然有效。

有两种方法可以捕获封闭作用域中的所有变量，称为捕获默认值：

- [=] 按值捕获所有变量。
- [&] 按引用捕获所有变量。

> 注意 使用捕获默认值时，只有 Lambda 表达式主体中实际使用的变量才会被捕获，要么按值 (=) 捕获，要么按引用 (&) 捕获。未使用的变量不会被捕获。

还可以通过指定带有可选捕获默认值的捕获列表，有选择地决定捕获哪些变量以及如何捕获。带有 & 前缀的变量按引用捕获。没有前缀的变量按值捕获。如果存在，捕获默认值必须是捕获列表中的第一个元素，并且必须是 & 或 =。以下是一些捕获块示例：

- [&x] 仅按引用捕获 x，不捕获其他内容。
- [x] 仅按值捕获 x，不捕获其他内容。
- [=, &x, &y] 默认按值捕获，但变量 x 和 y 除外，它们按引用捕获。

