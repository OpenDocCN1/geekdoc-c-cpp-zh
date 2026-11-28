

但是请注意，lambda 不能是模板。您始终需要指定所有类型。

lambda 也可以返回某个值。如果没有明确定义返回类型，则从返回值推导。例如，以下 lambda 的返回类型是 int：

```
[] {
    return 42;
}
```

要指定返回类型，可以使用 C++ 也为普通函数提供的新语法（参见第 3.1.12 节，第 32 页）。例如，以下 lambda 返回 42.0：

```
[] () -> double {
    return 42;
}
```

在这种情况下，您必须在参数括号后指定返回类型，此时括号是必需的，以及字符 "->"。

在参数和返回说明或函数体之间，您还可以像对函数那样指定异常规范。但是，与函数一样，异常规范现已弃用（参见第 3.1.7 节，第 24 页）。

## 捕获（访问外部作用域）

在 lambda 引导符（lambda 开头的括号）中，您可以指定捕获，以访问未作为参数传递的外部作用域数据：

- [=] 表示外部作用域按值传递给 lambda。因此，您可以读取但在 lambda 定义处可读的所有数据上不可进行修改。
- [&] 表示外部作用域按引用传递给 lambda。因此，您可以写入在 lambda 定义时有效的所有数据，前提是您在那里拥有写入权限。

您还可以分别为 lambda 中可访问的每个对象指定按值或按引用访问。因此，您可以限制访问并混合不同类型的访问。例如，以下语句：

```
int x=0;
int y=42;
auto qqq = [x, &y] {
    std::cout << "x: " << x << std::endl;
    std::cout << "y: " << y << std::endl;
    +y; // OK
};
x = y = 77;
qqq();
qqq();
std::cout << "final y: " << y << std::endl;
```

产生以下输出：

```
x: 0
y: 77
x: 0
y: 78
final y: 79
```

因为 x 是按值复制的，所以不允许在 lambda 内修改它；在 lambda 内调用 ++x 无法编译。因为 y 是按引用传递的，您对其有写入权限并受任何值变化的影响；因此调用 lambda 两次会将赋值 77 递增。

而不是 [x, &y]，您也可以指定 [=, &y] 以按引用传递 y 并按值传递所有其他对象。

要混合按值传递和按引用传递，您可以将 lambda 声明为 mutable。在这种情况下，对象按值传递，但在 lambda 定义的函数对象内部，您对传递的值有写入权限。例如：

```
int id = 0;
auto f = [id] () mutable {
    std::cout << "id: " << id << std::endl;
    ++id; //OK
};
```

```
id = 42;
f();
f();
f();
std::cout << id << std::endl;
```

产生以下输出：

```
id: 0
id: 1
id: 2
42
```

您可以将 lambda 的行为视为以下函数对象（参见第 6.10 节，第 233 页）：

```
class {
private:
    int id; // copy of outside id
public:
    void operator() () {
        std::cout << "id: " << id << std::endl;
        ++id; //OK
    }
};
```

由于 mutable，operator () 被定义为非常量成员函数，这意味着可以对 id 进行写入访问。因此，使用 mutable 时，即使状态是按值传递的，lambda 也会变成有状态的。不使用 mutable（这是通常情况），operator () 变为常量成员函数，因此您只能对按值传递的对象具有读取访问权限。有关将 mutable 与 lambda 一起使用的另一个示例（也讨论了可能的问题），请参见第 10.3.2 节，第 501 页。

## Lambda 的类型

lambda 的类型是每个 lambda 表达式独有的匿名函数对象（或仿函数）。因此，要声明该类型的对象，您需要模板或 auto。如果您需要该类型，可以使用 decltype()（参见第 3.1.11 节，第 32 页），例如，将 lambda 作为哈希函数或排序标准传递给关联容器或无序容器时需要它。有关详细信息，请参见第 6.9 节，第 323 页，和第 7.9.7 节，第 379 页。

或者，您可以使用 C++ 标准库提供的 std::function<> 类模板，为函数式编程指定一般类型（参见第 5.4.4 节，第 133 页）。该类模板是指定返回 lambda 的函数的返回类型的唯一方法：

