

(提示：你需要使用按位右移运算符 (>>) 和按位与运算符 (&)，这些内容在附录 E 中介绍。)

## 5.47 (统计：计算平均值和标准差)

在业务应用中，你常常需要计算数据的平均值和标准差。平均值就是数字的平均数。标准差是一种统计量，它告诉你一组数据中所有各异的数据围绕平均值聚集得有多紧密。例如，一个班级学生的平均年龄是多少？年龄有多接近？如果所有学生年龄都相同，则偏差为 0。

编写一个程序，提示用户输入 10 个数字，并使用以下公式显示这些数字的平均值和标准差：

mean = \frac{\sum_{i=1}^{n} x_i}{n} = \frac{x_1 + x_2 + ... + x_n}{n} \quad deviation = \sqrt{\frac{\sum_{i=1}^{n} x_i^2 - (\frac{\sum_{i=1}^{n} x_i}{n})^2}{n - 1}}

以下是示例运行：

![](img/a3e51f581794c1a71fc8822a36605679_226_0.png)

## 5.48 (统计大写字母)

编写一个程序，提示用户输入一个字符串，并显示字符串中大写字母的数量。以下是示例运行：

![](img/a3e51f581794c1a71fc8822a36605679_226_1.png)

## 5.49 (最长公共前缀)

编写一个程序，提示用户输入两个字符串，并显示这两个字符串的最长公共前缀。以下是示例运行：

![](img/a3e51f581794c1a71fc8822a36605679_226_2.png)

![](img/a3e51f581794c1a71fc8822a36605679_226_3.png)

## 5.50 (反转字符串)

编写一个程序，提示用户输入一个字符串，并按逆序显示该字符串。

![](img/a3e51f581794c1a71fc8822a36605679_226_4.png)

## 5.51 (商业：检查 ISBN-13)

ISBN-13 是识别图书的新标准。它使用 13 位数字 d1d2d3d4d5d6d7d8d9d10d11d12d13。最后一位数字 d13 是校验和，它是根据其他数字使用以下公式计算得出的：

10 – (d1 + 3d2 + d3 + 3d4 + d5 + 3d6 + d7 + 3d8 + d9 + 3d10 + d11 + 3d12)%10

如果校验和是 10，则将其替换为 0。你的程序应将输入读取为字符串。以下是示例运行：

```
Enter the first 12 digits of an ISBN-13 as a string: 978013213080 [Enter]
The ISBN-13 number is 9780132130806
```

```
Enter the first 12 digits of an ISBN-13 as a string: 978013213079 [Enter]
The ISBN-13 number is 9780132130790
```

```
Enter the first 12 digits of an ISBN-13 as a string: 97801320 [Enter]
97801320 is an invalid input
```

## 5.52 (处理字符串)

编写一个程序，提示用户输入一个字符串，并显示奇数索引位置上的字符。以下是示例运行：

```
Enter a string: ABeijing Chicago [Enter]
BigCiao
```

## 5.53 (统计元音字母和辅音字母)

假设字母 A、E、I、O 和 U 为元音字母。编写一个程序，提示用户输入一个字符串，并显示字符串中元音字母和辅音字母的数量。

```
Enter a string: Programming is fun [Enter]
The number of vowels is 5
The number of consonants is 11
```

## 5.54 (数字的和、平均值和乘积)

编写一个程序，计算名为 numbers.txt 的文件中数字的和、平均值和乘积。

## 5.55 (数学导师)

编写一个程序，显示如示例运行所示的菜单。你可以输入 1、2、3 或 4 来选择加法、减法、乘法或除法测试。测试结束后，菜单会重新显示。你可以选择另一个测试，或输入 5 退出系统。每个测试生成两个随机的一位数字来形成加法、减法、乘法或除法问题。对于减法 number1 – number2，number1 大于或等于 number2。对于除法问题 number1 / number2，number2 不为零。

```
Main menu
1: Addition
2: Subtraction
3: Multiplication
4: Division
5: Exit
Enter a choice: 1 -> Enter
What is 1 + 7? 8 -> Enter
Correct

Main menu
1: Addition
2: Subtraction
3: Multiplication
4: Division
5: Exit
Enter a choice: 1 -> Enter
What is 4 + 0? 5 -> Enter
Your answer is wrong. The correct answer is 4

Main menu
1: Addition
2: Subtraction
3: Multiplication
4: Division
5: Exit
Enter a choice: 4 -> Enter
What is 4 / 5? 1 -> Enter
Your answer is wrong. The correct answer is 0

Main menu
1: Addition
2: Subtraction
3: Multiplication
4: Division
5: Exit
Enter a choice:
```

