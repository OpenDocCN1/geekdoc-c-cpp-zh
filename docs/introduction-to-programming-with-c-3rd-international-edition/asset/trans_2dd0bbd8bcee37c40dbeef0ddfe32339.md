

| 质数 | 其各位数字之和 |
|---|---|
| 2 | 2 |
| 3 | 3 |
| ... | ... |
| 11 | 2 |
| ... | ... |

- **6.26（日期和剩余小时）** 编程练习 3.9 显示当前日期和剩余小时。通过使用一个函数来获取一周中的天数和已过去的小时数，简化编程练习 3.9。

- **6.27（数学：近似平方根）** cmath 库中的 sqrt 函数是如何实现的？实现它有几种技术。其中一种技术被称为巴比伦方法。它通过反复使用以下公式进行计算来近似一个数 n 的平方根：nextGuess = (lastGuess + (n / lastGuess)) / 2 当 nextGuess 和 lastGuess 几乎相同时，nextGuess 就是近似平方根。初始猜测可以是任何正值（例如，1）。这个值将作为 lastGuess 的起始值。如果 nextGuess 和 lastGuess 之间的差小于一个非常小的数，例如 0.0001，则可以声称 nextGuess 是 n 的近似平方根。否则，nextGuess 变为 lastGuess，近似过程继续。实现以下返回 n 的平方根的函数：double sqrt(int n)

- *6.28（偶数位或奇数位整数）编写一个函数，使用以下函数头检查整数是偶数位整数还是奇数位整数：int getType(int n) 例如，getType(39) 是偶数位整数，getType(5) 是奇数位整数。编写一个测试程序，提示用户输入一个整数并显示其类型。

- *6.29（偶数位平均值）编写一个函数，返回整数中偶数位数字的平均值，使用以下函数头：double avgOfEvenPlaces(int n) 例如，avgOfEvenPlaces(5856) 返回 7.0，avgOfEvenPlaces(131) 返回 3.0。编写一个测试程序，提示用户输入一个整数并显示该整数偶数位数字的平均值。

## 第 6.12-6.15 节

- *6.30（搜索字符）编写一个函数，在字符串中搜索特定字符，使用以下函数头：void search(const string& s, char& key) 编写一个测试程序，提示用户输入字符串和一个字符，并显示是否找到该字符。

- *6.31（乘以常量值）编写一个带有以下函数头的函数，用常量值乘以三个数：void multiply(double& num1, double& num2, double& num3, int constant) 编写一个测试程序，提示用户输入三个数和一个乘数常量，并显示结果。

## **6.32（代数：求解二次方程）**

二次方程 ax^2 + bx + c = 0 的两个根可以使用以下公式求得：

![](img/ee1edca5e149dc7b6a059a942086b278_283_0.png)

编写一个带有以下函数头的函数：

```
void solveQuadraticEquation(double a, double b, double c,
double& discriminant, double& r1, double& r2)
```

b^2 - 4ac 称为二次方程的判别式。如果判别式小于 0，则方程无根。在这种情况下，忽略 r1 和 r2 中的值。

编写一个测试程序，提示用户输入 a、b 和 c 的值，并根据判别式显示结果。如果判别式大于或等于 0，显示两个根。如果判别式等于 0，显示一个根。否则，显示 "the equation has no roots"。有关示例运行，请参见编程练习 3.1。

## **6.33（代数：求解 2 x 2 一元一次方程组）**

您可以使用克莱姆法则求解以下 2 x 2 一元一次方程组：

![](img/ee1edca5e149dc7b6a059a942086b278_283_1.png)

编写一个带有以下函数头的函数：

```
void solveEquation(double a, double b, double c, double d,
double e, double f, double& x, double& y, bool& isSolvable)
```

如果 ad - bc 为 0，则方程无解，且 isSolvable 应为 false。编写一个程序，提示用户输入 a、b、c、d、e 和 f 并显示结果。如果 ad - bc 为 0，报告 "The equation has no solution."。有关示例运行，请参见编程练习 3.3。

## **6.34（当前日期和时间）**

调用 time(0) 返回自 1970 年 1 月 1 日午夜以来经过的毫秒数。编写一个程序显示日期和时间。示例运行如下：

![](img/ee1edca5e149dc7b6a059a942086b278_283_2.png)

## **6.35（几何：交点）**

假设两条线段相交。第一条线段的两个端点为 (x1, y1) 和 (x2, y2)，第二条线段的两个端点为 (x3, y3) 和 (x4, y4)。编写以下函数，如果两条直线相交，则返回交点：