```
// lang/lambda1.cpp
#include<functional>
#include<iostream>

std::function<int(int,int)> returnLambda()
{
    return [] (int x, int y) {
        return x*y;
    };
}

int main()
{
    auto lf = returnLambda();
    std::cout << lf(6,7) << std::endl;
}
```

程序的输出是（当然）：

42

## 3.1.11 关键字 decltype

使用新的 decltype 关键字，您可以让编译器找出表达式的类型。这是经常请求的 typeof 功能的实现。但是，现有的 typeof 实现不一致且不完整，因此 C++11 引入了新关键字。例如：

```
std::map<std::string,float> coll;
decltype(coll)::value_type elem;
```

decltype 的一个应用是声明返回类型（见下文）。另一个是将其用于元编程（参见第 5.4.1 节，第 125 页）或传递 lambda 的类型（参见第 10.3.4 节，第 504 页）。

## 3.1.12 新函数声明语法

有时，函数的返回类型取决于用参数处理的表达式。但是，类似下面的写法

```
template <typename T1, typename T2>
decltype(x+y) add(T1 x, T2 y);
```

在 C++11 之前是不可能的，因为返回表达式使用了尚未引入或不在作用域中的对象：

但是使用 C++11，您可以在参数列表后面另行声明函数的返回类型：

```
template <typename T1, typename T2>
auto add(T1 x, T2 y) -> decltype(x+y);
```

这与 lambda 声明返回类型使用相同的语法（参见第 3.1.10 节，第 28 页）。

## 3.1.13 作用域枚举

C++11 允许定义作用域枚举——也称为强枚举或枚举类——这是 C++ 中枚举值（枚举常量）的更清晰实现。例如：

```
enum class Salutation : char { mr, ms, co, none };
```

重要的是在 enum 后面指定关键字 class。

作用域枚举具有以下优点：

- 不能隐式转换为和从 int 转换。
- 像 mr 这样的值不属于声明枚举的作用域。您必须使用 Salutation::mr。
- 您可以显式定义底层类型（这里是 char）并获得保证的大小（如果在此处跳过 ": char"，int 是默认值）。
- 枚举类型的前置声明是可能的，这消除了仅使用类型时为新的枚举值重新编译编译单元的需要。

请注意，使用类型特征 std::underlying_type，您可以求值枚举类型的底层类型（参见第 5.4.2 节，第 130 页）。

例如，标准异常的错误条件值是作用域枚举常量（参见第 4.3.2 节，第 45 页）。

## 3.1.14 新的基本数据类型

C++11 定义了以下新的基本数据类型：

- char16_t 和 char32_t（参见第 16.1.3 节，第 852 页）
- long long 和 unsigned long long
- std::nullptr_t（参见第 3.1.1 节，第 14 页）

## 3.2 旧的“新”语言特性

虽然 C++98 现在已有 10 多年的历史，但程序员仍可能对某些语言特性感到惊讶。本节介绍了其中一些特性。

### 非类型模板参数

除了类型参数外，还可以使用非类型参数。非类型参数被视为数字的一部分。例如，对于标准类 bitset<>（参见第 12.5 节，第 650 页），您可以将位数作为模板参数传递。以下语句定义两个位字段：一个具有 32 位，另一个具有 50 位：

```
bitset<32> flags32;    // bitset with 32 bits
bitset<50> flags50;    // bitset with 50 bits
```

这些 bitset 具有不同的类型，因为它们使用不同的模板参数。因此，除非提供相应的类型转换，否则无法对它们进行赋值或比较。

### 默认模板参数

类模板可以有默认参数。例如，以下声明允许用一个或两个模板参数声明 MyClass 类的对象：

```
template <typename T, typename container = vector<T>>
class MyClass;
```

如果只传递一个参数，则默认参数用作第二个参数：

```
MyClass<int> x1;    // equivalent to: MyClass<int, vector<int>>
```

请注意，默认模板参数可以定义为先前参数的形式。

