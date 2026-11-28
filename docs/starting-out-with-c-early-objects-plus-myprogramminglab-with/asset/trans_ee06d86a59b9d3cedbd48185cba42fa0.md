

## Program 5-7（续）

```
Program Output with Example Input Shown in Bold

This program will display a table of integer numbers and their squares, starting with 1.
What should the last number be?
Enter an integer between 2 and 10: 3[Enter]
```

| 数值 | 平方 |
|------|------|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |

## 5.5 do-while 循环

> CONCEPT: do-while 循环是一种后测试循环，这意味着其表达式在每次迭代后进行测试。

除了 while 循环，C++ 还提供 do-while 循环。do-while 循环看起来像是一个倒过来的 while 循环。图 5-4 直观地展示了其格式及其工作原理的流程图。

## 图 5-4

```
do
{
    statement;
    statement;
    // Place as many statements
    // here as necessary.
} while (condition);
```

![](img/9245f44394d422ccff065269d9e9978e_286_0.png)

与 while 循环一样，如果循环体中只有一个有条件执行的语句，可以省略花括号。

> NOTE: do-while 循环必须在测试表达式的右括号后加上分号来终止。

除了外观不同，do-while 循环与 while 循环的区别在于 do-while 是后测试循环。这意味着它在每次迭代完成后，在循环末尾测试其表达式。因此，即使测试表达式在开始时为假，do-while 也始终至少执行一次迭代。例如，在下面的 while 循环中，cout 语句根本不会执行。

```
int x = 1;
while (x < 0)
    cout << x << endl;
```

但下面 do-while 循环中的 cout 语句会执行一次，因为 do-while 循环直到迭代结束才计算表达式 x < 0。

```
int x = 1;
do
{
    cout << x << endl;
}
while (x < 0);
```

当你希望确保循环至少执行一次时，应该使用 do-while 循环。例如，Program 5-8 在询问用户是否想用另一组分数重复该过程之前，计算并显示一组测试分数的平均值。与 while 循环一样，do-while 循环可以编写为迭代固定次数，或允许用户控制循环次数。Program 5-8 说明了另一种让用户控制循环的方法。只要用户输入 Y 或 y 表示是，它就会重复。

## Program 5-8

```
// This program averages 3 test scores. It uses a do-while loop
// that allows the code to repeat as many times as the user wishes.
#include <iostream>
using namespace std;

int main()
{
   int score1, score2, score3; // Three test scores
   double average;             // Average test score
   char again;                 // Loop again? Y or N

   do // Get three test scores
   {
      cout << "\nEnter 3 scores and I will average them: ";
      cin >> score1 >> score2 >> score3;

      // Calculate and display the average
      average = (score1 + score2 + score3) / 3.0;
      cout << "The average is " << average << "\n\n";

      // Does the user want to average another set?
      cout << "Do you want to average another set? (Y/N) ";
      cin >> again;
   } while (again == 'Y' || again == 'y');

   return 0;
}
```

## Program 5-8（续）

```
Program Output with Example Input Shown in Bold
Enter 3 scores and I will average them: 80 90 70[Enter]
The average is 80
Do you want to average another set? (Y/N) y[Enter]
Enter 3 scores and I will average them: 60 75 88[Enter]
The average is 74.3333
Do you want to average another set? (Y/N) n[Enter]
```

## toupper 函数

让我们更仔细地看一下 Program 5-8 中包含 do-while 循环测试表达式的那一行。

```
while (again == 'Y' || again == 'y');
```

注意逻辑或运算符是如何使用的，以允许用户输入大写或小写的 'Y' 来执行循环的另一次迭代。

虽然这种方法可以很好地测试这两个字符，但可以使用名为 toupper（发音为“to upper”）的 C++ 函数更轻松地完成。该函数接收一个字符并返回字符的整数 ASCII 码。如果它接收到的字符是小写字母，则返回其大写等效字符的 ASCII 码。如果它接收到的字符不是小写字母，则返回其接收到的同一字符的 ASCII 码。

如果打印 toupper 返回的值，打印的是 ASCII 码。但是，如果将其赋给 char 变量，然后打印该变量，则会打印字符本身。以下示例说明了这一点：

