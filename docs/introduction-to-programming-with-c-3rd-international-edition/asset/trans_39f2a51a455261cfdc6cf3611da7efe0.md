
## *6.6 (显示模式) 编写一个函数来显示如下图案：

```
*****************
*****************
*****************
...
```

函数头是

```
void displayPattern(int n)
```

## *6.7 (金融应用：计算未来投资价值) 编写一个函数，在给定利率下计算指定年数的未来投资价值。未来投资使用编程练习 2.23 中的公式确定。

使用以下函数头：

```
double futureInvestmentValue(
double investmentAmount, double monthlyInterestRate, int years)
```

例如，futureInvestmentValue(10000, 0.05/12, 5) 返回 12833.59。

编写一个测试程序，提示用户输入投资金额（例如，1000）和利率（例如，9%），并打印一个表格，显示 1 到 30 年的未来价值，如下所示：

![](img/ee1edca5e149dc7b6a059a942086b278_277_0.png)

## 6.8 (毫米与英寸之间的转换) 编写以下两个函数：

```
// Convert from millimeters to inches
double millimetersToInches(double millimeters)
// Convert from inches to millimeters
double inchesToMillimeters(double inches)
```

转换公式为

```
millimeter = 0.39 * inches
```

编写一个测试程序，调用这些函数以显示以下表格：

| 毫米 | 英寸 | | 英寸 | 毫米 |
|---|---|---|---|---|
| 2 | 0.078 | | 1 | 55.574 |
| 4 | 0.156 | | 2 | 81.967 |
| ... | | | | |
| 98 | 3.822 | | 49 | 1256.41 |
| 100 | 3.900 | | 50 | 1282.05 |

## 6.9 (磅与盎司之间的转换) 编写以下两个函数：

```
// Convert from pounds to ounces
double poundsToOunces(double pounds)

// Convert from ounces to pounds
double ouncesToPounds(double ounces)
```

转换公式为

```
pound = 16 * ounces
ounce = 0.0625 * pound
```

编写一个测试程序，调用这些函数以显示以下表格：

| 磅 | 盎司 | | 盎司 | 磅 |
| :--- | :--- | :--- | :--- | :--- |
| 11 | 176 | | 1 | 0.0625 |
| 12 | 192 | | 2 | 0.125 |
| .. | .. | | .. | .. |
| 19 | 304 | | 9 | 0.5625 |
| 20 | 320 | | 10 | 0.625 |

## 6.10 (金融应用：计算每件利润) 使用编程练习 5.39 中的方案，编写一个计算每件利润的函数。函数头为：

```
double computeProfitPerItem(double quantity)
```

编写一个测试程序，显示以下表格：

| 数量 | 每件利润（美元） |
| :--- | :--- |
| 1000 | 1000 |
| 2000 | 3000 |
| .. | .. |
| 9000 | 29000 |
| 10000 | 34000 |

## 6.11 (显示 ASCII 值) 编写一个函数，使用以下头打印字符的 ASCII 值：

```
void printASCII(char ch1, char ch2, int numberPerLine)
```

该函数打印 ch1 和 ch2 之间字符的 ASCII 值，每行指定数量的字符。编写一个测试程序，从 'a' 到 'm' 每行打印 6 个 ASCII 值。

## *6.12 (求级数) 编写一个函数来计算以下级数：

```
f(n) = \frac{1}{3} + \frac{1}{8} + \frac{1}{15} \cdots + \frac{1}{n(n + 2)}
```

编写一个测试程序，显示以下表格：

| n | f(n) |
| :--- | :--- |
| 2 | 0.458333 |
| 4 | 0.566667 |
| .. | .. |
| 12 | 0.675824 |
| 14 | 0.685417 |

## *6.13 (估计 \(\pi\)) 可以使用以下级数计算 \(\pi\)：

\( f(n) = \sqrt{6 * \left(1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \frac{1}{25} + \dots + \frac{1}{n^2}\right)} \)

编写一个函数，对于给定的 n 返回 f(n)，并编写一个测试程序，显示以下表格：

| n | f(n) |
|---|---|
| 2 | 2.73861 |
| 4 | 2.92261 |
| 6 | 2.99138 |
| 8 | 3.0273 |
| 10 | 3.04936 |
| 12 | 3.06429 |
| 14 | 3.07506 |
| 16 | 3.08319 |
| 18 | 3.08956 |
| 20 | 3.09467 |

## *6.14 (金融应用：打印税表) 清单 3.3，ComputeTax.cpp，是一个计算税金的程序。使用以下头编写一个计算税金的函数：

```
double computeTax(int status, double taxableIncome)
```

使用此函数编写一个程序，为所有四种状态打印应税收入从 50,000 美元到 60,000 美元、间隔为 50 美元的税表，如下所示：

| 应税收入 | 单身 | 已婚联合或符合条件的鳏夫/寡妇 | 已婚单独 | 户主 |
|---|---|---|---|---|
| 50000 | 8688 | 6665 | 8688 | 7352 |
| 50050 | 8700 | 6673 | 8700 | 7365 |
| ... | ... | ... | ... | ... |
| 59950 | 11175 | 8158 | 11175 | 9840 |
| 60000 | 11188 | 8165 | 11188 | 9852 |

## *6.15 (二月的天数) 编写一个函数，使用以下头返回二月的天数：

```
int numberOfDaysInFebruary(int year)
```

编写一个测试程序，显示从 1985 年、... 到 1983 年二月的天数。

## *6.16 (显示 0 和 1 的矩阵) 编写一个函数，使用以下头显示一个 n×n 矩阵：

