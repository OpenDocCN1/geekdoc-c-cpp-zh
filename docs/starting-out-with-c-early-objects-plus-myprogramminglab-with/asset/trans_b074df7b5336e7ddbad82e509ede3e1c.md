

## 6.18 将所有内容整合在一起：发光的南瓜灯

函数不仅实用，而且有趣。诚然，它们可以通过将程序分解为更小的模块来简化程序。并且它们可以最大限度地减少重复代码。如果你需要在程序的几个不同位置执行相同的操作，你可以编写一个函数来完成它，然后从程序的不同位置调用该函数，而不是多次编写相同的代码块。但它们还能让你做出新的和有趣的事情。这是因为即使函数代码相同，每次使用不同参数调用时，它的行为也会不同。

例如，我们可以编写下面的 printSpaces 函数，每次它都会根据传递给其参数 n 的值打印不同数量的空格。

```
void printSpaces(int n)
{
    for (int space = 1; space <= n; space++)
        cout << " ";
}
```

这听起来可能不那么有趣，但让我们看看如何使用它和其他函数来增强我们在第 2 章创建的笑脸和在第 5 章创建的彩色字母表程序。我们将从字母表程序开始，并使用上面显示的简单 printSpaces 函数，使字母在显示时在屏幕上移动，看起来像是在“爬下一段楼梯”。为了让它们都适合一屏幕，我们将成对打印它们。

然而，请回顾第 5 章，我们用于以彩色显示输出的函数使用了 Windows 操作系统函数，因此此程序仅在 Windows 系统上运行。

### 程序 6-32

```
1 // This program writes the ABCs in green, red, and yellow,
2 // displaying them diagonally across the screen so they
3 // appear to be climbing down a staircase.
4
5 #include <iostream>
6 #include <windows.h> // Needed to display colors and call Sleep
7 using namespace std;
8
9 // Prototype
10 void printSpaces(int n);
11
12 int main()
13 {
14 // Bright Green = 10 Bright Red = 12 Bright Yellow = 14
15
16 // Get the handle to standard output device (the console)
17 HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
18
19 // Write the ABCs using 3 colors
20 // Display 2 per line, stair stepping across the screen
21 int color = 10; // Starting color = green
22 for (char letter = 'A'; letter <= 'Z'; letter+=2)
23 {
24 SetConsoleTextAttribute(screen, color); // Set the color
25 printSpaces(letter-'A'); // Indent
26 cout << letter; // Print 2 letters
27 cout << static_cast<char>(letter+1) << endl;
28 color +=2; // Choose next color
29 if (color > 14)
30 color = 10;
31
32 Sleep(280); // Pause between characters to watch them appear
33 }
34 // Restore normal text attribute (i.e. white)
35 SetConsoleTextAttribute(screen, 7);
36
37 return 0;
38 }
39
40 /**********************************************************************
41 * printSpaces
42 * Prints n spaces where n is passed as an *
43 * argument to the function.
44 ***********************************************************************/
45 void printSpaces(int n)
46 {
47 for (int space = 1; space <= n; space++)
48 cout << " ";
49 }
```

运行程序并查看结果。输出显示应该如下所示，当然是彩色的。

现在，你能修改程序，使字母看起来像是在“爬上”楼梯吗？程序仍将从顶行开始打印并向下移动屏幕，但最终显示应该如下所示：

![](img/9245f44394d422ccff065269d9e9978e_419_0.png)

![](img/9245f44394d422ccff065269d9e9978e_419_1.png)

如果你在解决这个问题时遇到困难，解决方案可以在本书配套网站的 Program 6-32B.cpp 文件中找到。

现在让我们使用一个函数，将我们在第 2 章“将所有内容整合在一起”中创建的笑脸变成一个在黑暗中发光的诡异南瓜灯。我们将让用户选择以什么颜色显示它。

### 程序 6-33

