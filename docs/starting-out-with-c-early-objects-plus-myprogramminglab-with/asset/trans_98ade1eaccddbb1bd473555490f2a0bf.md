
```
B) int count = 10;
   while (count < 5)
   {
     cout << "My favorite day is Sunday \n";
     count = count + 1;
   }
C) int count = 1;
   while (count < 5);
   {
     cout << "My favorite day is Sunday \n";
     count = count + 1;
   }
D) int count = 1;
   while (count < 5)
   cout << "My favorite day is Sunday \n";
   count = count + 1;
```

5.2 编写一个代码段，使用 while 循环显示从 1 到 15 的奇数。

## 5.2 使用 while 循环进行输入验证

**概念：** while 循环可用于创建输入例程，这些例程会重复，直到输入可接受的数据为止。

第 4 章介绍了数据验证的概念，并展示了如何使用 if 语句验证用户输入的数据。但是，if 结构只能捕获一个错误值。如果用户在被提示重新输入原始值后又输入了第二个错误值，则不会对其进行检查。

while 循环解决了这个问题，并且特别适用于验证输入。如果输入了无效值，循环可以要求用户重新输入，直到收到可接受的值为止。例如，以下循环要求输入 1 到 100 范围内的数字：

```
cout << "Enter a number in the range 1 - 100: ";
cin >> number;
while ((number < 1) || (number > 100))
{
   cout << "ERROR: Enter a value in the range 1 - 100: ";
   cin >> number;
}
```

此代码首先允许用户输入一个数字。这发生在循环之前。如果输入有效，while 条件将为假，因此循环不会执行。但是，如果输入无效，while 条件将为真，因此循环体中的语句将被执行。它们将显示错误消息并要求用户输入另一个数字。循环将继续执行，直到用户输入有效数字为止。执行输入验证的一般逻辑如图 5-3 所示。

## 图 5-3

![](img/9245f44394d422ccff065269d9e9978e_277_0.png)

循环之前进行的读取操作称为*准备读取*。它为循环提供要测试的第一个值。如果需要后续值，则由循环获取。程序 5-3 根据可用玩家的数量以及每支球队的最小和最大玩家数量，计算青年联盟可以创建的足球队数量。该程序使用 while 循环（在第 26 至 32 行和第 37 至 41 行）来验证用户的输入。

## 程序 5-3

```
// This program calculates the number of soccer teams a
// youth league can create from the number of available
// players. It performs input validation using while loops.
#include <iostream>
using namespace std;

int main()
{
   // Constants for minimum and maximum players per team
   const int MIN_PLAYERS = 9,
             MAX_PLAYERS = 15;

   // Variables
   int players,      // Number of available players
       teamSize,     // Number of desired players per team
       numTeams,     // Number of teams
       leftOver;     // Number of players left over

   // Get the number of players per team
   cout << "How many players do you wish per team?\n";
   cout << " (Enter a value in the range "
        << MIN_PLAYERS << " - " << MAX_PLAYERS << ") : ";
   cin >> teamSize;
```

## 程序 5-3（续）

```
24 // Validate the input
25 while (teamSize < MIN_PLAYERS || teamSize > MAX_PLAYERS)
26 {
27 cout << "\nTeam size should be "
28 << MIN_PLAYERS << " to " << MAX_PLAYERS << " players.\n";
29 cout << "How many players do you wish per team? ";
30 cin >> teamSize;
31 }
32 // Get and validate the number of players available
33 cout << "\nHow many players are available? ";
34 cin >> players;
35 while (players <= 0)
36 {
37 cout << "Please enter a positive number: ";
38 cin >> players;
39 }
40 // Calculate the number of teams and number of leftover players
41 numTeams = players / teamSize;
42 leftOver = players % teamSize;
43 // Display the results
44 cout << "\nThere will be " << numTeams << " teams with ";
45 cout << leftOver << " players left over.\n";
46 return 0;
47 }
```

## 程序输出（示例输入以粗体显示）

你希望每支队伍有多少名球员？
（输入 9 - 15 范围内的值）：8[Enter]
队伍人数应为 9 到 15 名球员。
你希望每支队伍有多少名球员？12[Enter]
可用球员有多少名？-138[Enter]
请输入一个正数：138[Enter]
将有 11 支队伍，剩下 6 名球员。

