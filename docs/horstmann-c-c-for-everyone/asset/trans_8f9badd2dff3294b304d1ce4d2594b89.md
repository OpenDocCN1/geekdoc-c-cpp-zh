

![](img/a735f9b626e35f219906b2e4385b73b7_62_0.png)

图 1 执行赋值 total_volume = total_volume + 2

## 2.1.5 常量

> 不能更改定义为 const 的变量的值。

当使用保留字 const 定义变量时，其值永远不会改变。常量通常使用大写字母编写，以便在视觉上与普通变量区分开来：

```
const double BOTTLE_VOLUME = 2;
```

在程序中使用命名常量是良好的编程风格，用于解释数值的含义。例如，比较以下语句

```
double total_volume = bottles * 2;
and
double total_volume = bottles * BOTTLE_VOLUME;
```

阅读第一条语句的程序员可能不理解数字 2 的意义。第二条语句使用了命名常量，使计算清晰得多。

## 2.1.6 注释

> 使用注释为阅读代码的人添加解释。编译器会忽略注释。

随着程序变得更加复杂，你应该添加注释，即为代码的阅读者提供解释。以下是一个示例：

```
const double CAN_VOLUME = 0.355; // Liters in a 12-ounce can
```

此注释向人类读者解释了数值 0.355 的意义。编译器完全不处理注释。它会忽略从 // 分隔符到行尾的所有内容。

![](img/a735f9b626e35f219906b2e4385b73b7_62_1.png)

正如电视评论员解释新闻一样，你在程序中使用注释来解释其行为。

你使用 // 语法来编写单行注释。如果有一个注释跨越多行，则将其括在 /* 和 */ 分隔符之间。编译器会忽略这些分隔符及其之间的所有内容。

以下是一个典型示例，即程序开头的一段长注释，用于说明程序的目的：

/*
This program computes the volume (in liters) of a six-pack of soda cans
and the total volume of a six-pack and a two-liter bottle.
*/

我们现在准备完成程序。以下程序展示了变量、常量和赋值语句的用法。该程序显示一包六罐饮料的体积以及一包六罐饮料和一个两升瓶的总体积。我们为罐装和瓶装体积使用常量。total_volume 变量用罐装体积进行初始化。使用赋值语句，我们添加瓶装体积。

### ch02/volume1.cpp

```
#include <iostream>

using namespace std;

/* This program computes the volume (in liters) of a six-pack of soda
cans and the total volume of a six-pack and a two-liter bottle. */
int main()
{
   int cans_per_pack = 6;
   const double CAN_VOLUME = 0.355; // Liters in a 12-ounce can
   double total_volume = cans_per_pack * CAN_VOLUME;
   cout << "A six-pack of 12-ounce cans contains "
        << total_volume << " liters." << endl;
   const double BOTTLE_VOLUME = 2; // Two-liter bottle
   total_volume = total_volume + BOTTLE_VOLUME;
   cout << "A six-pack and a two-liter bottle contain "
        << total_volume << " liters." << endl;
   return 0;
}
```

### 程序运行

一包6罐12盎司的罐装饮料含有2.13升。
一包6罐和一个两升瓶含有4.13升。

![](img/a735f9b626e35f219906b2e4385b73b7_63_0.png)

- 1. 定义一个适合保存一箱中瓶子数量的变量。
- 2. 以下变量定义有什么问题？
  int ounces per liter = 28.35
- 3. 定义并初始化两个变量，unit_price 和 quantity，分别包含单瓶的单价和购买的瓶数。使用合理的初始值。
- 4. 使用自检题 3 中定义的变量显示总购买价格。
- 5. 某些饮料以四包装而不是六包装出售。你会如何修改 volume1.cpp 程序来计算总体积？
- 6. 以下注释有什么问题？
  double can_volume = 0.355; // Liters in a 12-ounce can //
- 7. 假设 volume1.cpp 程序中 cans_per_pack 变量的类型从 int 改为 double。这对程序有什么影响？
- 8. 为什么 volume1.cpp 程序中的变量 total_volume 不能声明为 const？
- 9. 你会如何使用停车位类比来解释赋值？

