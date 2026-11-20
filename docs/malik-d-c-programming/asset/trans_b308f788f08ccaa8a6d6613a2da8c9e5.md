

- 1. 获取 testScore
- 2. 如果 (testScore 大于 highestTestScore)
  - highestTestScore = testScore;
- d. 要打印所有考试成绩与最高分相同的学生的姓名，请将每个学生的考试成绩与最高分进行比较，如果相等，则打印姓名。以下算法可实现此功能。对班级中的每个学生重复以下步骤：
- i. 获取 studentName 和 testScore
- ii. 如果 (testScore 等于 highestTestScore)
  - 打印 studentName

可以使用在 a 到 d 部分中获得的子问题的解决方案，按以下方式设计主算法：

- 1. 使用 a 部分的算法来查找平均考试成绩。
- 2. 使用 b 部分的算法来打印所有分数低于平均考试成绩的学生的姓名。
- 3. 使用 c 部分的算法来查找最高考试成绩。
- 4. 使用 d 部分的算法来打印所有考试成绩与最高分相同的学生的姓名。

## 第 2 章

- 1. a, 假; b, 假; c, 假; d, 真; e, 真; f, 假; g, 真; h, 真; i, 假; j, 真; k, 假
  - c, f
- 3. c, f
- 5. 标识符 quizNo1 和 quizno1 不相同。C++ 区分大小写。quizNo1 的第五个字母是大写 N，而 quizno1 的第五个字符是小写 n。因此，这些标识符不同。
- 7. a. 3
  - b. -0.5
  - c. 7.85714
  - d. 不可能。运算符 % 的两个操作数都必须是整数。因为第一个操作数 x * z 是浮点值，所以该表达式无效。
  - e. 28.5
  - f. 不可能。运算符 % 的两个操作数都必须是整数。因为第二个操作数 z 是浮点值，所以该表达式无效。
  - g. 不可能。运算符 % 的两个操作数都必须是整数。因为第二个操作数 y + z 是浮点值，所以该表达式无效。
  - h. 3.57143
- 9. x = 5, y = 7, z = 4, w = 3, t = 6
- 11. b 和 c 是有效的
- 13. a. 5.0 / 9 * (P - 32)
  - b. 'A'
  - c. grade = "B+";
  - d. str = "seventh edition";
  - e. totalInches = 12 * feet + inches;
  - f. i = i + 1;
  - g. v = 4 / 3 * (3.1416 * r * r * r);
  - h. s = 2 * (3.1416 * r * r) + 2 * (3.1416 * r) * h;
  - i. (a + b) / c * (e - f) = g - h;
  - j. (-b + (b * b - 4 * a * c)) / (2 * a)

- 15. x = 100
  - y = 28
  - z = 28
  - w = 117.3
  - t = 29.25

- 17. a. -40; b. 11.5; c. 17.75; d. 18.7; e. 20; f. 88.25; g. 4.0;

- 19. a 和 c 是正确的。

- 21. a. int num1;
  - b. cout << "Enter two numbers separated by spaces." << endl;
  - c. cin >> num1 >> num2;
  - d. cout << "num1 = " << num1 << " num2 = " << num2 << " * num1 - num2 = " << 2 * num1 - num2 << endl;

```
23. A correct answer is:
#include <iostream>
using namespace std;
const char STAR = '*';
const int PRIME = 71;
int main()
{
    int count, sum;
    double x;
    int newNum; //declare newNum
    count = 1;
    sum = count + PRIME;
    x = 25.67; // * x = 25.67;
    newNum = count * 1 + 2; //newNum = count * ONE + 2;
    sum++; // (x + sum)++;
    sum = sum + count; // sum + count = sum;
    x = x + sum * count; // x = x + sum * COUNT;
    sum += 3; //sum += 3--;
    cout << "count = " << count << ", sum = " << sum
         << ", PRIME = " << PRIME << endl;
    return 0;
}
```

- 25. 变量必须在使用前声明。

- 27. a. x *= 2;
  - b. x += y - 2;
  - c. sum += num;
  - d. z *= x + 2;
  - e. y /= x + 5;

```
a = (b++) + (+b);
c = 2 * a + +(++b);
b = 2 * (++c) - (a++);
```

| a | b | c |
|---|---|---|
| 9 | 7 | und |
| 9 | 8 | 26 |
| 10 | 45 | 27 |

- 31. 用户输入处有阴影。

```
firstNum = 62
Enter three numbers: 35 10.5 27
The numbers you entered are 35, 10.5, and 27
z = 33
Enter grade: B
The letter that follows your grade is: C
```

```
#include <iostream>
#include <string>

using namespace std;

const double X = 13.45;
const int Y = 34;
const char BLANK = ' ';

int main()
{
    string firstName, lastName;
    int num;
    double salary;

    cout << "Enter first name: ";
    cin >> firstName;
    cout << endl;

    cout << "Enter last name: ";
    cin >> lastName;
    cout << endl;

    cout << "Enter a positive integer less than 70: ";
    cin >> num;
    cout << endl;
    salary = num * X;
    cout << "Name: " << firstName << BLANK << lastName << endl;
    cout << "Wages: $" << salary << endl;
    cout << "X = " << X << endl;
    cout << "X + Y = " << X + Y << endl;
    return 0;
}
```

