

![](img/aa84ba351d82a9d82a66bc1df372151c_1653_0.png)

## 附录 G 系统上的内存大小和随机数生成器

与下面类似的程序将打印系统上内置数据类型的内存大小。（程序的输出显示运行该程序的内置数据类型的大小。）

```
#include <iostream>

using namespace std;

int main()
{
    cout << "Size of char = " << sizeof(char) << endl;
    cout << "Size of int = " << sizeof(int) << endl;
    cout << "Size of short = " << sizeof(short) << endl;
    cout << "Size of unsigned int = " << sizeof(unsigned int) << endl;
    cout << "Size of long = " << sizeof(long) << endl;
    cout << "Size of long long = " << sizeof(long long) << endl;
    cout << "Size of bool = " << sizeof(bool) << endl;
    cout << "Size of float = " << sizeof(float) << endl;
    cout << "Size of double = " << sizeof(double) << endl;
    cout << "Size of long double = " << sizeof(long double) << endl;
    cout << "Size of unsigned short = " <<
        sizeof(unsigned short) << endl;
    cout << "Size of unsigned long = " <<
        sizeof(unsigned long) << endl;

    return 0;
}
```

```
Sample Run:
Size of char = 1
Size of int = 4
Size of short = 2
Size of unsigned int = 4
Size of long = 4
Size of long long = 8
Size of bool = 1
Size of float = 4
Size of double = 8
Size of long double = 8
Size of unsigned short = 2
Size of unsigned long = 4
```

### 随机数生成器

要生成随机数，可以使用 C++ 函数 rand。要使用函数 rand，程序必须包含头文件 cstdlib。头文件 cstdlib 还包含常量 RAND_MAX。通常，RAND_MAX 的值为 32767。要查找 RAND_MAX 的精确值，请查看系统文档。函数 rand 生成 0 到 RAND_MAX 之间的整数。下面的程序说明了如何使用函数 rand。它还打印 RAND_MAX 的值：

```
#include <iostream>
#include <cstdlib>
#include <iomanip>

using namespace std;

int main()
{
    cout << fixed << showpoint << setprecision(5);
    cout << "The value of RAND_MAX: " << RAND_MAX << endl;
    cout << "A random number: " << rand() << endl;
    cout << "A random number between 0 and 9: "
         << rand() % 10 << endl;
    cout << "A random number between 0 and 1: "
         << static_cast<double>(rand())
         / static_cast<double>(RAND_MAX)
         << endl;

    return 0;
}
```

### 示例运行：

RAND_MAX 的值：32767
随机数：41
0 到 9 之间的随机数：7
0 到 1 之间的随机数：0.19330

## 附录 H 参考文献

- 1. G. Booch, 面向对象分析与设计，第 2 版，Addison-Wesley, Reading, MA, 1995.
- 2. E. Horowitz, S. Sahni, 和 S. Rajasekaran, C++ 计算机算法，Computer Science Press, 1997.
- 3. N.M. Josuttis, C++ 标准库：教程与参考，Addison-Wesley, Reading, MA, 1999.
- 4. D.E. Knuth, 计算机程序设计艺术，第 1 卷：基本算法，第 3 版，Addison-Wesley, Reading, MA, 1997.
- 5. D.E. Knuth, 计算机程序设计艺术，第 2 卷：半数值算法，第 3 版，Addison-Wesley, Reading, MA, 1998.
- 6. D.E. Knuth, 计算机程序设计艺术，第 3 卷：查找与排序，第 2 版，Addison-Wesley, Reading, MA, 1998.
- 7. S.B. Lippman 和 J. Lajoie, C++ Primer，第 3 版，Addison-Wesley, Reading, MA, 1998.
- 8. D.S. Malik 和 M.K. Sen, 离散数学：理论与应用（修订版），Cengage Learning Asia, Singapore, 2010.
- 9. E.M. Reingold 和 W.J. Hansen, Pascal 中的数据结构，Little Brown and Company, Boston, MA, 1986.
- 10. R. Sedgewick, C 语言算法，第 3 版，Addison-Wesley, Reading, MA，第 1-4 部分，1998；第 5 部分，2002.
- 11. B. Stroustrup, C++ 的设计与演化，Addison-Wesley, Reading, MA, 1994.

## 附录 I 奇数题习题答案

### 第 1 章

- 1. a. 正确；b. 正确；c. 错误；d. 正确；e. 正确；f. 正确；g. 错误；h. 正确；i. 正确；j. 错误；k. 正确；l. 正确；m. 错误；n. 错误

