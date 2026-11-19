

```cpp
while (k <= n1 && k <= n2)
{
    if (n1 % k == 0 && n2 % k == 0)
    {
        gcd = k; // Update gcd
        k++; // Next possible gcd
    }
}
// After the loop, gcd is the greatest common divisor for n1 and n2
```

清单 5.10 展示了提示用户输入两个正整数并查找其最大公约数的程序。

### 清单 5.10 GreatestCommonDivisor.cpp

```cpp
#include <iostream>
using namespace std;

int main()
{
    // Prompt the user to enter two integers
    cout << "Enter first integer: ";
    int n1;
    cin >> n1;

    cout << "Enter second integer: ";
    int n2;
    cin >> n2;

    int gcd = 1;
    int k = 2;

    while (k <= n1 && k <= n2)
    {
        if (n1 % k == 0 && n2 % k == 0)
        {
            gcd = k;
            k++;
        }
    }

    cout << "The greatest common divisor for " << n1 << " and "
         << n2 << " is " << gcd << endl;

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_204_0.png)

你会如何编写这个程序？你会立即开始写代码吗？不。在输入之前思考很重要。思考使你能够在编写代码之前为问题生成一个逻辑解决方案。一旦你有了逻辑解决方案，就输入代码将解决方案转换为程序。转换不是唯一的。例如，你可以使用 for 循环来重写代码，如下所示：

```cpp
for (int k = 2; k <= n1 && k <= n2; k++)
{
    if (n1 % k == 0 && n2 % k == 0)
        gcd = k;
}
```

一个问题通常有多种解决方案，最大公约数问题可以用多种方法解决。编程练习 5.16 提出了另一种解决方案。更高效的解决方案是使用经典的欧几里得算法（有关更多信息，请参见 www.cut-the-knot.org/blue/Euclid.html）。

你可能会认为一个数 n1 的约数不能大于 n1 / 2，这促使你尝试使用以下循环来改进程序：

```cpp
for (int k = 2; k <= n1 / 2 && k <= n2 / 2; k++)
{
    if (n1 % k == 0 && n2 % k == 0)
        gcd = k;
}
```

此修订是错误的。你能找到原因吗？答案请参见检查点 5.23。

## 5.8.2 案例研究：预测未来学费

假设某大学今年的学费为 10,000 美元，学费每年增加 7%。需要多少年学费才会翻倍？在编写程序解决此问题之前，首先考虑如何手动解决。第二年的学费是第一年学费乘以 1.07。未来某年的学费是其前一年学费乘以 1.07。因此，每年的学费可以按以下方式计算：

```cpp
double tuition = 10000; int year = 0; // Year 0
tuition = tuition * 1.07; year++; // Year 1
tuition = tuition * 1.07; year++; // Year 2
tuition = tuition * 1.07; year++; // Year 3
...
```

继续计算新一年的学费，直到其至少为 20000。到那时你就会知道学费翻倍需要多少年。你现在可以将逻辑转换为以下循环：

```cpp
double tuition = 10000; // Year 0
int year = 0;
while (tuition < 20000)
{
    tuition = tuition * 1.07;
    year++;
}
```

完整程序如清单 5.11 所示。

### 清单 5.11 FutureTuition.cpp

```cpp
1 #include <iostream>
2 #include <cmath>
3 using namespace std;
4
5 int main()
6 {
7   double tuition = 10000; // Year 1
8   int year = 1;
9   while (tuition < 20000)
10  {
11    tuition = tuition * 1.07;
12    year++;
13  }
14     cout << "Tuition will be doubled in " << year << " years" << endl;
15     cout << setprecision(2) << fixed << showpoint <<
16         "Tuition will be $" << tuition << " in "
17         << year << " years" << endl;
18
19     return 0;
20 }
```

![](img/a3e51f581794c1a71fc8822a36605679_206_0.png)

while 循环（第 9-13 行）用于反复计算新一年的学费。当学费大于或等于 20000 时，循环终止。

## 5.8.3 案例研究：蒙特卡洛模拟

蒙特卡洛模拟使用随机数和概率来解决问题。这种方法在计算数学、物理学、化学和金融领域有广泛的应用。本节给出了使用蒙特卡洛模拟估算 \(\pi\) 的示例。

要使用蒙特卡洛方法估算 \(\pi\)，请绘制一个圆及其外接正方形，如下所示：

![](img/a3e51f581794c1a71fc8822a36605679_206_1.png)

假设圆的半径为 1。因此，圆的面积是 \(\pi\)，正方形的面积是 4。在正方形中随机生成一个点。该点落在圆内的概率是 circleArea / squareArea = \(\pi\) / 4。编写一个程序，在正方形中随机生成 1,000,000 个点，并让 numberOfHits 表示落在圆内的点数。因此，numberOfHits 约为 1000000 * (\(\pi\) / 4)。\(\pi\) 可近似为 4 * numberOfHits / 1000000。完整程序如清单 5.12 所示。

### 清单 5.12 MonteCarloSimulation.cpp

```cpp
1 #include <iostream>
2 #include <cstdlib>
3 #include <ctime>
4
5 using namespace std;
6
7 int main()
8 {
9     const int NUMBER_OF_TRIALS = 1000000;
10   int numberOfHits = 0;
11   srand(time(0));
12
13   for (int i = 0; i < NUMBER_OF_TRIALS; i++)
14   {
15       double x = rand() * 2.0 / RAND_MAX - 1;
16       double y = rand() * 2.0 / RAND_MAX - 1;
17       if (x * x + y * y <= 1)
18           numberOfHits++;
19   }
20   double pi = 4.0 * numberOfHits / NUMBER_OF_TRIALS;
21   cout << "PI is " << pi << endl;
22   return 0;
23 }
```

```
PI is 3.14124
```

该程序在第 14–15 行反复在正方形中生成随机点 (x, y)。请注意，RAND_MAX 是调用 rand() 函数可能返回的最大数。因此，rand() * 1.0 / RAND_MAX 是 0.0 到 1.0 之间的随机数，2.0 * rand() / RAND_MAX 是 0.0 到 2.0 之间的随机数。因此，2.0 * rand() / RAND_MAX - 1 是 -1.0 到 1.0 之间的随机数。如果 x^2 + y^2 <= 1，则该点在圆内，numberOfHits 加 1。pi 约为 4 * numberOfHits / NUMBER_OF_TRIALS（第 20 行）。

## 5.8.4 案例研究：将十进制转换为十六进制

十六进制常用于计算机系统编程（有关数制介绍，请参见附录 D）。如何将十进制数转换为十六进制数？将十进制数 d 转换为十六进制数，即找到十六进制数字 hn, hn-1, hn-2, ..., h2, h1 和 h0，使得

d = hn × 16^n + hn-1 × 16^(n-1) + ... + h2 × 16^2 + h1 × 16^1 + h0 × 16^0

这些十六进制数字可以通过不断将 d 除以 16 直到商为 0 来找到。余数分别是 h0, h1, h2, ..., hn-2, hn-1 和 hn。十六进制数字包括十进制数字 0、1、2、3、4、5、6、7、8 和 9，以及 A（十进制值为 10）、B（十进制值为 11）、C（12）、D（13）、E（14）和 F（15）。

例如，十进制数 123 是十六进制的 7B。转换过程如下。将 123 除以 16。余数是 11（十六进制中的 B），商是 7。继续将 7 除以 16。余数是 7，商是 0。因此，7B 是 123 的十六进制数。

![](img/a3e51f581794c1a71fc8822a36605679_207_0.png)

清单 5.13 提供了一个程序，提示用户输入十进制数并将其转换为字符串形式的十六进制数。

### 清单 5.13 Dec2Hex.cpp

```cpp
#include <iostream>
#include <string>
3 using namespace std;
4
5 int main()
6 {
7 // Prompt the user to enter a decimal integer
8 cout << "Enter a decimal number: ";
9 int decimal;
10 cin >> decimal;
11
12 // Convert decimal to hex
13 string hex = "";
14
15 while (decimal != 0)
16 {
17 int hexValue = decimal % 16;
18
19 // Convert a decimal value to a hex digit
20 char hexChar = (hexValue <= 9 && hexValue >= 0) ?
21 static_cast<char>(hexValue + '0') :
22 static_cast<char>(hexValue - 10 + 'A');
23
24 hex = hexChar + hex;
25 decimal = decimal / 16;
26 }
27
28 cout << "The hex number is " << hex << endl;
29
30 return 0;
31 }
```

![](img/a3e51f581794c1a71fc8822a36605679_208_0.png)

| 行号 | 十进制数 | 十六进制数 | 十六进制值 | 十六进制字符 |
| :--- | :--- | :--- | :--- | :--- |
| 13 | 1234 | "" | | |
| 17 | | | 2 | |
| 24 | | "2" | | 2 |
| 25 | 77 | | | |
| 17 | | | 13 | |
| 24 | | "D2" | | D |
| 25 | 4 | | | |
| 17 | | | 4 | |
| 24 | | "4D2" | | 4 |
| 25 | 0 | | | |

该程序提示用户输入十进制整数（第 10 行），将其转换为字符串形式的十六进制数（第 13-26 行），并显示结果（第 28 行）。要将十进制数转换为十六进制数，程序使用循环不断将十进制数除以 16 并获取其余数（第 17 行）。余数转换为十六进制字符（第 20-22 行）。然后将字符追加到十六进制字符串中（第 24 行）。十六进制字符串最初为空