## 第 3 章

- 1. a. 假; b. 真; c. 假; d. 假; e. 假; f. 假; g. 真; h. 假; i. 真; j. 假;
  - k. 真

- 3. a. num1 = 28, num2 = 67, x = 35, y = 0.3
  - b. num1 = 35, num2 = 67, x = 28.3, y = 12.5
  - c. num1 = 67, num2 = 12, x = 35, y = 28.3
  - d. num1 = 35, num2 = 28, x = 0.3, y = 67
  - e. num1 = 35, num2 = 12, x = 28.3, y = 67
  - f. 输入失败：num1 = 28, x = 35，尝试将 .（句点）读入 num2。

- 5. a. 12.8 15 Bill
  - b. 0.8 12 Bill
  - c. 输入失败：尝试将 B 读入 y，y 是 int 变量。x = 12.8, y = 18, 且 name = "Lisa"。y 和 name 的值保持不变。

- 7. cmath
- 9. iomanip
- 11. iomanip
- 13. iostream

- 15. 函数 getline 读取直到到达当前行的末尾。换行符也会被读取，但不会存储在字符串变量中。

- 17. a. name = "Lance Grant", age = 23
  - b. name = "", age > 23

```
19. #include <iostream>
#include <fstream>
using namespace std;

int main()
{
    int num1, num2;
    ifstream infile;
    ofstream outfile;

    infile.open("input.dat");
    outfile.open("output.dat");
    infile >> num1 >> num2;
    outfile << "Sum = " << num1 + num2 << endl;
    infile.close();
    outfile.close();
    return 0;
}
```

- 21. fstream

- 23. a. 与之前相同。
  - b. 文件包含程序生成的输出。
  - c. 文件包含程序生成的输出。旧内容被擦除。
  - d. 程序将准备文件并将输出存储在文件中。

- 25. a. outfile.open("travel.dat ");
  - b. outfile << fixed << showpoint << setprecision(2);
  - c. outfile << day << " " << distance << " " << speed << endl;
  - d. travelTime = distance / speed;
  - e. outfile << travelTime;
  - fstream 和 iomanip。

## 第 4 章

- 1. a. 假; b. 假; c. 假; d. 真; e. 假; f. 假; g. 假; h. 假; i. 假; j. 真; k. 真

- 3. a. 真; b. 假; c. 真; d. 假; e. 真

- 5. a. x = z = 0
  - b. y != z - 9: 0
  - c. x - y == z + 10: 1
  - d. !(z < w): 1
  - e. w - y < x - 2 * z: 0

- 7. a. // -
  - b. 8 12 - 4
  - c. ^;
  - d. ++C
  - e. Amy
  - f. Amy < Bob
  - g. -12
  - h. **

- 9. a. ?\?!
  - b. a b c d
  - c. ##
  - d. Flying Coding

- 11. done 的值为：0

```
13. Omit the semicolon after else. The correct statement is:

if (score > 60)
    cout << "You pass." << endl;
else
    cout << "You fail." << endl;
```

```
15. The correct code is:

if (numOfItemsBought > 10)
    shippingCharges = 0.0;
else if (5 <= numOfItemsBought && numOfItemsBought <= 10)
    shippingCharges = 3.00 * numOfItemsBought;
else if (0 < numOfItemsBought && numOfItemsBought < 5)
    shippingCharges = 7.00 * numOfItemsBought;
```

- 17. 118

```
19. if (sale > 20000)
    bonus = 10.0;
else if (sale > 10000 && sale <= 20000)
    bonus = 0.05;
else
    bonus = 0.0;
```

- 21. a. 输出为：Discount = 10%。if 语句末尾的分号终止了 if 语句。因此 cout 语句不是 if 语句的一部分。无论 if 语句中的表达式求值为真还是假，cout 语句都将执行。

  - b. 输出为：Discount = 10%。if 语句末尾的分号终止了 if 语句。因此 cout 语句不是 if 语句的一部分。无论 if 语句中的表达式求值为真还是假，cout 语句都将执行。

- 23. a. (x >> y) ? z = x - y : z = y - x;

  - b. hours > 40.0 ? wages = 40 * 7.50 + 1.5 * 7.5 * (hours - 40) : wages = hours * 7.50;

  - c. (score >= 60) ? str = "Pass" : str = "Fail";

- 25. a. 40.00
  - b. 40.00
  - c. 55.00

- 27. a. 0   b. 4   c. 10   d. 25

- 29. a. 3   b. -20   c. 3   d. 5

```
31. #include <iostream>

using namespace std;
const int SECRET = 5;

int main()
```

