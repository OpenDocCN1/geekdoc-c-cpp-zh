

## Tip

清单 12.12 还演示了 g++（版本 11.11）生成的输出与 MSVC（版本 16.11）不同。g++ 默认会省略某些构造步骤。当你在 Visual Studio 中启用最大优化时，将得到可比较的输出。

## User-Defined Literals

用户定义的字面量

Literal constants were introduced in Lesson 3, “Using Variables, Declaring Constants.” Here are some examples of literal constants:

字面量常量在第 3 课“使用变量、声明常量”中介绍过。以下是一些字面量常量的示例：

```
int bankBalance = 10000;
long long companyNetWorth = 50'000'000'000; // 50 billion
double pi = 3.14;
char firstAlphabet = 'a';
const char* sayHello = "Hello!";
```

In this code, 10000, 50'000'000'000, 3.14, 'a', and "Hello!" are all literal constants. Since C++11, the C++ standard includes features that allow you to define your own literals. For instance, if you are working in a scientific application that deals with thermodynamics, you might want all your temperatures to be stored using the Kelvin scale. You might then declare all your temperatures like this:

在这段代码中，10000、50'000'000'000、3.14、'a' 和 "Hello!" 均为字面量常量。自 C++11 起，C++ 标准中包含允许你定义自有字面量的特性。例如，如果你正在处理热力学相关的科学应用程序，可能希望所有温度都使用开尔文标度存储。那么你可以这样声明所有温度：

```
Temperature k1 = 32.15_F;
Temperature k2 = 0.0_C;
```

By using the literals _F and _C, which you have defined, you make your application a lot simpler to read and, therefore, maintain.

通过使用你定义的字面量 _F 和 _C，可以让应用程序的阅读和维护变得简单得多。

To define your own literal, you define operator "" like this:

要定义自有字面量，请按如下方式定义 operator ""：

```
ReturnType operator "" YourLiteral(ValueType value)
{
    // conversion code here
}
```

## Note

注意

Depending on the nature of the user-defined literal, the ValueType parameter would be restricted to one of the following:

根据用户定义字面量的性质，ValueType 参数将限制为以下之一：

- `unsigned long long int` 用于整型字面量
- `long double` 用于浮点型字面量
- `char`、`wchar_t`、`char16_t` 或 `char32_t` 用于字符型字面量
- `const char*` 用于原始字符串字面量
- `const char*` 与 `size_t` 共同用于字符串字面量
- `const wchar_t*` 与 `size_t` 共同用于字符串字面量
- `const char16_t*` 与 `size_t` 共同用于字符串字面量
- `const char32_t*` 与 `size_t` 共同用于字符串字面量

## Input

输入

## Listing 12.13 Conversion from Fahrenheit and Centigrade to the Kelvin Scale

清单 12.13 从华氏度和摄氏度转换为开尔文标度

```
0: #include <iostream>
1: using namespace std;
2:
3: struct Temperature
4: {
5:     double Kelvin;
6:     Temperature(long double kelvin) : Kelvin(kelvin) {}
7: };
8:
9: Temperature operator"" _C(long double celsius)
10: {
11:     return Temperature(celsius + 273);
12: }
13:
14: Temperature operator"" _F(long double fahrenheit)
15: {
16:     return Temperature((fahrenheit + 459.67) * 5 / 9);
17: }
18:
19: int main()
20: {
21:     Temperature k1 = 31.73_F;
22:     Temperature k2 = 0.0_C;
23:
24:     cout << "k1 is " << k1.Kelvin << " Kelvin" << endl;
25:     cout << "k2 is " << k2.Kelvin << " Kelvin" << endl;
26:
27:     return 0;
28: }
```

## Output

输出

```
k1 is 273 Kelvin
k2 is 273 Kelvin
```

## Analysis

分析

