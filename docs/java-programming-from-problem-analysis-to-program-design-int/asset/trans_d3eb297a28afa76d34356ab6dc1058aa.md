
此语句会导致出现以下输入对话框，允许用户输入分数。

![](img/385f0ac1812333f7bf8ea10e955cbe13_1039_0.png)

图 E-1 第 3 章 练习 15

```java
JOptionPane.showMessageDialog(null,
    "Current Temperature: 70 degrees",
    "Temperature",
    JOptionPane.QUESTION_MESSAGE);
```

```java
x = console.nextInt();
ch = console.next().charAt(0);
y = console.nextInt();
```

java.io

```java
acctNumber = infile.nextInt();
accountType = infile.next();
balance = infile.nextDouble();
```

- a. 与之前相同。
- b. 文件包含程序生成的输出。
- c. 文件包含程序生成的输出。旧内容将被擦除。
- d. 程序将准备文件并将输出存储在文件中。

## 第 4 章

- a. 正确；b. 错误；c. 错误；d. 错误；e. 错误；f. 错误；g. 错误；h. 错误；i. 正确

- a. 真；b. 假；c. 真；d. 真；e. 真

100 200 0

在 else 后省略分号：

```java
if (score >= 60)
    System.out.println("You pass.");
else
    System.out.println("You fail.");
```

- 9. 31
- 11. 13

```java
13. if (0 < overSpeed && overSpeed <= 5)
    fine = 20.00;
else if (5 < overSpeed && overSpeed <= 10)
    fine = 75.00;
else if (10 < overSpeed && overSpeed <= 15)
    fine = 150.00;
else if (overSpeed > 15)
    fine = 150.00 + 20.00 * (overSpeed - 15);
```

- 15. a. i. 输出为：Grade is C。if 语句执行后 score 的值为 70。
    ii. 语句 ii 中的表达式 score = 70 将导致语法错误。
  b. i. 无输出。if 语句执行后 score 的值为 80。
    ii. 语句 ii 中的表达式 score = 70 将导致语法错误。

```java
17. a. if (x < 5)
    y = 10;
else
    y = 20;
b. if (fuel > 10)
    drive = 150;
else
    drive = 30;
c. if (booksBought > 3)
    discount = 0.15;
else
    discount = 0.0;
```

19. a 无效：表达式 n <= 2 的求结果是布尔值，不是整型。switch 表达式中的表达式必须求结果为整型值。b 无效：case 值不能出现多次。c 和 d 有效。

- 21. 7

```java
23. There is more than one answer. One possible answer is:
import java.util.*;
public class Errors
{
    static Scanner console = new Scanner(System.in);

    public static void main(String[] args)
    {
    int a, b;
    int c;
    boolean found;

    System.out.print("Enter the first integer: ");
    a = console.nextInt();
    System.out.println();

    System.out.print("Enter the second integer: ");
    b = console.nextInt();

    if (a > a * b && 10 < b)
        found = 2 * a > b;
    else
    {
        found = 2 * a < b;
        if (found)
            a = 3;
        c = 15;
        if (b > 0)
        {
            b = 0;
            a = 1;
        }
    }
}
```

- 25. a. 真；b. 真；c. 假；d. 真

## 第 5 章

- 1. a. 错误；b. 正确；c. 错误；d. 正确；e. 正确；f. 正确；g. 正确；h. 错误
- 3. 5
- 5.
- 7. 当 ch > 'Z' 时
- 9. Sum = 158
- 11. Sum = 158
- 11. 11 18 25
- 13. 将 while 循环语句替换为以下内容：
  while (response == 'Y' || response == 'y')
  将输出语句替换为：
  System.out.printf("% .2f + % .2f = % .2f %n",
  num1, num2, (num1 - num2));
  替换为以下内容：
  ```java
  System.out.printf("%.2f + %.2f = %.2f %n",
                      num1, num2, (num1 + num2));
  ```

- 15. 4 3 2 1

- 17. 0 3 8 15 24

- 19. 循环控制变量：j
  初始化语句：j = 1;
  循环条件：j <= 10;
  更新语句：j++
  更新 s 值的语句：s = s + j * (j - 1);

- 21. 2 7 17 37 77 157

- 23. a. *
  b. 无限循环
  c. 无限循环
  d. ****
  e. *******
  f. ***

- 25. x 与 y 的关系为：3^y = x。
  输出：x = 19683, y = 10

- 27. 0 - 24
  25 - 49
  50 - 74
  75 - 99
  100 - 124
  125 - 149
  150 - 174
  175 - 200

- 29. 两者；b. do...while；c. while；d. while

- 31. 在前测试循环中，在执行循环体之前求值循环条件。在后测试循环中，在执行循环体之后求值循环条件。后测试循环至少执行一次，而前测试循环可能根本不执行。

- 33. （假设 console 是已初始化为标准输入设备的 Scanner 对象。）