```
void intersectPoint(double x1, double y1, double x2, double y2,
double x3, double y3, double x4, double y4,
double& x, double& y, bool& isIntersecting)
```

编写一个程序，提示用户输入这四个端点并显示交点。（提示：使用编程练习 6.33 中求解 2 x 2 一元一次方程组的函数。）

```
Enter the endpoints of the first line segment: 2.0 2.0 0 0 [Enter]
Enter the endpoints of the second line segment: 0 2.0 2.0 0 [Enter]
The intersecting point is: (1, 1)
```

```
Enter the endpoints of the first line segment: 2.0 2.0 0 0 [Enter]
Enter the endpoints of the second line segment: 3 3 1 1 [Enter]
The two lines do not cross
```

## 6.36（格式化整数）

编写一个带有以下函数头的函数，以指定宽度格式化正整数：

```
string format(int number, int width)
```

该函数返回一个带有一个或多个前缀 0 的数字字符串。字符串的大小为宽度。例如，format(34, 4) 返回 0034，format(34, 5) 返回 00034。如果数字长于宽度，则函数返回数字的字符串表示形式。例如，format(34, 1) 返回 34。

编写一个测试程序，提示用户输入一个数字及其宽度，并显示调用 format(number, width) 返回的字符串。

## **6.37（财务：信用卡号码验证）**

信用卡号码遵循某些模式。信用卡号码必须有 13 到 16 位数字。号码必须以下列数字开头：

- 4 表示 Visa 卡
- 5 表示 MasterCard 卡
- 37 表示 American Express 卡
- 6 表示 Discover 卡

1954 年，IBM 的 Hans Luhn 提出了一种验证信用卡号码的算法。该算法有助于确定卡号是否正确输入或被扫描仪正确扫描。几乎所有信用卡号码都是遵循此有效性检查生成的，通常称为 Luhn 检查或 Mod 10 检查。它可以描述如下。（为示例，考虑卡号 4388576018402626。）

- 1. 从右到左将每第二位数字翻倍。如果将某位数字翻倍后得到一个两位数，则将这两位数字相加得到一个一位数。

![](img/ee1edca5e149dc7b6a059a942086b278_284_0.png)

- 2. 现在将步骤 1 中所有的一位数字相加。
- 4 + 4 + 8 + 2 + 3 + 1 + 7 + 8 + 7 = 37

- 3. 将卡号中从右到左的奇数位上的所有数字相加。
- 6 + 6 + 0 + 8 + 0 + 7 + 8 + 3 = 38

- 4. 将步骤 2 和步骤 3 的结果相加。
- 37 + 38 = 75

- 5. 如果步骤 4 的结果能被 10 整除，则卡号有效；否则，无效。例如，号码 4388576018402626 无效，但号码 4388576018410707 有效。

编写一个程序，提示用户以字符串形式输入信用卡号码。显示该号码是否有效。设计程序以使用以下函数：

```
// Return true if the card number is valid
bool isValid(const string& cardNumber)
// Get the result from Step 2
int sumOfDoubleEvenPlace(const string& cardNumber)
// Return this number if it is a single digit, otherwise,
// return the sum of the two digits
int getDigit(int number)
// Return sum of odd-place digits in the number
int sumOfOddPlace(const string& cardNumber)
// Return true if substr is the prefix for cardNumber
bool startsWith(const string& cardNumber, const string& substr)
```

## **6.38（十进制转八进制）**

编写一个函数，将十进制数解析为八进制数。函数头如下：

```
int dec2Octal(const int& decimal)
```

编写一个测试程序，提示用户输入一个十进制数，使用 dec2Octal 函数将其解析为等效的八进制数并显示该八进制数。

## **6.39（八进制转十进制）**

编写一个函数，从八进制数返回十进制数。函数头如下：

```
int octal2Dec(const int& octalNumber)
```

例如，八进制数 345 为 229（3 x 8^2 + 4 x 8^1 + 5 x 8^0 = 229）。因此，octal2Dec("345") 返回 229。编写一个测试程序，提示用户输入一个八进制数并显示其等效的十进制值。

## **6.40（二进制转八进制）**

编写一个函数，从二进制数返回八进制数。函数头如下：

```
int bin2Octal(const string& binaryString)
```

编写一个测试程序，提示用户以字符串形式输入一个二进制数，并显示相应的八进制值（作为字符串）。

## **6.41（八进制转二进制）**

编写一个函数，从八进制数返回二进制字符串。函数头如下：

```
string octal2Binary(const int& octalNumber)
```

编写一个测试程序，提示用户输入一个八进制数，使用 octal2Binary 函数将其解析为等效的二进制字符串并显示该二进制字符串。