Lines 21 and 22 initialize two instances of `Temperature`: one using a user-defined literal `_F` to declare an initial value in Fahrenheit and the other using a user-defined literal to declare an initial value in Celsius (formerly called Centigrade). The two literals are defined in Lines 9 through 17 and do the work of converting the respective units into Kelvin and returning an instance of `Temperature`. Note that `k2` has intentionally been initialized to `0.0_C` and not to `0_C` because the literal `_C` has been defined (and is required) to take a `long double` as input value, and `0` would be interpreted as an integer.

第 21 行和第 22 行初始化两个 `Temperature` 实例：一个使用用户定义字面量 `_F` 来声明华氏度的初始值，另一个使用用户定义字面量来声明摄氏度（以前称为 Centigrade）的初始值。这两个字面量在第 9 行至第 17 行中定义，负责将相应单位转换为开尔文并返回 `Temperature` 实例。请注意，`k2` 故意初始化为 `0.0_C` 而非 `0_C`，因为字面量 `_C` 已定义（且需要）以 `long double` 作为输入值，而 `0` 会被解释为整数。

## Operators That Cannot Be Overloaded

无法重载的运算符

C++ gives you a lot of flexibility in customizing the behavior of operators and making your classes easy to use. However, it does not allow you to change or alter the behavior of some operators that are expected to perform consistently. The operators that cannot be redefined are shown in Table 12.3.

C++ 在自定义运算符行为和使类易于使用方面为你提供了很大的灵活性。但是，它不允许你更改或修改某些预期应保持一致行为的运算符。无法重新定义的运算符如表 12.3 所示。

## Table 12.3 Operators That Cannot Be Overloaded or Redefined

表 12.3 无法重载或重新定义的运算符

| Operator | Description |
|---|---|
| . | Member selection |
| .* | Pointer-to-member selection |
| :: | Scope resolution |
| ? : | Conditional ternary operator |
| sizeof | Gets the size of an object/class type |

| 运算符 | 描述 |
|---|---|
| . | 成员选择 |
| .* | 指向成员的指针选择 |
| :: | 作用域解析 |
| ? : | 条件三元运算符 |
| sizeof | 获取对象/类类型的大小 |

| DO | DON'T |
| :--- | :--- |
| DO program as many operators as needed to make a class easy to consume—but not more.<br>DO mark conversion operators as explicit to avoid implicit conversions. | DON'T rely on the default copy assignment operator and copy constructor supplied by the compiler as they perform deep copies of pointers that are members of the class. |
| DO always program a copy assignment operator (with a copy constructor and destructor) in a class that contains pointer members.<br>DO program a move assignment operator and move constructor for classes that manage dynamically allocated resources, such as an array of data. | DON'T rely on the compiler to create a move assignment operator or move constructor. The compiler does not automatically create them for you but instead falls back on the regular copy assignment operator and copy constructor. |

| 做 | 不要 |
| :--- | :--- |
| 按需编写尽可能多的运算符来使类易于使用——但不要过多。<br>将转换运算符标记为 explicit，以避免隐式转换。 | 不要依赖编译器提供的默认复制赋值运算符和复制构造函数，因为它们会对类成员指针执行深拷贝。 |
| 始终在包含指针成员的类中编写复制赋值运算符（以及复制构造函数和析构函数）。<br>为管理动态分配资源（例如数据数组）的类编写移动赋值运算符和移动构造函数。 | 不要依赖编译器来创建移动赋值运算符或移动构造函数。编译器不会自动为你创建它们，而是会回退到常规复制赋值运算符和复制构造函数。 |

## Summary

总结

In this lesson, you learned how programming operators can make a significant difference in the ease with which your class can be consumed. When programming a class that manages a resource—for example, a dynamic array or a string—you need to supply at least a copy constructor and copy assignment operator, in addition to a destructor. A utility class that manages a dynamic array can do very well with a move constructor and a move assignment operator which ensures that the contained resource is not deep copied for temporary objects. Last but not least, you learned that operators such as ., .*, ::, and sizeof cannot be redefined.