```
void printMatrix(int n)
```

每个元素是 0 或 1，随机生成。编写一个测试程序，提示用户输入 n 并显示一个 n×n 矩阵。示例运行如下：

```
Enter n: 3 <Enter>
0 1 0
0 0 0
1 1 1
```

![](img/ee1edca5e149dc7b6a059a942086b278_279_0.png)

## 6.17 (等边三角形验证与周长) 实现以下两个函数：

```
// Returns true if all the sides of the triangle
// are same.
bool isValid(double side1, double side2, double side3)
```

```
// Returns the perimeter of an equilateral triangle.
double perimeter(double side1)
```

计算周长的公式为 perimeter = 3 * side。编写一个测试程序，读取三角形的三条边，如果输入有效则计算周长。否则，显示输入无效。

## 6.18 (修改 gcd 函数) 清单 6.4，GreatestCommonDivisorFunction.cpp，提供了用于计算两个数最大公约数的 gcd(int n1, int n2) 函数。修改此函数以计算两个数的最小公倍数 (LCM)。

## **6.19 (反转阿姆斯特朗数) 编写一个测试程序，提示用户输入一个整数并检查它是否是阿姆斯特朗整数。如果是阿姆斯特朗数，程序将反转整数的数字并检查反转后的整数是否也是阿姆斯特朗数。否则，显示用户输入的整数不是阿姆斯特朗数。**

## **6.20 (几何：点的位置) 编程练习 3.29 展示了如何测试点是否在有向线的左侧、右侧或同一直线上。编写以下函数：**

```
/** Return true if point (x2, y2) is on the left side of * the directed line from (x0, y0) to (x1, y1) */
bool leftOfTheLine(double x0, double y0, double x1, double y1, double x2, double y2)
```

```
/** Return true if point (x2, y2) is on the same * line from (x0, y0) to (x1, y1) */
bool onTheSameLine(double x0, double y0, double x1, double y1, double x2, double y2)
```

```
/** Return true if point (x2, y2) is on the * line segment from (x0, y0) to (x1, y1) */
bool onTheLineSegment(double x0, double y0, double x1, double y1, double x2, double y2)
```

编写一个程序，提示用户输入 p0、p1 和 p2 的三个点，并显示 p2 是在 p0 到 p1 的直线左侧、右侧、同一直线上，还是在线段上。以下是一些示例运行：

![](img/ee1edca5e149dc7b6a059a942086b278_280_0.png)

![](img/ee1edca5e149dc7b6a059a942086b278_280_1.png)

![](img/ee1edca5e149dc7b6a059a942086b278_280_2.png)

```
Enter three points for p0, p1, and p2: 1 1 2 2 1 -1 <Enter>
(1.0, -1.0) is on the right side of the line
from (1.0, 1.0) to (2.0, 2.0)
```

![](img/ee1edca5e149dc7b6a059a942086b278_281_0.png)

## **6.21 (偶数回文数)** 如果一个数的反转与其本身相同，则该数是回文数。偶数回文数是既是偶数又是回文数的数。编写一个程序，显示前 50 个偶数回文数。每行显示 5 个数字并正确对齐数字，如下所示：

| 2 | 4 | 6 | 8 | 22 |
|---|---|---|---|---|
| 44 | 66 | 88 | 202 | 212 |
| ... | ... | ... | ... | ... |

## **6.22 (游戏：骰宝)** 骰宝是在赌场中流行的骰子游戏。按以下方式编写一个程序来玩该游戏的变体：掷两个骰子。每个骰子有六个面，分别表示值 1、2、... 和 6。检查两个骰子的和。如果和是 2、3 或 12（称为骰宝），则你输；如果和是 7 或 11（称为自然），则你赢；如果和是另一个值（即 4、5、6、8、9 或 10），则确定一个点数。继续掷骰子，直到掷出 7（你输）或相同的点数（你赢）。你的程序充当单个玩家。以下是一些示例运行：

```
You rolled 5 + 6 = 11
You win
```

![](img/ee1edca5e149dc7b6a059a942086b278_281_1.png)

```
You rolled 1 + 2 = 3
You lose
```

![](img/ee1edca5e149dc7b6a059a942086b278_281_2.png)

```
You rolled 4 + 4 = 8
point is 8
You rolled 6 + 2 = 8
You win
```

![](img/ee1edca5e149dc7b6a059a942086b278_281_3.png)

```
You rolled 3 + 2 = 5
point is 5
You rolled 2 + 5 = 7
You lose
```

![](img/ee1edca5e149dc7b6a059a942086b278_281_4.png)

## **6.23 (逆素数)** 逆素数（素数的逆序拼写）是一个非回文素数，其反转也是素数。例如，17 是素数，71 也是素数。因此，17 和 71 是逆素数。编写一个程序，显示前 100 个逆素数。每行显示 10 个数字并正确对齐数字，如下所示：

![](img/ee1edca5e149dc7b6a059a942086b278_281_5.png)

| 13 | 17 | 31 | 37 | 71 | 73 | 79 | 97 | 107 | 113 |
|---|---|---|---|---|---|---|---|---|---|
| 149 | 157 | 167 | 179 | 199 | 311 | 337 | 347 | 359 | 389 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

## **6.24 (游戏：骰宝的赢输比)** 修改编程练习 6.22，运行 5000 次并显示赢输比。

## **6.25 (加法素数)** 如果一个素数的各位数字之和也是素数，则该素数称为加法素数。编写一个程序，找出前 25 个加法素数，并按以下格式显示输出：