```
// This program displays a Jack-o-lantern glowing in the dark.
// It lets the user select what color it should be.
#include <iostream>
#include <windows.h>     // Needed to display colors
using namespace std;

// Function prototypes
void displayMenu();
int getChoice();
void makeJackOLantern();

// Global constants
const int QUIT = 6, MAX_CHOICE = 6;

int main()
{
   int colorChoice;

   // Get the handle to standard output device (the console)
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

   do
   {
      SetConsoleTextAttribute(screen, 7); // Set to white on black
      displayMenu();                      // for menu display
      colorChoice = getChoice();

      if (colorChoice != QUIT)
      {
         SetConsoleTextAttribute(screen, colorChoice + 9);
         makeJackOLantern();
      }
   } while (colorChoice != QUIT);

   return 0;
}

/***************************************************************
 *                     displayMenu                             *
 * This function displays the menu of color choices.           *
 ***************************************************************/
void displayMenu()
{
   system("cls");                          // Clear the screen
   cout << "It will draw a Jack-o-lantern. What color should it be?\n\n"
        << "Enter 1 for Green   2 for Blue   3 for Red \n"
        << "       4 for Purple  5 for Yellow  6 to quit: ";
```

### 程序 6-33（续）

```
45 /*
46 * getChoice
47 * This function inputs, validates, and returns *
48 * the user's menu choice. *
49 ****************************************************************/
50 int getChoice()
51 {
52 int choice;
53
54 cin >> choice;
55 while (choice < 1 || choice > MAX_CHOICE)
56 { cout << "\nThe only valid choices are 1-" << MAX_CHOICE
57 << ".\nPlease re-enter. ";
58 cin >> choice;
59 }
60 return choice;
61 }
62
63 /**************************************************************
64 * makeJackOLantern *
65 * This function draws a Jack-o-lantern *
66 * in whatever color the user selected. *
67 ****************************************************************/
68 void makeJackOLantern()
69 {
70 cout << "\n\n";
71 cout << " ^ ^\n";
72 cout << " * \n";
73 cout << " \ */\n";
74 cout << " Press ENTER to return to the menu. " ;
75 cin.get(); // Clear the previous \n out of the input buffer
76 cin.get(); // Wait for the user to press ENTER
77 }
```

## 复习问题与练习

### 填空题与简答题

- 1. ______ 是函数定义中显示函数名称、返回类型和参数列表的部分。
- 2. 如果函数不返回值，单词 ______ 将作为其返回类型出现。
- 3. 如果函数 showValue 的头部如下：void showValue(int quantity)，你将使用语句 ______ 来用参数 5 调用它。
- 4. 函数的 ______ 或其 ______ 必须位于对函数的所有调用之前。
- 5. 发送到函数的值称为 ______。
- 6. 保存函数参数副本的特殊变量称为 ______。
- 7. 当仅将参数的副本传递给函数时，这被称为按 ___________ 传递。
- 8. _________ 消除了在函数的所有调用之前放置函数定义的需要。
- 9. _________ 变量在函数内部定义，在函数外部不可访问。
- 10. _________ 变量在所有函数之外定义，并在其作用域内可被任何函数访问。
- 11. _________ 变量提供了一种在程序中所有函数之间共享大量数据的简便方法。
- 12. 除非你显式初始化数值型全局变量，否则它们会自动初始化为 ___________。
- 13. 如果函数有一个与全局变量同名的局部变量，则函数只能看到 _________ 变量。
- 14. _________ 局部变量在函数调用之间保留其值。
- 15. _________ 语句会导致函数立即结束。
- 16. 如果函数调用中未提供参数，_________ 参数会自动传递给形参。
- 17. 当函数使用带有和不带默认参数的参数混合时，带有默认参数的参数必须定义在 ___________。
- 18. 默认参数的值必须是一个 ___________。
- 19. 当用作参数时，_________ 变量允许函数访问参数的原始实参。
- 20. 引用变量的定义方式与常规变量相同，只是名称前有一个 _________。
- 21. 引用变量允许按 ___________ 传递参数。
- 22. _________ 函数会导致程序立即终止。
- 23. 两个或多个函数可以具有相同的名称，只要它们的 _________ 不同。
- 24. 将应用程序的代码分解为多个小函数有什么优势？
- 25. 实参和形参变量有什么区别？
- 26. 当函数接受多个参数时，传递参数的顺序重要吗？
- 27. 重载函数是什么意思？
- 28. 如果你正在编写一个接受参数的函数，并且想确保函数不能更改参数的值，你应该怎么做？
- 29. 举一个应该按引用传递参数的例子。
- 30. 如何从函数返回一个值？
- 31. 函数可以有一个与全局变量同名的局部变量吗？
- 32. 应该何时使用静态局部变量？

