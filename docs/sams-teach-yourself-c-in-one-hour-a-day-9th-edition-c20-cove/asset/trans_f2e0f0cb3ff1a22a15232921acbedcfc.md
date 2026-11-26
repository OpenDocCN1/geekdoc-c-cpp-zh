

7: {
8:     const int numMembers = tuple_size<tupleType>::value;
9:     cout << "Num elements in tuple: " << numMembers << endl;
10:     cout << "Last element value: " << get<numMembers - 1>(tup) << endl;
11: }
12:
13: int main()
14: {
15:     tuple<int, char, string> tup1(make_tuple(101, 's', "Hello Tuple!"));
16:     DisplayTupleInfo(tup1);
17:
18:     auto tup2(make_tuple(3.14, false));
19:     DisplayTupleInfo(tup2);
20:
21:     auto concatTup(tuple_cat(tup2, tup1)); // contains tup2, tup1 members
22:     DisplayTupleInfo(concatTup);
23:
24:     double pi;
25:     string sentence;
26:     tie(pi, ignore, ignore, ignore, sentence) = concatTup;
27:     cout << "Unpacked! PI: " << pi << " and \"" << sentence << "\"" << endl;
28:     return 0;
29: }
30: 

### 输出

Num elements in tuple: 3
Last element value: Hello Tuple!
Num elements in tuple: 2
Last element value: 0
Num elements in tuple: 5
Last element value: Hello Tuple!
Unpacked! PI: 3.14 and "Hello Tuple!"

### 分析

首先，如果清单14.8中的代码让你感到不知所措，请不要担心！元组用于在需要时保存不同类型的元素集合。本示例使用 `std::tuple` 类来实例化包含不同数量和类型元素的不同元组。第15、18和21行包含三个不同的 `std::tuple` 实例化。`tup1` 包含三个成员：一个 `int`、一个 `char` 和一个 `std::string`。`tup2` 包含一个 `double` 和一个 `bool`，并通过关键字 `auto` 使用编译器的自动类型推导功能。`tup3` 实际上是一个包含五个成员的元组：`double`、`bool`、`int`、`char` 和 `string` — 这是使用模板函数 `std::tuple_cat` 进行连接的结果。

第5至11行中的模板函数 `DisplayTupleInfo()` 演示了 `tuple_size` 的用法，它可在编译期间解析为特定 `std::tuple` 实例化所包含的元素数量。第10行中的 `std::get` 是使用基于零的索引访问元组中存储的单个值的机制。最后，第26行中的 `std::tie` 演示了如何将元组的内容解包或复制到单个对象中。你使用 `std::ignore` 来指示 `tie` 忽略应用程序不感兴趣的元组成员。

## 使用 static_assert 执行编译时检查

`static_assert` 是在 C++11 中引入的，如果提供的条件未满足，则会阻止编译。`static_assert` 是一种编译时断言，可以在开发环境（或控制台）上显示自定义消息：

```
static_assert(expression being validated, "Error message when check fails");
```

此功能与模板类配合使用非常有用。例如，你可能希望确保模板类只能针对整数类型进行实例化。你可以按如下方式使用 `static_assert()`：

```
static_assert(std::is_integral<T>::value, "Only integers please!");
```

由 C++11 引入的、定义在头文件 `<type_traits>` 中的 `is_integral<>` 用于检查提供的模板参数是否为整数类型。

清单14.9 展示了一个使用 `static_assert` 的模板类，该类允许针对整数类型进行编译，并阻止其余类型。

### 输入

### 清单14.9 当针对非整数类型实例化时会使用 `static_assert` 进行阻止的模板类

```
0: #include <type_traits>
1:
2: template <typename T>
3: class OnlyInt
4: {
5: public:
6:   OnlyInt()
7:   {
8:     static_assert(std::is_integral<T>::value, "Only integers please!");
9:   }
10: };
11:
12: int main()
13: {
14: OnlyInt<int> test1; // OK!
15: // OnlyInt<double> test2; // Error!
16:
17: return 0;
18: }
```

### 输出

此代码不产生任何输出。

### 分析

本示例演示了如何在第8行中编程的 `static_assert` 确保模板类 `OnlyInt<T>` 不能针对 `double` 进行实例化，当你取消第15行的注释时。第15行所示的模板实例化违背了该类的预期用途。因此编译失败，并提供原因：