## 5.56 (角点坐标)

假设一个 n 边正多边形中心位于 (0, 0)，且有一个点位于 3 点钟方向，如图 5.4 所示。编写一个程序，提示用户输入边数、多边形外接圆的半径，并显示多边形上角点的坐标。

![](img/a3e51f581794c1a71fc8822a36605679_228_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_228_1.png)

图 5.4 一个 n 边多边形中心位于 (0, 0)，且有一个点位于 3 点钟方向。

以下是示例运行：

```
Enter the number of the sides: 6 [Enter]
Enter the radius of the bounding circle: 100 [Enter]
The coordinates of the points on the polygon are
(100, 0)
(50.0001, 86.6025)
(-49.9998, 86.6026)
(-100, 0.000265359)
(-50.0003, -86.6024)
(49.9998, -86.6028)
```

![](img/a3e51f581794c1a71fc8822a36605679_229_0.png)

## 5.57 (检查学生 ID)

有些学院对学生 ID 施加某些规则。假设学生 ID 规则如下：

- 学生 ID 必须恰好有十个字符，
- 学生 ID 必须仅由数字和字母组成。
- 学生 ID 必须始终以数字开头。

编写一个程序，提示学生输入学生 ID，如果遵循规则则显示 valid Student ID，否则显示 invalid Student ID。

此页故意留空

## 函数

### 目标

- 使用形式参数定义函数 (§6.2)。
- 定义/调用值返回函数 (§6.3)。
- 定义/调用 void 函数 (§6.4)。
- 按值传递参数 (§6.5)。
- 开发可重用的、模块化的、易读、易调试、易维护的代码 (§6.6)。
- 使用函数重载并理解歧义重载 (§6.7)。
- 使用函数原型声明函数头 (§6.8)。
- 定义带默认参数的函数 (§6.9)。
- 使用内联函数提高短函数的运行效率 (§6.10)。
- 确定局部变量和全局变量的作用域 (§6.11)。
- 按引用传递参数并理解按值传递和按引用传递之间的区别 (§6.12)。
- 声明 const 参数以防止它们被意外修改 (§6.13)。
- 编写一个将十六进制数转换为十进制数的函数 (§6.14)。
- 使用逐步求精设计和实现函数 (§6.15)。

![](img/a3e51f581794c1a71fc8822a36605679_231_0.png)

## 6.1 简介

函数可用于定义可重用代码并组织和简化代码。

假设你需要分别找出 1 到 10、20 到 37 以及 35 到 49 的整数之和。你可以编写如下代码：

```cpp
int sum = 0;
for (int i = 1; i <= 10; i++)
    sum += i;
cout << "Sum from 1 to 10 is " << sum << endl;

sum = 0;
for (int i = 20; i <= 37; i++)
    sum += i;
cout << "Sum from 20 to 37 is " << sum << endl;

sum = 0;
for (int i = 35; i <= 49; i++)
    sum += i;
cout << "Sum from 35 to 49 is " << sum << endl;
```

你可能已经观察到，计算 1 到 10、20 到 37 和 35 到 49 的这些和非常相似，只是起始和结束整数不同。如果我们能只编写一次通用代码并重复使用，那该多好？我们可以通过定义函数并调用它来做到这一点。

前面的代码可以简化如下：

```cpp
int sum(int i1, int i2)
{
    int sum = 0;
    for (int i = i1; i <= i2; i++)
        sum += i;
    return sum;
}

int main()
{
    cout << "Sum from 1 to 10 is " << sum(1, 10) << endl;
    cout << "Sum from 20 to 37 is " << sum(20, 37) << endl;
    cout << "Sum from 35 to 49 is " << sum(35, 49) << endl;

    return 0;
}
```

第 1–8 行定义了名为 sum、带有两个参数 i1 和 i2 的函数。main 函数中的语句调用 sum(1, 10) 来计算 1 到 10 的和，调用 sum(20, 37) 来计算 20 到 37 的和，调用 sum(35, 49) 来计算 35 到 49 的和。

函数是一组用于执行操作的语句的集合。在前面的章节中，你学习过 pow(a, b)、rand()、srand(seed)、time(0) 和 main() 等函数。例如，当你调用 pow(a, b) 函数时，系统实际上会执行函数中的语句并返回结果。在本章中，你将学习如何定义和使用函数，并应用函数抽象来解决复杂问题。