## 5.3 递增和递减运算符

**概念：** C++ 提供了一对用于递增和递减变量的运算符。

递增一个值意味着增加它，递减一个值意味着减少它。在以下示例中，qtyOrdered 递增 10，numSold 递减 3。

```
qtyOrdered = qtyOrdered + 10;
numSold = numSold - 3;
```

虽然变量中存储的值可以增加或减少任意量，但将其递增或递减 1 尤其常见。我们在程序 5-1 和 5-2 中就是这样做的，每次 while 循环迭代时都将循环控制变量递增 1。事实上，将变量的值增加或减少 1 非常常见，以至于如果我们说一个值正在被递增或递减而不指定增减量，则默认理解为递增或递减 1。C++ 提供了一对运算符来执行此操作。它们都是一元运算符。这意味着它们只对一个操作数进行操作。++ 运算符将其操作数的值增加 1。-- 运算符将其操作数的值减少 1。例如，在表达式 num++ 中，单个操作数是变量 num。该表达式将其值增加 1。

> 注意：表达式 num++ 读作“num plus plus”，num-- 读作“num minus minus。”

以下是将变量 num 的值递增 1 的三种不同方法。

```
num = num + 1;
num += 1;
num++; // This statement uses the increment operator.
```

以下是将其递减 1 的三种不同方法：

```
num = num - 1;
num -= 1;
num--; // This statement uses the decrement operator.
```

请注意，++ 中的两个加号之间或加号与被递增变量名之间没有空格。同样，-- 中的两个减号之间或减号与被递减变量名之间也没有空格。还要注意，与可以将变量或字面量作为操作数的二元算术运算符不同，++ 和 -- 运算符不能对字面量进行操作。它们只能对左值（例如变量）进行操作。以下是使用 ++ 和 -- 的合法和非法表达式示例。

```
count++; // legal
count-- // legal
5++ // illegal
5-- // illegal
```

程序 5-4 说明了 ++ 和 -- 运算符的正确用法。它使用每个运算符来更改循环控制变量的值。

## 程序 5-4

```
1 // This program has two loops. The first displays the numbers
2 // from 1 up to 5. The second displays the numbers from 5 down to 1.
3 // The program uses the ++ and -- operators to change the value
4 // of the loop control variables.
5
6 #include <iostream>
7 using namespace std;
8
int main()
{
   int countUp = 1; // Initialize the first loop control variable to 1
   while (countUp < 6)
   {
      cout << countUp << " ";
      countUp++; // The ++ operator increments countUp
   }
   cout << endl << endl;
   int countDown = 5; // Initialize the second loop control variable to 5
   while (countDown > 0)
   {
      cout << countDown << " ";
      countDown--; // The -- operator decrements countDown
   }
   return 0;
}
```

## 程序输出

```
1 2 3 4 5
5 4 3 2 1
```

## 后缀和前缀模式

迄今为止的示例显示递增和递减运算符以后缀模式使用，这意味着运算符放置在变量之后。这些运算符也可以在前缀模式下工作，即运算符放置在变量名之前。程序 5-4 中第 14 行和第 22 行的语句可以这样写：

```
++countUp;
--countDown;
```

在前缀和后缀模式下，这些运算符都会将 1 加到其操作数上或从中减去 1。那么它们之间有什么区别呢？

在像程序 5-4 中使用的简单语句中，没有区别。但是，当这些运算符用于不仅仅递增或递减变量的语句时，区别就很重要了。例如，请看以下行：

```
num = 4;
cout << num++;
```

这个 cout 语句在做两件事：显示 num 的值，并递增 num。但是哪个先发生？如果先递增 num，cout 将显示不同的值，而如果最后递增 num，则会显示另一个值。答案取决于递增运算符的模式。

后缀模式会导致递增在变量的值在表达式中被使用后发生。在示例中，cout 将显示 4，然后 num 将递增到 5。但是，前缀模式会先执行递增。在以下语句中，num 将首先递增到 5，然后 cout 将显示 5：

```
num = 4;
cout << ++num;
```