**立即练习** 现在你可以尝试本章末尾的这些练习：R2.1、R2.2、P2.1。

## 使用未定义的变量

![](img/a735f9b626e35f219906b2e4385b73b7_64_0.png)

你必须在第一次使用变量之前定义它。例如，以下语句序列是不合法的：

```
double can_volume = 12 * liter_per_ounce;
double liter_per_ounce = 0.0296;
```

在你的程序中，语句按顺序编译。当编译器到达第一条语句时，它不知道 liter_per_ounce 会在下一行定义，因此会报告错误：

## 使用未初始化的变量

![](img/a735f9b626e35f219906b2e4385b73b7_64_1.png)

如果你定义了一个变量但未对其进行初始化，那么你的程序可能会表现出不可预测的行为。要理解原因，请考虑定义变量时会发生什么。内存中会预留出足够容纳你指定类型的值的空间。例如，使用定义

```
int bottles;
```

会预留出足够容纳整数的内存块。该内存中已经存在 *某个* 值。毕竟，你不会得到全新的晶体管——只是一个之前被使用过、充满了先前计算留下的碎片的内存区域。（在这方面，变量与停车位不同。停车位可以是空的，不含任何车辆。但变量始终持有某个值。）

如果你在未初始化的情况下使用变量，那么将使用该先前值，从而产生不可预测的结果。例如，考虑以下程序片段

```
int bottles; // Forgot to initialize
int bottle_volume = bottles * 2; // Result is unpredictable
```

无法知道将计算出什么值。如果你运气不好，在家运行程序时可能会出现一个看似合理的值，而在程序被评分时则会出现完全不同的结果。

## 选择描述性变量名

我们本可以使用更短的变量名来节省大量输入，例如 `double cv = 0.355；`

不过，将此定义与我们实际使用的定义进行比较。哪个更易读？无需比较。仅读取 `can_volume` 就比读取 `cv` 然后 `figuring out` 它的含义（“罐装体积”）要轻松得多。

在实际编程中，当程序由多人编写时，这一点尤为重要。对 _你_ 来说，`cv` 代表罐装体积而非当前速度可能显而易见，但多年后需要更新你代码的人会觉得显而易见吗？更何况，三个月后你自己查看代码时，还能记得 `cv` 的含义吗？

![](img/a735f9b626e35f219906b2e4385b73b7_65_0.png)

## C++ 中的数值类型

除了 `int` 和 `double` 类型，C++ 还有其他几种数值类型。

C++ 有两种浮点类型。`float` 类型使用本书中 `double` 类型一半的存储空间，但只能存储 6–7 位数字。多年前，当计算机内存远小于今天时，`float` 是浮点计算的标准类型，程序员只有在需要额外数字时才会奢侈地使用“双精度”。今天，`float` 类型很少使用。

顺便说一句，这些数字之所以被称为“浮点”，是因为它们在计算机中的内部表示。考虑数字 29600、2.96 和 0.0296。它们可以用非常相似的方式表示：即，作为有效数字序列 —296— 和小数点位置的指示。当数值乘以或除以 10 时，只有小数点的位置会改变；它“浮动”。计算机使用基数 2 而非基数 10，但原理相同。

![](img/a735f9b626e35f219906b2e4385b73b7_65_1.png)

### 表 4 数值类型

| 类型 | 典型范围 | 典型大小 |
| :--- | :--- | :--- |
| int | −2,147,483,648 ... 2,147,483,647（约20亿） | 4 字节 |
| unsigned | 0 ... 4,294,967,295 | 4 字节 |
| short | −32,768 ... 32,767 | 2 字节 |
| unsigned short | 0 ... 65,535 | 2 字节 |
| long long | −9,223,372,036,854,775,808 ... 9,223,372,036,854,775,807 | 8 字节 |
| double | 双精度浮点类型，范围约为 ±10³⁰⁸，约15位有效十进制数字 | 8 字节 |
| float | 单精度浮点类型，范围约为 ±10³⁸，约7位有效十进制数字 | 4 字节 |

