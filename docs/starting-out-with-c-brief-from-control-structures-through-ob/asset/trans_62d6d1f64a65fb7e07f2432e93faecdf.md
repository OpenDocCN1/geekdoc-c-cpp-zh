

## 程序 5-6（续）

```cpp
cout << "----------------------------------\n";
while (num <= 10)
{
    cout << num << "\t" << (num * num) << endl;
    num++; //Increment the counter.
}
return 0;
}
```

## 程序输出

| 数字 | 数字的平方 |
| :--- | :--- |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |

在程序 5-6 中，变量 num 从 1 开始，每次循环都会递增。当 num 达到 11 时，循环停止。num 被用作计数器变量，这意味着它在每次循环迭代中都会定期递增。本质上，num 记录了循环已执行的迭代次数。

> 注意：正确初始化 num 很重要。请记住，在函数内部定义的变量没有保证的初始值。

在程序 5-6 中，num 在循环的最后一条语句中递增。另一种方法是将递增操作与关系测试结合起来，如下所示：

```cpp
int num = 0;
while (num++ < 10)
cout << num << "\t" << (num * num) << endl;
```

这段代码将产生与程序 5-6 相同的输出。

请注意，num 现在初始化为 0，而不是 1，并且关系表达式使用 < 运算符而不是 <=。这是因为当递增运算符与关系表达式结合使用时的工作方式。

递增运算符以后缀模式使用，这意味着它在关系测试后将 1 加到 num 上。当循环第一次执行时，num 被设置为 0，因此 0 与 10 进行比较。++ 运算符随后在比较后立即递增 num。当 cout 语句执行时，num 的值为 1。如图 5-5 所示。

## 图 5-5

```cpp
while (num++ < 10)
    cout << num << "\t" << (num * num) << endl;
```

num 与 10 进行比较，然后被递增。当 cout 语句执行时，num 比关系测试中的值大 1。

在循环内部，num 始终比先前与 10 进行比较的值大 1。这就是为什么关系运算符是 < 而不是 <=。当 num 在关系测试中为 9 时，它在 cout 语句中将为 10。

## 5.5 do-while 循环

概念：do-while 循环是一种后测试循环，这意味着其表达式在每次迭代后进行测试。

do-while 循环看起来像是一个倒置的 while 循环。当循环体只包含一条语句时，do-while 循环的格式如下：

```cpp
do
    statement;
while (expression);
```

当循环体包含多条语句时，do-while 循环的格式如下：

```cpp
do
{
    statement;
    statement;
    // Place as many statements here
    // as necessary.
} while (expression);
```

> 注意：do-while 循环必须以分号结束。

do-while 循环是一种后测试循环。这意味着它在完成一次迭代之前不会测试其表达式。因此，do-while 循环总是至少执行一次迭代，即使表达式一开始就是假的。这与 while 循环的行为不同，while 循环是一种预测试循环。例如，在下面的 while 循环中，cout 语句根本不会执行：

```cpp
int x = 1;
while (x < 0)
    cout << x << endl;
```

但是，下面 do-while 循环中的 cout 语句将执行一次，因为 do-while 循环不会在迭代结束之前计算表达式 x < 0。

```cpp
int x = 1;
do
  cout << x << endl;
while (x < 0);
```

图 5-6 说明了 do-while 循环的逻辑。

## 图 5-6

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_283_0.png)

当你想确保循环至少执行一次时，应该使用 do-while 循环。例如，程序 5-7 为学生计算一系列三个测试分数的平均值。显示平均值后，它会询问用户是否想计算另一组测试分数的平均值。只要用户输入 Y 表示是，程序就会重复。

## 程序 5-7

