

{
    int x, y, w, z;

    z = 9;

    if (z > 10)
    {
        x = 12;
        y = 5;
        w = x + y + SECRET;
    }
    else
    {
        x = 12;
        y = 4;
        w = x + y + SECRET;
    }

    cout << "w = " << w << endl;

    return 0;
}

```
33. switch (classStanding)
{
    case 'f':
        dues = 150.00;
        break;
    case 's':
        if (gpa >= 3.75)
            dues = 75.00;
        else
        {
            dues = 120.00;
            break;
        }
    case 'j':
        if (gpa >= 3.75)
            dues = 50.00;
        else
            dues = 100.00;
        break;
    case 'n':
        if (gpa >= 3.75)
            dues = 25.00;
        else
            dues = 75.00;
        break;
    default:
        cout << "Invalid class standing code." << endl;
}
```

## 第 5 章

- 1. a. 真；b. 假；c. 真；d. 假；e. 真；f. 真；g. 真；h. 假
- 3. 13
- 5. if ch > 'Z' 或 ch < 'A'
- 7. Sum = 39
- 9. Sum = 37
- 11. a. 27
   b. 7
   c. 31 60 91 51
   d. 50 93 143 236 379 615 994 1609 2603 4212
- 13. 将 while 循环语句替换为以下内容：
  while (response == 'Y' || response == 'y')
  将 cout 语句替换为：
  cout << num1 << " + " << num2 << " = " << (num1 - num2)
  << endl;
  替换为以下内容：
  cout << num1 << " + " << num2 << " = " << (num1 + num2)
  << endl;
- 15. 5 4 3 2 1
- 17. 0 3 8 15 24
- 19. 循环控制变量：j
  初始化语句：j = 1;
  循环条件：j <= 10;
  更新语句：j++
  更新 s 值的语句：s = s + j * (j - 1);
- 21. -1 1 3 5 7 6
- 23. a. *
  b. 无限循环
  c. 无限循环
  d. ****
  e. *******
  f. ***
- 25. x 和 y 的关系为：3^y = x。
  输出：x = 19683, y = 10

- 27. 0 - 24
  25 - 49
  50 - 74
  75 - 99
  100 - 124
  125 - 149
  150 - 174
  175 - 200

- 29. a. 两者
  b. do ... while
  c. while
  d. while

- 31. 在预测试循环中，在执行循环体之前求解循环条件。在后测试循环中，在执行循环体之后求解循环条件。后测试循环至少执行一次，而预测试循环可能一次都不执行。

```cpp
int num;
do
    cout << "Enter a number less than 20 or greater than 75: ";
    cin >> num;
} while (20 <= num && num <= 75);
```

```cpp
int i = 0, value = 0;
do
{
    if (i % 2 == 0 && i < 10)
        value = value + i * i;
    else if (i % 2 == 0 && i > 10)
        value = value + i;
    else
    {
        value = value - i;
        i = i + 1;
    }
} while (i < 20);
cout << "value = " << value << endl;
```

```cpp
cin >> number;
while (number != -1)
{
    total = total + number;
    cin >> number;
}
cout << endl;
cout << total << endl;
```

- 39. a. number = 1;
   while (number <= 10)
   {
      cout << setw(3) << number;
      number++;
   }
   b. number = 1;
   do
   {
      cout << setw(3) << number;
      number++;
   }
   while (number <= 10);

- 41. a. 29
   b. 8
   c. 8 13 21 34
   d. 28 43 71 114

- 43. -1 0 3 8 15 24

- 45. 12 11 9 7 6 4 2 1

## 第 6 章

- 1. a. 假；b. 真；c. 真；d. 真；e. 假；f. 假；g. 真；h. 假；i. 真；j. 真；
   k. 假；l. 假；m. 假；n. 真

- 3. a. 25 b. 56.38 c. 13.00 d. 9.00 e. 15.44 f. 5.88
   g. 12.00 h. 504.00 i. 13.00 j. 7.00 k. 11.00 l. -8.00
   m. -85.00 n. -243.00 o. 0.00 p. 1.33

- 5. b 和 c

- 7. a、b、c、d、e 均有效。在 f 中，函数调用的第二个实参缺失。
   在 g 和 h 中，函数调用需要多一个实参。

- 9. a. 2; int
   b. 3; double
   c. 4; char
   d. 2; string
   e. 函数 func1 需要 2 个实际参数。这些参数的类型和顺序为：int, double
   f. cout << func1(3, 8.5) << endl;
   g. cout << join("John", "Project Manager") << endl;
   h. cout << static_cast<char>(static_cast<int>
      (func3(4, 3, 17.6, 'A')) + 1) << endl;

```
11. bool isUppercaseLetter(char ch)
{
    if (isupper(ch))
        return true;
    else
        return false;
}
```