- 3. 所有程序必须加载到主内存中才能执行。同样，在程序操作数据之前，所有数据都必须载入主内存。

- 5. 操作系统监控计算机的整体活动并提供服务。

- 7. 在机器语言中，程序使用二进制代码编写；而在高级语言中，程序更接近自然语言。为了执行，高级语言程序被翻译成机器语言，而机器语言不需要翻译成任何其他语言。

- 9. 将可执行程序加载到主内存中。

- 11. 编译器报告语法错误。

- 13. a. 分析问题，概述问题及其解决方案要求，并设计解决问题的算法。
     b. 在编程语言（如 C++）中实现算法，并验证算法是否有效。
     c. 如果问题领域发生变化，通过使用和修改程序来维护程序。

- 15. 要计算四次测试分数的加权平均值，首先需要知道每次测试分数及其权重。接下来，将每次测试分数乘以其权重，然后将这些数字相加得到平均值。因此：
     1. 获取 testScore1, weightTestScore1
     2. 获取 testScore2, weightTestScore2
     3. 获取 testScore3, weightTestScore3
     4. 获取 testScore4, weightTestScore4

```
weightedAverage = testScore1 * weightTestScore1 +
testScore2 * weightTestScore2 +
testScore3 * weightTestScore3 +
testScore4 * weightTestScore4;
```

要计算每平方英寸的价格，首先需要求出披萨的面积。然后用披萨价格除以披萨面积。设 radius 表示半径，area 表示圆的面积，price 表示披萨价格。另外，设 pricePerSquareInch 表示每平方英寸的价格。

- a. 获取 radius
- b. area = π * radius * radius
- c. 获取 price
- d. pricePerSquareInch = price / area

假设 radius 表示球的半径，volume 表示球的体积，surfaceArea 表示球的表面积。下面的算法计算球的体积和表面积。

| 算法 | C++ 指令（代码） |
|---|---|
| 1. 获取半径。 | cin >> radius; |
| 2. 计算体积。 | volume = (4.0 / 3.0) * 3.1416 * radius * radius * radius; |
| 3. 计算表面积。 | surfaceArea = 4.0 * 3.1416 * radius * radius; |

假设 billingAmount 表示总账单金额，numOfItemsOrdered 表示订购的物品数量，shippingAndHandlingFee 表示运费和手续费，price 表示一件物品的价格。下面的算法计算并输出账单金额。

- a. 输入购买的物品数量。
- b. 获取 numOfItemsOrdered
- c. billingAmount = 0.0;
- d. shippingAndHandlingFee = 0.0;
- e. 对每个购买的物品重复以下操作。
     i. 输入物品的价格
     ii. 获取 price
     iii. billingAmount = billingAmount + price;
- f. 如果 billingAmount < 200，shippingAndHandlingFee = 10 * numOfItemsOrdered;
- g. billingAmount = billingAmount + shippingAndHandlingFee;
- h. 打印 billingAmount

- 23. 假设 x1 和 x2 是二次方程的实根。
     a. 获取 a
     b. 获取 b
     c. 获取 c

```
d. if (b * b - 4 * a * c < 0)
Print "The equation has no real roots."
Otherwise
{
temp=b * b - 4 * a * c;
x1 = (-b + temp) / (2 * a);
x2 = (-b - temp) / (2 * a);
}
```

- 25. 假设 averageTestScore 表示平均测试分数，highestScore 表示最高测试分数，testScore 表示一个测试分数，sum 表示所有测试分数的总和，count 表示班级的学生人数，studentName 表示学生的姓名。

     a. 首先，你设计一个算法来查找平均测试分数。要查找平均测试分数，首先需要统计班级的学生人数并加上每个学生的测试分数。然后用总和除以 count 来得到平均测试分数。查找平均测试分数的算法如下：

     i. 将 sum 和 count 设置为 0。
     ii. 对班级中的每个学生重复以下操作。
     1. 获取 testScore
     2. 增加 count，并通过将当前测试分数加到 sum 来更新 sum 的值。
     iii. 使用以下公式查找平均测试分数：

```
if (count is 0)
averageTestScore = 0;
otherwise
averageTestScore = sum / count;
```

     b. 下面的算法确定并打印所有测试分数低于平均测试分数的学生的姓名。
     对班级中的每个学生重复以下操作：

     i. 获取 studentName 和 testScore
     ii. 如果 (testScore 小于 averageTestScore)
     打印 studentName

     c. 下面的算法确定最高测试分数。

     i. 获取第一个学生的测试分数并将其称为 highestTestScore。
     ii. 对班级中剩余的每个学生重复以下操作：

