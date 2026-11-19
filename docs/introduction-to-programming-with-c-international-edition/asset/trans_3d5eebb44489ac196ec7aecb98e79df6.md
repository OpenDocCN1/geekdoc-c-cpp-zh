

```
25 cout << "The grade is ";
26 printGrade(score);
27
28 return 0;
29 }
```

![](img/a3e51f581794c1a71fc8822a36605679_237_0.png)

printGrade 函数是一个 void 函数。它不返回任何值。对 void 函数的调用必须是一条语句。因此，它在 main 函数的第 26 行作为一条语句被调用。与任何 C++ 语句一样，它以分号结尾。

为了查看 void 函数和返回值函数之间的差异，让我们重新设计 printGrade 函数以返回一个值。我们将返回等级的新函数（如清单 6.3 所示）命名为 getGrade。

### 清单 6.3 TestReturnGradeFunction.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 // Return the grade for the score
5 char getGrade(double score)
6 {
7 if (score >= 90.0)
8 return 'A';
9 else if (score >= 80.0)
10 return 'B';
11 else if (score >= 70.0)
12 return 'C';
13 else if (score >= 60.0)
14 return 'D';
15 else
16 return 'F';
17 }
18
19 int main()
20 {
21 cout << "Enter a score: ";
22 double score;
23 cin >> score;
24
25 cout << "The grade is ";
26 cout << getGrade(score) << endl;
27
28 return 0;
29 }
```

![](img/a3e51f581794c1a71fc8822a36605679_237_1.png)

在第 5–17 行定义的 getGrade 函数根据数值分数返回一个字符等级。调用者在第 26 行调用此函数。

getGrade 函数可以在任何可能出现字符的地方由调用者调用。printGrade 函数不返回任何值。它必须作为一条语句被调用。

![](img/a3e51f581794c1a71fc8822a36605679_238_0.png)

### 注意

void 函数不需要 return 语句，但可以使用它来终止函数并将控制权返回给函数的调用者。语法很简单

```
return;
```

这种情况很少见，但在 void 函数中有时有助于绕过正常的控制流。例如，以下代码在分数无效时使用 return 语句来终止函数。

```
// Print grade for the score
void printGrade(double score)
{
    if (score < 0 || score > 100)
    {
        cout << "Invalid score";
        return;
    }

    if (score >= 90.0)
        cout << "A";
    else if (score >= 80.0)
        cout << "B";
    else if (score >= 70.0)
        cout << "C";
    else if (score >= 60.0)
        cout << "D";
    else
        cout << "F";
}
```

![](img/a3e51f581794c1a71fc8822a36605679_238_1.png)

### 注意

如果发生异常情况，您可能需要偶尔从函数中立即终止程序。可以通过调用 cstdlib 头文件中定义的 exit(int) 函数来实现。您可以传递任何整数来调用此函数以指示程序中的错误。例如，以下函数在向函数传递无效分数时终止程序。

```
// Print grade for the score
void printGrade(double score)
{
    if (score < 0 || score > 100)
    {
        cout << "Invalid score" << endl;
        exit(1);
    }

    if (score >= 90.0)
        cout << "A";
    else if (score >= 80.0)
        cout << "B";
    else if (score >= 70.0)
        cout << "C";
    else if (score >= 60.0)
        cout << "D";
    else
        cout << "F";
}
```

- 6.1 使用函数有什么好处？
- 6.2 如何定义函数？如何调用函数？
- 6.3 如何使用条件表达式简化清单 6.1 中的 max 函数？
- 6.4 判断正误？对返回类型为 void 的函数的调用本身始终是一条语句，但对返回值函数的调用本身不能作为一条语句。

- 6.5 main 函数的返回类型是什么？
- 6.6 在返回值函数中不编写 return 语句会有什么问题？可以在 void 函数中有 return 语句吗？以下函数中的 return 语句会导致语法错误吗？

```
void p(double x, double y)
{
    cout << x << " " << y << endl;
    return x + y;
}
```

- 6.7 定义参数、实参和函数签名这几个术语。
- 6.8 为以下函数编写函数头（不包括函数体）：
  - a. 给定销售额和佣金率，返回销售佣金。
  - b. 给定月份和年份，显示一个月的日历。
  - c. 返回一个数的平方根。
  - d. 测试一个数是否为偶数，如果是则返回 true。
  - e. 显示一条消息指定的次数。
  - f. 给定贷款金额、年数和年利率，返回每月还款额。
  - g. 给定一个小写字母，返回相应的大写字母。

- 6.9 找出并更正以下程序中的错误：

```
int function1(int n)
{
    cout << n;
}
function2(int n, m)
{
    n += m;
}
function1(3.4);
```

## 6.5 按值传递实参

默认情况下，调用函数时，实参按值传递给形参。

函数的威力在于其能够使用参数。您可以使用 max 来查找任意两个 int 值中的最大值。调用函数时，需要提供实参，这些实参必须按照函数签名中各自形参的相同顺序给出。这称为参数顺序关联。例如，以下函数打印一个字符 n 次：

```
void nPrint(char ch, int n)
{
    for (int i = 0; i < n; i++)
        cout << ch;
}
```

您可以使用 nPrint('a', 3) 打印三次 'a'。nPrint('a', 3) 语句将实际 char 参数 'a' 传递给形参 ch；将 3 传递给 n；并打印三次 'a'。然而，语句 nPrint(3, 'a') 含义不同。它将 3 传递给 ch，将 'a' 传递给 n。

![](img/a3e51f581794c1a71fc8822a36605679_240_0.png)

## 6.10 实参可以与形参同名吗？

## 6.11 找出并更正以下程序中的错误：

```
1  void nPrintln(string message, int n)
2  {
3      int n = 1;
4      for (int i = 0; i < n; i++)
5          cout << message << endl;
6  }
7
8  int main()
9  {
10     nPrintln(5, "Welcome to C++!");
11 }
```

## 6.6 模块化代码

模块化使代码易于维护和调试，并使代码可重用。

![](img/a3e51f581794c1a71fc8822a36605679_240_1.png)

函数可用于减少冗余代码并实现代码重用。函数还可用于模块化代码并提高程序质量。

清单 5.10 GreatestCommonDivisor.cpp 提供了一个程序，提示用户输入两个整数并显示它们的最大公约数。您可以使用函数重写该程序，如清单 6.4 所示。

![](img/a3e51f581794c1a71fc8822a36605679_240_2.png)

### 清单 6.4 GreatestCommonDivisorFunction.cpp

```
1  #include <iostream>
2  using namespace std;
3
4  // Return the gcd of two integers
5  int gcd(int n1, int n2)
6  {
7      int gcd = 1; // Initial gcd is 1
8      int k = 2;   // Possible gcd
9
10     while (k < n1 && k < n2)
11     {
12         if (n1 % k == 0 && n2 % k == 0)
13             gcd = k; // Update gcd
14         k++;
15     }
16
17     return gcd; // Return gcd
18 }
19 int main()
20 {
21     // Prompt the user to enter two integers
22     cout << "Enter first integer: ";
23     int n1;
24     cin >> n1;
25
26     cout << "Enter second integer: ";
27     int n2;
28     cin >> n2;
29
30     cout << "The greatest common divisor for " << n1 <<
31         " and " << n2 << " is " << gcd(n1, n2) << endl;
32
33     return 0;
34 }
```

![](img/a3e51f581794c1a71fc8822a36605679_241_0.png)

通过将获取 GCD 的代码封装在函数中，该程序有以下几个优点：

- 1. 它将计算 GCD 的问题与 `main` 函数中的其余代码隔离开来。因此，逻辑变得清晰，程序更易于阅读。
- 2. 如果计算 GCD 时出现错误，它们将局限在 `gcd` 函数中，从而缩小了调试范围。
- 3. `gcd` 函数现在可以被其他程序重用。

清单 6.5 将代码模块化的概念应用于改进清单 5.17 PrimeNumber.cpp。该程序定义了两个新函数 `isPrime` 和 `printPrimeNumbers`。`isPrime` 函数检查一个数是否为质数，而 `printPrimeNumbers` 函数打印质数。

### 清单 6.5 PrimeNumberFunction.cpp

```
1 #include <iostream>
2 #include <cmath>
3 using namespace std;
4
5 // Check whether number is prime
6 bool isPrime(int number)
7 {
8   for (int divisor = 2; divisor <= number / 2; divisor++)
9   {
10     if (number % divisor == 0)
11     {
12       // If true, number is not prime
13       return false; // number is not a prime
14     }
15   }
16
17   return true; // number is prime
18 }
```