在本课中，你学习了编程运算符如何在类易于使用方面产生显著差异。在编程管理资源（例如动态数组或字符串）的类时，除了析构函数外，还需要提供至少一个复制构造函数和复制赋值运算符。管理动态数组的实用类可以很好地使用移动构造函数和移动赋值运算符，以确保临时对象不会对包含的资源执行深拷贝。最后，你了解到 .、.*、:: 和 sizeof 等运算符无法重新定义。

## Q&A

问答

Q. My class encapsulates a dynamic array of integers. What functions and operators should I implement at a minimum?

Q. 我的类封装了一个整数动态数组。我至少应该实现哪些函数和运算符？

A. When programming such a class, you need to clearly define the behavior in the scenario where an instance is being copied directly into another via assignment or copied indirectly by being passed to a function by value. You typically implement the copy constructor, copy assignment operator, and destructor. You also implement the move constructor and move assignment operator if you want to tweak the performance of this class in certain cases. To enable array-like access to elements stored inside an instance of the class, you need to overload the subscript operator (`[]`).

A. 编程此类类时，需要明确定义在通过赋值将一个实例直接复制到另一个实例，或通过按值传递给函数而间接复制时的行为。通常需要实现复制构造函数、复制赋值运算符和析构函数。如果希望在某些情况下调整此类的性能，还需要实现移动构造函数和移动赋值运算符。要启用对类实例中存储元素的类似数组的访问，需要重载下标运算符（`[]`）。

Q. I have an instance object of a class. I want to support this syntax: `cout << object`. What operator do I need to implement?

Q. 我有一个类的实例对象。我希望支持此语法：`cout << object`。我需要实现哪个运算符？

A. You need to implement a conversion operator that allows your class to be interpreted as a type that `std::cout` can handle up front. One way is to define the operator `char*()`.

A. 需要实现一个转换运算符，允许将你的类解释为 `std::cout` 可以直接处理的类型。一种方法是定义运算符 `char*()`。

Q. I want to create my own smart pointer class. What functions and operators do I need to implement at a minimum?

Q. 我想创建自己的智能指针类。我至少需要实现哪些函数和运算符？

A. A smart pointer needs to be able to be used as a normal pointer, as in `*pSmartPtr` or `pSmartPtr->Func()`. To enable this, you implement the operators `*` and `->`. In addition, to create a smart pointer, you need to take care of automatic resource release/returns by programming the destructor accordingly, and you need to clearly define how copy or assignment works by implementing the copy constructor and copy assignment operator. As an alternative, you could prohibit copying by declaring these as private.

A. 智能指针需要能够像普通指针一样使用，例如 `*pSmartPtr` 或 `pSmartPtr->Func()`。要实现此功能，需要实现运算符 `*` 和 `->`。此外，要创建智能指针，需要通过相应编程析构函数来处理自动资源释放/归还，并需要通过实现复制构造函数和复制赋值运算符来明确定义复制或赋值的工作方式。作为替代方案，可以通过将这些声明为 private 来禁止复制。

## Workshop

研习班

The Workshop contains quiz questions to help solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before going to the next lesson.

研习班包含测验问题，以帮助巩固你对所学内容的理解，并包含练习，以让你有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案后再进入下一课。

## Quiz

测验

- 1. In the following snippet, can the subscript operator (`[]`) return `const` and non-`const` variants of return types?

- 1. 在以下代码片段中，下标运算符（`[]`）可以返回 `const` 和非 `const` 变体的返回类型吗？

  `const Type& operator[](int index);`
  `Type& operator[](int index); // is this OK?`

  `const Type& operator[](int index);`
  `Type& operator[](int index); // 这样可以吗？`

- 2. Would you ever declare the copy constructor or copy assignment operator as private?

- 2. 你是否会将复制构造函数或复制赋值运算符声明为 private？

- 3. Would it make sense to define a move constructor and move assignment operator for the class `Date`?

- 3. 为类 `Date` 定义移动构造函数和移动赋值运算符是否有意义？

## Exercises

练习

