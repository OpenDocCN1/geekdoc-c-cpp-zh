

模板实参对应模板参数在模板中出现的任何位置。对于模板类，编译器实例化模板时，模板实参必须是显式的。对于模板函数，通常可以省略模板实参，编译器通过检查函数的参数列表来推导模板实参。

几乎所有 C++ 运算符都可以被重载。实现这一目标的方法是定义一个名为“operator”的函数，后跟要重载的符号。当该符号用于两个已重载该符号的类的实例之间时，就会调用运算符函数。

异常是一种需要特殊处理的不寻常事件。异常处理的主要目的是允许程序的一部分在无法在本地处理错误时，向程序的另一部分报告错误。C++ 通过 throw 和 try-catch 语句支持异常处理。检测到错误的一段代码使用 throw 语句抛出异常，该异常是某种数据类型（通常是类）的对象。随后，抛出的异常会被包含具有匹配异常类型参数的 catch 子句（异常处理程序）的封闭 try-catch 语句捕获。如果未找到匹配的异常处理程序，封闭函数会立即返回，并将异常传递给其调用函数。此过程沿调用链向上继续，直到找到匹配的异常处理程序或控制到达 main 函数。如果 main 未捕获异常，则程序会随错误消息终止。

## 快速检查答案

- 16.1.1 泛型 ADT。

```cpp
16.1.2 template<class SomeType>
class OrdPair
{
public:
    SomeType First() const;
    SomeType Second() const;
    void Print() const;
    OrdPair( SomeType m, SomeType n );
private:
    SomeType first;
    SomeType second;
};
```

```cpp
16.1.3 OrdPair<int> pair1(5, 6);
OrdPair<float> pair2(2.95, 6.34);
OrdPair<char> pair3('*', '*');
pair1.Print();
pair2.Print();
pair3.Print();
```

```cpp
16.1.4 template<class SomeType>
OrdPair<SomeType>::OrdPair( SomeType m, SomeType n )
// Constructor
{
    first = m;
    second = n;
}
```

```cpp
template<class SomeType>
SomeType OrdPair<SomeType>::First() const
{
    return first;
}
```

```cpp
template<class SomeType>
SomeType OrdPair<SomeType>::Second() const
{
    return second;
}
```

```cpp
template<class SomeType>
void OrdPair<SomeType>::Print() const
{
    cout << '(' << first << ", " << second << ')' << endl;
}
```

- 16.1.5 已定义操作但所操作项目的数据类型未定义的类型。
- 16.1.6 一种 C++ 语言结构，允许编译器通过使用参数化数据类型生成类的多个版本。
- 16.1.7 一旦 List ADT 针对特定项目类型 X（例如 int）编译完成，客户端程序只能使用该类型 X 的列表。客户端程序不能更改项目类型 X。
- 16.1.8 模板类的特化。
- 16.1.9 引用参数被指定为常量。

```cpp
16.2.1 template<class SimpleType>
SimpleType Thrice( SimpleType val )
{
    return 3*val;
}
```

```cpp
16.2.2 cout << Thrice(75) << ' ' << Thrice(64.35);
or
cout << Thrice<int>(75) << ' ' << Thrice<float>(64.35);
```

- 16.2.3 已定义操作或步骤但所操作项目的数据类型未定义的算法。
- 16.2.4 为不同函数使用相同的名称，并通过参数列表将它们区分开来。
- 16.2.5 它允许对不同参数类型执行相同操作的函数使用相同的名称。
- 16.2.6 可以通过使用函数模板来改进函数重载。

- 16.3.1 bool operator<<(some class) (...)
- 16.3.2 它可以导致为特定上下文（例如矩阵乘法）以自然且紧凑的语法指定的算法。
- 16.3.3 过度使用运算符重载可能导致令人困惑的代码，表面上表达式似乎在操作内置类型，但实际上是在操作用户定义的类型。
- 16.4.1 一种不寻常且通常不可预测的、需要特殊处理的事件。

- 16.4.2 a. class BadData {}; // Don't forget the semicolon

```cpp
b. void GetAge( int& age )
{
    cout << "Enter your age: ";
    cin >> age;
    if (age < 0)
        throw BadData();
}
```

```cpp
16.4.3 try
{
    GetAge(age);
}
catch ( BadData )
{
    cout << "Age must not be negative." << endl;
    throw;
}
```