```cpp
// This program averages 3 test scores. It repeats as
// many times as the user wishes.
#include <iostream>
using namespace std;
int main()
{
  int score1, score2, score3; // Three scores
  double average; // Average score
  char again; // To hold Y or N input
  do
  {
    // Get three scores.
    cout << "Enter 3 scores and I will average them: ";
    cin >> score1 >> score2 >> score3;
    // Calculate and display the average.
19 average = (score1 + score2 + score3) / 3.0;
20 cout << "The average is " << average << ".\n";
21
22 // Does the user want to average another set?
23 cout << "Do you want to average another set? (Y/N) ";
24 cin >> again;
25 } while (again == 'Y' || again == 'y');
26 return 0;
27 }
```

## 程序输出（示例输入以粗体显示）

Enter 3 scores and I will average them: 80 90 70 [Enter]
The average is 80.
Do you want to average another set? (Y/N) y [Enter]
Enter 3 scores and I will average them: 60 75 88 [Enter]
The average is 74.3333.
Do you want to average another set? (Y/N) n [Enter]

编写此程序时，程序员无法知道循环会迭代多少次。这是因为循环会询问用户是否想重复该过程。这种类型的循环称为用户控制循环，因为它允许用户决定迭代次数。

## 将 do-while 与菜单一起使用

do-while 循环是重复菜单的好选择。回顾程序 4-32，它显示了一个健身房套餐菜单。程序 5-8 是该程序的修改版，它使用 do-while 循环重复程序，直到用户从菜单中选择第 4 项。

## 程序 5-8

```cpp
1 // This program displays a menu and asks the user to make a
2 // selection. An if/else if statement determines which item
3 // the user has chosen.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 int choice; // Menu choice
11 int months; // Number of months
12 double charges; // Monthly charges
13
14 // Constants for membership rates
15 const double ADULT = 40.0;
16 const double SENIOR = 30.0;
17 const double CHILD = 20.0;
19 // Set the numeric output formatting.
20 cout << fixed << showpoint << setprecision(2);
21
22 do
23 {
24 // Display the menu and get a choice.
25 cout << "\n\t\tHealth Club Membership Menu\n\n";
26 cout << "1. Standard Adult Membership\n";
27 cout << "2. Child Membership\n";
28 cout << "3. Senior Citizen Membership\n";
29 cout << "4. Quit the Program\n\n";
30 cout << "Enter your choice: ";
31 cin >> choice;
32
33 // Validate the menu selection.
34 while (choice < 1 || choice > 4)
35 {
36 cout << "Please enter 1, 2, 3, or 4: ";
37 cin >> choice;
38 }
39
40 // Respond to the user's menu selection.
41 switch (choice)
42 {
43 case 1:
44 cout << "For how many months? ";
45 cin >> months;
46 charges = months * ADULT;
47 cout << "The total charges are $"
48 << charges << endl;
49 break;
50
51 case 2:
52 cout << "For how many months? ";
53 cin >> months;
54 charges = months * CHILD;
55 cout << "The total charges are $"
56 << charges << endl;
57 break;
58
59 case 3:
60 cout << "For how many months? ";
61 cin >> months;
62 charges = months * SENIOR;
63 cout << "The total charges are $"
64 << charges << endl;
65 break;
66
67 case 4:
68 cout << "Program ending.\n";
69 		 break;
70 	 }
71 
72 	} while (choice != 4);
73 
74 	return 0;
75 }
```

## 程序输出（示例输入以粗体显示）

```
Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 1 [Enter]
For how many months? 12 [Enter]
The total charges are $480.00

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 4 [Enter]
Program ending.
```

## 检查点

### 5.5 以下程序段将显示什么？

- A) int count = 10;
  do
  	cout << "Hello World\n";
  while (count++ < 1);
  
- B) int v = 0;
  do
  	cout << v++;
  while (v < 5);
  
- C) int count = 0, funny = 1, serious = 0, limit = 4;
  do
  	{
  	funny++;
  	serious += 2;
  	} while (count++ < limit);
  cout << "funny " << " " << serious << " ";
  cout << count << endl;