```java
int num;
do
{
    System.out.println("Enter a number less than 20 "
                       + "or greater than 75: ");
    num = console.nextInt();
}
while (20 <= num && num <= 75);
```

```java
int i = 0, value = 0;
do
{
    if (i % 2 == 0 && i < 10)
        value = value + i * i;
    else if (i % 2 == 0 && i > 10)
        value = value + i;
    else
        value = value - i;
    i = i + 1;
} while (i <= 20);
System.out.println("value = " + value);

The output is: value = 200
```

```java
number = console.nextInt();
while (number != -1)
{
    total = total + number;
    number = console.nextInt();
}
```

```java
number = 1;
while (number <= 10)
{
    System.out.print(number + " ");
    number++;
}
System.out.println();
```

```java
number = 1;
do
{
    System.out.print(number + " ");
    number++;
} while (number <= 10);
System.out.println();
```

- 41. 11 18 25
- 43. -1 0 3 8 15 24
- 45. 12 11 9 7 6 4 2 1

## 第 6 章

- 1. a. 正确；b. 正确；c. 正确；d. 正确；e. 错误；f. 错误；g. 正确；h. 正确；i. 正确；j. 错误；k. 错误；l. 错误
- 3. JTextField
- 5. 用于标识其他 GUI 组件，例如 JTextField。
- 7. 通过概述的过程，你拥有一种方法论，能够让你批判性地思考并规划解决问题的方法。在实现之前，你可能能够识别思考中存在的缺陷。分析良好的问题会导致设计良好的算法。此外，分析良好的程序更容易修改，也更容易发现和修复错误。没有人会在没有蓝图的情况下建造房子。
- 9. 本问题的答案可随附加学生文件在 www.cengagebrain.com 上获取。

```java
11. a. JLabel numOfCourses;
   numOfCourses = new JLabel("Enter the number of courses");
   b. JButton run;
   run = new JButton("Run");
   c. JTextField oneTextField;
   oneTextField = new JTextField(15);
   d. setTitle("Welcome Home!");
   e. setSize(200, 400);
   f. JTextField oneTextField;
   oneTextField = new JTextField(15);
   oneTextField.setText("Apple tree");
```

- 13. 本问题的答案可随附加学生文件在 www.cengagebrain.com 上获取。
- 15. displayWelcome、getAcctNo、getPin、verifyAcct、deposit、withdraw、transfer、tenderCash、checkAcct 等等。
- 17. Customer：数据成员包括 firstName、lastName、phone、email、address；方法包括数据成员的 set 和 get 方法。Account：accountNumber、type、currentRate；方法包括数据成员的 set 和 get 方法。Loan：loanNumber、type、currentRate；方法包括数据成员的 set 和 get 方法。Manager：数据成员包括 firstName、lastName、phone、email、address；方法包括数据成员的 set 和 get 方法、createAccount、approveLoan 等等。Teller：数据成员包括 firstName、lastName、phone、email、address；方法包括数据成员的 set 和 get 方法、processCheck、tenderCash、transferAmt 等等。
- 19. Company：数据成员包括 accountNumber、name、phone、email、address、status、numOpenings；方法包括数据成员的 set 和 get 方法、listOpenings、requestCandidate、cancelPosition 等等。Candidate：数据成员包括 candidateID、firstName、lastName、phone、email、address、wage；方法包括数据成员的 set 和 get 方法、listQualifications、calculateSalary、withholdIncomeTax 等等。Placement：数据成员包括 candidateID、companyID、openingID、startDate、endDate；方法包括数据成员的 set 和 get 方法、listQualifications、calculateSalary、informCompany、informCandidate 等等。Opening：数据成员包括 openingID、companyID、startDate、endDate、qualificationID、salary；方法包括数据成员的 set 和 get 方法。Qualification：数据成员包括 qualificationID、meanSalary、maximumSalary、minimumSalary、category；方法包括数据成员的 set 和 get 方法。

## 第 7 章

- 1. a. 正确；b. 正确；c. 正确；d. 正确；e. 错误；f. 正确；g. 错误；h. 错误
- 3. a. 4 b. 10.80 c. 2.50 d. 10.24 e. 15.63 f. 5.00 g. 2.50 h. 9.00 i. 28.00 j. 36.00
- 5. a. 方法 main 没有返回类型。它是一个 void 方法。b. double c. boolean
- 7. a. 无效；缺少方法类型。b. 有效 c. 无效；参数 b 的数据类型缺失。d. 无效；方法名后缺少括号。
- 9. 方法签名的形式参数 x 是整数。在方法调用 signature(20.5) 中，使用了一个非整数的小数值。因此，我们可以将表达式 signature(20.5) 替换为表达式 signature(20)。
- 11. 方法 squareNum 返回 int 值，而返回语句中的表达式 x * x 是 double 值。一种可能的解决方案是将表达式 x * x 替换为表达式 (int) x * x。另一种解决方案是：在方法头中，将方法类型从 int 改为 double。