- 16.4.4 当参数不可预测时。
- 16.4.5 异常处理程序是在发生特定异常时执行的一段程序代码。
- 16.4.6 throw 语句。
- 16.4.7 形式参数是抛出的异常的确切类型，用于确定执行哪个异常处理程序。

## 考试准备练习

- 1. 在 C++ 中，两个（非模板）函数可以具有相同的名称。正确或错误？
- 2. 在 C++ 中，两个（非模板）类可以具有相同的名称。正确或错误？
- 3. 以下是函数模板、模板函数，还是都不是？

```cpp
template<class T>
OneLess(T var)
{
    return var-1;
}
```

- 4. 在语句

```cpp
Group<char> oneGroup;
```

  中：
  - a. Group<char> 是类模板、模板类，还是都不是？
  - b. oneGroup 是类模板、模板类，还是都不是？

- 5. 定义以下术语：

  - a. 实例化（一个模板）
  - b. 特化（一个模板）
  - c. 模板参数
  - d. 用户定义的特化（一个模板）
  - e. 模板实参

- 6. 考虑此函数调用：

  `DoThis<float>(3.85)`

  - a. 哪个项目是模板实参？
  - b. 哪个项目是函数实参？
  - c. 该调用可以写成 `DoThis(3.85)` 吗？

- 7. 如果认为某个操作可能抛出异常，应该使用哪个 C++ 控制结构？
- 8. 哪个 C++ 语句引发异常？
- 9. try-catch 语句的哪个部分必须使用形式参数编写？
- 10. 将以下语句标记为正确或错误。如果语句为错误，请解释原因。

  - a. 每个 try-catch 语句只能有一个 catch 子句。
  - b. catch 子句是一个异常处理程序。
  - c. throw 语句必须位于 try 子句内。

- 11. 在第 16.4 节的 WriteToFile 函数中：

  - a. 如果删除了异常处理程序中的 throw 语句，会发生什么？
  - b. 如果将 throw 改为 return，会发生什么？

- 12. 考虑第 16.4 节末尾的除以零程序。应如何修改 main 函数，以便在发现分母为 0 时程序终止？
- 13. 如果调用一个会抛出异常的函数，而不将调用放在 try 子句中，会发生什么？
- 14. 如果在异常处理程序中编写以下语句，它会做什么？

  throw;

- 15. 如果 try 子句正在调用 new，并且我们想检查自由存储区是否已耗尽，则应将哪种异常类型写为 catch 子句的参数？
- 16. 以下函数称为什么？

```cpp
bool operator==(Name otherName)
{ .. }
```

## 编程热身练习

- 1. 编写一个函数模板，用于一个 void 函数，该函数对传递给其参数的值进行平方并输出。参数的类型是模板类型。
- 2. 编写语句，为类型 `int`、`long` 和 `float` 的值调用练习 1 中的函数。
- 3. 编写练习 1 中函数的用户特化版本，该版本接受一个字符串参数，并通过打印两次且中间无空格来对其进行“平方”。
- 4. 我们希望有一个返回值的函数，返回其传入参数的两倍值。

  - a. 使用函数重载，为这样的函数编写两个 C++ 函数定义：一个带有 `int` 参数，一个带有 `float` 参数。
  - b. 编写调用代码，对这两个函数进行调用。

- 5. 编写一个函数模板，用于返回一维数组中所有元素之和的函数。数组元素可以是任何简单数值类型，该函数有两个参数：数组的基地址和数组中的元素个数。
- 6. 编写一个函数模板，用于一个名为 `GetData` 的 void 函数，该函数通过参数列表接收一个字符串，使用该字符串提示用户输入，从键盘读取一个值，并通过参数列表将该值（作为引用参数）返回。输入值的数据类型可以是定义了 `>>` 运算符的任何类型。
- 7. 假设你有以下枚举类型：

```cpp
enum AutoType {SEDAN, COUPE, OTHER};
```

  编写 `GetData` 模板（参见练习 6）的用户定义特化版本，以适应 `AutoType` 类型。对于输入，用户应输入字符 `s` 表示轿车，`c` 表示双门轿跑车，否则输入 `o`（或任何其他字符）。

- 8. 考虑第 16.1 节的 `GList` 类模板。

  - a. 编写客户端代码，实例化模板两次，创建一个 `int` 列表和一个 `float` 列表。
  - b. 假设在客户端代码的某个时刻，`int` 列表已

