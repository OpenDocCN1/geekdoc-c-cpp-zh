

在 rate 语句中，表达式 500 / 3.0 会产生一个 double，因为其中一个操作数是 double 值。

这也适用于函数的返回值：

```
auto score = calculateScore();
```

函数的返回类型是 score 变量的返回类型。

auto 不是 C++ 中的新数据类型。编译器会确定类型，就好像遇到了以下语句：

```
int index = 3;
float gpa = 2.25F;
double rate = 500 / 3.0;
```

由于 auto 的工作方式，不允许在初始化时不赋值就声明 auto 类型的变量。

还有一些限制。数组不能使用 auto，且它不能用作函数的参数或返回类型。以下语句均无法编译：

```
auto ages[]={9, 11, 15};
int check(auto x);
auto printFile(int copies);
```

auto 关键字也不能用于定义类成员变量或在 struct 结构中使用，除非它是静态成员。

只要所有变量的数据类型相同，就可以使用 auto 关键字为多个变量赋值。

```
auto a = 86, b = 75, c = 309;
```

Combat 程序（清单 21.3）计算战斗统计数据，例如电子游戏中角色的数据。

## 清单 21.3 Combat.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5: // define character values
6: auto strength;
7: auto accuracy;
8: auto dexterity;
9:
10: // define constants
11: const auto maximum = 50;
12:
13: // get user input
14: std::cout << "\nEnter strength (1-100): ";
15: std::cin >> strength;
16:
17: std::cout << "\nEnter accuracy (1-50): ";
18: std::cin >> accuracy;
19:
20: std::cout << "\nEnter dexterity (1-50): ";
21: std::cin >> dexterity;
22:
23: // calculate character combat stats
24: auto attack = strength * (accuracy / maximum);
25: auto damage = strength * (dexterity / maximum);
26:
27: std::cout << "\nAttack rating: " << attack << "\n";
28: std::cout << " Damage rating: " << damage << "\n";
29: }
```

该程序显示的输出如下所示：

```
Enter strength (1-100): 80
Enter accuracy (1-50): 45.5
Enter dexterity (1-50): 24
Attack rating: 72.8
Damage rating: 38.4
```

在第 14–21 行，用户被要求输入三个属性：角色的力量、准确度和敏捷度。在第 24–25 行，这些值被代入公式以计算攻击评级和伤害评级。如果这段代码是游戏的一部分，这些值将在角色参与战斗时使用。

程序中的所有六个变量都使用了 auto 关键字，因此如果用户输入整数，它们将被视为 int 变量。如果用户输入浮点值，它们将被视为 double。

使用不同类型的数值输入多次运行程序，以查看答案在数值格式中如何变化。

> 在 C++0x 之前的 C++ 版本中，已经存在 auto 关键字。它本应用于指示变量的作用域为局部。C++ 开发人员检查了数百万行代码，发现只有少数几处用途，且大多位于测试套件中。他们决定该关键字是多余且无用的，并用这种新功能取代了它。
> 任何依赖 auto 旧含义的代码在 C++0x 中都将无法工作。

## 新的 for 循环

与 Java 等语言相比，C++ 的一个缺点是执行编程中最常见的任务之一所需的代码量。当遍历数组或其他列表的元素时，代码既冗长又不优雅。

C++0x 添加了一种新的 for 循环，这项任务要容易得多。

for 语句由冒号 (:) 分隔的两个部分组成。第一部分是保存列表或列表元素值的引用。第二部分是列表的名称。

以下代码将数组的每个元素乘以 3 并显示结果：

```
int positions[5] = {4, 3, 10, 25, 8};
for (int &p: positions)
{
    p *= 3;
    std::cout << p << "\n";
}
```

这称为基于范围的 for 循环，可用于数组、初始化列表以及任何具有返回迭代器的 begin() 和 end() 函数的类。

## 摘要

本小时介绍的功能只是已在 GCC（GNU 编译器集合）等编译器中实现的第一批功能。

C++0x 还将包括以下新增功能和改进：

- 构造函数可以调用该类的其他构造函数的能力
- 函数模板的新返回语法
- 更好的虚函数重写
- 字符串字面量的 Unicode 支持
- 用户定义的字面量
- 新的内置数据类型 long long int

C++ 创建者 Bjarne Stroustrup 在他的网站上写道，他对新版本感到无比兴奋：“C++0x 就像一种新语言：各个部分比过去更好地契合在一起，我发现更高级的编程风格比以前更自然，且同样高效。”

要了解他的更多想法，请访问他的网站 http://www2.research.att.com/~bs/C++0xFAQ.html。

## 问答

**Q. 使用 auto 关键字有任何风险吗？**

**A.** 最大的风险之一是你对语句所赋予的数据类型有误解。C++ 中一个常见的错误是假设字面量 3.5 是 float 字面量。它实际上是 double。因此，如果你使用这样的值创建了 auto 类型的变量，却没有意识到它是 double，你可能会对如何在程序中使用该变量做出错误假设。

**Q. C++0x 何时完成？**

**A.** 撰写本文时，C++0x 已作为最终委员会草案发布，预计将在 2011 年底推出。

然而，这个估计来自那些曾认为它将在 2008 年或 2009 年完成的同一群人。他们显然遵循着老牌 Paul Masson 酒广告的标准：“在时机未到之前，我们不会出售任何酒。”

最终委员会草案的发布意味着 C++ 标准组织不再考虑新功能，这是向最终发布迈出的一大步。但负责工作的小组一年只开会三次，每次 6 天，因此如果会议未能就问题达成一致，进程将再推迟 4 个月。

虽然 C++0x 可能会在 2011 年成为圣诞礼物，但更可能的估计是它将在 2012 年中旬推出。

**Q. 谁发明了填字游戏？**

**A.** 填字游戏由 Arthur Wynne 于 1913 年为《纽约世界报》设计。第一个于 1913 年 12 月 21 日发表，并被描述为“Word-Cross”。

Wynne 每周为报纸创作新的谜题。他的谜题与当前的填字游戏规则相同，但形状不寻常。单词在菱形网格上交叉交错，中间有黑色方块。

Wynne 很快确定了矩形形状和“Cross-Word”名称。11 年后的 1924 年，初出茅庐的图书出版商 Dick Simon 和 Lincoln Schuster 通过出版一本纽约谜题合集（成为畅销书）将填字游戏介绍给国际读者。

第一个填字游戏可在 http://www.thinks.com/crosswords/first2.htm 在线查阅。如果你能想出一个以 R 开头、表示“书面确认”的七个字母单词，我将不胜感激。

## 工作坊

现在你已经花了一个小时了解 C++ 的未来，请回答几个问题并进行练习，看看你带回了多少知识。

## 测验

1. 以下哪个不是使用 auto 关键字的可接受位置？
   - A. 用字面量初始化变量
   - B. 用函数初始化变量
   - C. 从函数返回值

2. nullptr 可以通过强制转换转换为什么类型？
   - A. int
   - B. bool
   - C. 无

3. constexpr 关键字可以用于定义什么？
   - A. 函数
   - B. 变量
   - C. 函数和变量

## 答案

1. C. auto 关键字不能用作函数的返回值或作为函数参数。函数返回的值可以用 auto 赋值，因为它具有非 auto 返回类型。

2. B. nullptr 在强制转换后具有 bool 值 false，C++0x 支持这一点，因为现有代码依赖该行为。

3. C. 用 constexpr 声明的任何变量或函数都会被隐式视为 const。