> Only integers please!

### 提示

C++20 引入了概念（concepts），你可以使用它来定义规则，以将模板的实例化限制为某些允许的类型。编译器会验证这些规则的满足情况，并在模板使用不允许的参数类型时提供更简单的错误消息。

概念在课程29“C++20 Concepts, Ranges, Views, and Adaptors”中进行讲解。

## 在实际 C++ 编程中使用模板

模板的一个重要且强大的应用是在 STL 中，STL 是一组包含通用实用程序类和算法的模板类和函数的集合。这些 STL 模板类使你能够实现动态数组、列表和键/值对容器，而像 `std::sort` 这样的算法则作用于这些容器并处理它们包含的数据。

你之前获得的模板语法知识将大大帮助你使用本书后续课程中将更详细介绍的 STL 容器和函数。反过来，更好地理解 STL 容器和算法将帮助你编写使用 STL 经过测试且可靠的实现的高效 C++ 应用程序，并帮助你避免花费时间在样板细节上。

| 应做 | 不应做 |
| :--- | :--- |
| 应使用模板来实现通用概念。<br>应选择模板而非宏。 | 不要忘记在编程模板函数和类时使用 const 正确性原则。<br>不要忘记模板类中包含的静态成员对于类的每个类型特例化都是静态的。 |

## 总结

在本课中，你了解了更多关于使用预处理器的细节。每次运行编译器时，预处理器都会先运行并翻译诸如 `#define` 之类的指令。

预处理器执行文本替换，尽管使用宏时，替换可能会有些复杂。宏函数提供基于在编译时传递给宏的参数的复杂文本替换。在宏中为每个参数加上括号以确保发生正确的替换非常重要。

模板帮助你编写可重用的代码，为开发人员提供一种可用于各种数据类型的模式。它们还作为宏的类型安全替代方案。凭借本课中获得的模板知识，你现在已准备好学习使用 STL。

## 问答

**Q. 为什么我应该在头文件中使用包含保护？**

**A.** 使用 `#ifndef`、`#define` 和 `#endif` 的包含保护可以保护头文件免受多次或递归包含错误，在某些情况下甚至可以加快编译速度。

**Q. 如果所讨论的功能可以同时用宏函数和模板实现，我何时应该优先使用宏函数？**

**A.** 理想情况下，你应该始终优先使用模板，因为它们允许同时也是类型安全的通用实现。宏不允许类型安全的实现，最好避免使用。

**Q. 调用模板函数时，我需要指定模板参数吗？**

**A.** 通常不需要，因为编译器可以根据函数调用中使用的参数为你推断。

**Q. 对于给定的模板类，存在多少个静态变量的实例？**

**A.** 这完全取决于模板类已针对其进行实例化的类型数量。因此，如果你的类已针对 `int`、`string` 和自定义类型 `X` 进行实例化，你可以期望有三个静态变量实例可用——每个模板实例化一个。

## 研习

研习提供测验问题，帮助你巩固对所学内容的理解，并提供练习，让你获得使用所学知识的经验。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保你理解答案。

## 测验

- 1. 什么是包含保护？
- 2. 考虑以下宏：
  - `#define SPLIT(x) x / 5`
  - 如果用 `20` 调用它，结果是什么？
- 3. 如果问题 2 中的 `SPLIT` 宏用 `10+10` 调用，结果是什么？
- 4. 你将如何修改问题 2 中的 `SPLIT` 宏以避免错误结果？

## 练习

- 1. 编写一个乘以两个数的宏。
- 2. 编写测验问题 2 中宏的模板版本。
- 3. 实现一个用于 `swap` 的模板函数，用于交换两个变量。
- 4. **BUG BUSTERS：** 你将如何改进以下宏，该宏计算输入值的四分之一？
  - `#define QUARTER(x) (x / 4)`
- 5. 编写一个简单的模板类，用于保存两个数组，其类型通过类的模板参数列表定义。数组的大小应为 10，模板类应具有允许操作数组元素的访问器函数。
- 6. 编写一个模板函数 `Display()`，它可以用不同数量和类型的参数调用，并显示每个参数。