- 13. a. (i) 16 (ii) 27
   b. 该函数计算 m^(k-1)，其中 m 和 n 是函数的参数，k = abs(n)。

- 15. a. 385
   b. 该函数计算 1+4+9+16+25+36+49+64+81+100

```
17. double FuncEx17(double x, double y, double z)
{
    return x * pow(y, z);
}
```

- 19. a. 在 void 函数中，return 语句不带任何值，例如 return;
   b. 在 void 函数中，return 语句用于提前退出函数。

- 21. a. 在函数定义的头部声明的变量称为形参。在函数调用中使用的变量或表达式称为实参。
   b. 值参数接收实参数据的副本。引用参数接收实参的地址。
   c. 在函数或块内声明的变量称为局部变量。在所有函数定义之外声明的变量称为全局变量。

```
23. void funcThreeTimes(double x)
{
    cout << fixed << showpoint << setprecision(2);
    cout << 3 * x << endl;
}
```

```
25. void initialize(int& x, double& y, string& str)
{
    x = 0;
    y = 0;
    str = "";
}
```

- 27. 2, 8
   3, 7, 24
   1190, 7, 187
   245157, 1131, 187

```cpp
#include <iostream>
using namespace std;
int secret(int, int);
void func(int x, int& y);
int main()
{
    int num1, num2;
    num1 = 6;
    cout << "Enter a positive integer: ";
    cin >> num2;
    cout << endl;
    cout << secret(num1, num2) << endl;
    num2 = num2 - num1;
    cout << num1 << " " << num2 << endl;
    func(num2, num1);
    cout << num1 << " " << num2 << endl;
    return 0;
}
int secret(int a, int b)
{
    int d;
    d = a + b;
    b = a * d;
    return b;
}
void func (int x, int& y)
{
    int val1, val2;
    val1 = x + y;
    val2 = x * y;
    y = val1 + val2;
    cout << val1 << " " << val2 << endl;
}
```

如果输入为 10，输出为：

```
96
6 4
10 24
34 4
```

```
31. void traceMe(double& x, double y, double& z)
{
    if (x != 0)
        z = sqrt(y) / x;
    else
    {
        cout << "Enter a nonzero number: ";
        cin >> x;
        cout << endl;
    }
    z = floor(pow(y, x));
}
```

- 33. 20 -100
   5 -100

- 35. 11, 3
   16, 2
   19, 3
   24, 2

- 37. a、b、c 和 e 正确。

## 第 7 章

- 1. a: 真；b. 假；c. 真；d. 假；e. 假；f: 真；g: 真；h. 真；i: 假；j: 假；k: 假

- 3. 只有 a 和 c 有效。

```
5. birdType readIn()
{
    string str;
    birdType bird = 0;
    cin >> str;
    if (str == "Peacock")
        bird = PEACOCK;
    else if (str == "Sparrow")
        bird = SPARROW;
    else if (str == "Canary")
        bird = CANARY;
    else if (str == "Parrot")
        bird = PARROT;
    else if (str == "Penguin")
        bird = PENGUIN;
    else if (str == "Ostrich")
        bird = OSTRICH;
    else if (str == "Eagle")
        bird = EAGLE;
    else if (str == "Cardinal")
        bird = CARDINAL;
    else if (str == "Hummingbird")
        bird = HUMMINGBIRD;
    else
        cout << "Invalid bird name." << endl;
        return bird;
}
```

- 7. 由于匿名类型没有名称，你无法将匿名类型作为参数传递给函数，函数也无法返回匿名类型值。此外，一个匿名类型中使用的值可以在另一个匿名类型中使用，但这些类型的变量被不同对待。

- 9. 第 2 行的语句应为：
   using namespace std; //第 2 行

- 11. 第 2 行的语句应为：
   using namespace std; //第 2 行

- 13. 要么在函数 main 之前包含以下语句：
   using namespace aaa;
   要么在 main 中分别将标识符 x 和 y 引用为 aaa::x 和 aaa::y。

- 15. a. Hello There
   b. Diamond Doll
   c. C++ Java

- 17. Regular exercise
   Regular exercise and low fat diet
   33
   8
   8
   health insurance
   insurance
   Regular exercise can reduce health insurance $$$$.
   Social Media!!
   14
   Social Media!!

## 第 8 章

- 1. a. 真；b. 真；c. 真；d. 假；e. 假；f. 假；g. 假；h. 假；i. 真；j. 假；k. 假；l. 假

- 3. a. 此声明正确。
   b. 数组大小必须为正数。正确答案为：int testScores[10];
   c. 此声明正确。
   d. 数组大小必须为正整数，而非范围。正确答案为：
   int list[100][100];