```
char letter1, letter2, letter3;
letter1 = toupper('?');
cout << letter1; // This displays ?
letter2 = toupper('A');
cout << letter2; // This displays A
letter3 = toupper('b');
cout << letter3; // This displays B
cout << toupper('c'); // This displays 67, the ASCII code for C
```

在第一个示例中，传递给 toupper 函数的字符根本不是字母，因此返回相同字符的 ASCII 码并赋给 letter1 以供打印。在第二个示例中，传递给 toupper 的字符已经是大写字母，因此同样返回其接收到的同一字符的 ASCII 码。在第三个示例中，toupper 接收一个小写字母，因此返回其大写等效字符的 ASCII 码。在最后一个示例中，toupper 再次接收一个小写字母并返回其大写等效字符的 ASCII 码。但是，这次返回的值被打印而不是赋给 char 变量，因此显示的是 ASCII 码本身的整数值。

传递给 toupper 的值不必是字符常量。也可以是字符变量，如下所示：

```
char letter1 = 'b';
char letter2 = toupper(letter1); // Now letter2's value is 'B'
```

当在 do-while 循环的测试表达式中使用时，toupper 函数尤其有用。它可以测试保存用户输入的变量，以查看当被问及循环是否应再次迭代时，用户是否输入了 'Y' 或 'y'。以下两个 do-while 测试在逻辑上是等价的：

```
while (again == 'Y' || again == 'y');
while (toupper(again) == 'Y');
```

重要的是要理解，最后这个测试表达式不会改变 again 变量中存储的值。相反，它将 toupper 返回的值与字符常量进行比较。要实际更改 again 中存储的值，必须将函数返回的值赋给它，如下所示：

```
again = toupper(again);
```

C++ 提供了一个类似的函数，用于将大写字母转换为其小写等效字符。该函数名为 tolower（发音为“to lower”）。以下是其用法的两个示例：

```
while (tolower(again) == 'y');
again = tolower(again);
```

NOTE: 要使用 toupper 和 tolower，必须在程序中包含 cctype 文件。可以使用以下语句包含它：

#include <cctype>

## 将 do-while 与菜单一起使用

do-while 循环是重复菜单的不错选择。回顾 Program 4-27，它显示健身俱乐部套餐菜单。Program 5-9 是该程序的修改版，使用 do-while 循环重复程序，直到用户从菜单中选择第 4 项。

## Program 5-9

```
// This menu-driven Health Club membership program carries out the
// appropriate actions based on the menu choice entered. A do-while loop
// allows the program to repeat until the user selects menu choice 4.
#include <iostream>
#include <iomanip>
using namespace std;

7 int main()
8 {
9     // Constants for membership rates
10    const double ADULT_RATE = 120.0;
11    const double CHILD_RATE = 60.0;
12    const double SENIOR_RATE = 100.0;
13
14    int choice;       // Menu choice
15    int months;     // Number of months
16    double charges; // Monthly charges
17
18    do
19    {   // Display the menu and get the user's choice
20       cout << "\n\n Health Club Membership Menu\n\n";
21       cout << "1. Standard Adult Membership\n";
22       cout << "2. Child Membership\n";
23       cout << "3. Senior Citizen Membership\n";
24       cout << "4. Quit the Program\n\n";
25       cout << "Enter your choice: ";
26       cin >> choice;
27
28       // Validate the menu selection
29       while ((choice < 1) || (choice > 4))
30       {
31          cout << "Please enter 1, 2, 3, or 4: ";
32          cin >> choice;
33       }
34
35       // Process the user's choice
36       if (choice != 4)
37       {
38          cout << "For how many months? ";
39          cin >> months;
40
41          // Compute charges based on user input
42          switch (choice)
43          {
44             case 1: charges = months * ADULT_RATE;
45                    break;
46             case 2: charges = months * CHILD_RATE;
47                    break;
48             case 3: charges = months * SENIOR_RATE;
49                    break;
50          }
51
52          // Display the monthly charges
53          cout << fixed << showpoint << setprecision(2);
54          cout << "The total charges are $ " << charges << endl;
55       }
56    } while (choice != 4);   // Loop again if the user did not
57                         // select choice 4 to quit
58    return 0;
59 }
```

