

## 示例 6-12

The following program shows how a formal parameter of a simple data type works.

```cpp
//Example 6-12
//Program illustrating how a value parameter works.
#include <iostream>
using namespace std;
void funcValueParam(int num);
int main()
{
   int number = 6;   //Line 1
   cout << "Line 2: Before calling the function "
        << "funcValueParam, number = " << number
        << endl;   //Line 2
   funcValueParam(number);   //Line 3
   cout << "Line 4: After calling the function "
        << "funcValueParam, number = " << number
        << endl;   //Line 4
   return 0;
}
void funcValueParam(int num)
{
   cout << "Line 5: In the function funcValueParam, "
        << "before changing, num = " << num
        << endl;   //Line 5
   num = 15;   //Line 6
   cout << "Line 7: In the function funcValueParam, "
        << "after changing, num = " << num
        << endl;   //Line 7
}
```

## **示例运行：**

第2行：在调用函数 funcValueParam 之前，number = 6
第5行：在函数 funcValueParam 中，更改之前，num = 6
第7行：在函数 funcValueParam 中，更改之后，num = 15
第4行：在调用函数 funcValueParam 之后，number = 6

本程序的工作原理如下。执行从函数 main 开始。第1行的语句声明并初始化 int 变量 number。第2行的语句在调用函数 funcValueParam 之前输出 number 的值；第3行的语句调用函数 funcValueParam。变量 number 的值随后传递给形参 num。控制权现在转移到函数 funcValueParam。

第5行的语句在更改 num 的值之前输出 num 的值。第6行的语句将 num 的值更改为 15；第7行的语句输出 num 的值。该语句执行后，函数 funcValueParam 退出，控制权返回到函数 main。

第4行的语句在调用函数 funcValueParam 之后输出 number 的值。示例运行表明，number 的值（第2行和第4行）保持不变，尽管其对应的形参 num 在函数 funcValueParam 内部被更改了。

输出显示了语句执行的顺序。

复制数据后，值参数与实参没有连接，因此值参数无法将任何结果传回调用函数。当函数执行时，对形参所做的任何更改都不会以任何方式影响实参。实参不知道形参发生了什么。因此，值参数无法将信息传递到函数外部。值参数仅提供从实参到形参的单向链接。因此，仅具有值参数的函数有局限性。

## 作为参数的引用变量

示例 6-12 中的程序说明了值参数的工作原理。另一方面，假设形参是引用参数。因为引用参数接收实参的地址（内存位置），引用参数可以从函数传递一个或多个值，并可以更改实参的值。

引用参数在三种情况下很有用：

- 当需要更改实参的值时
- 当你想要从函数返回多个值时（请回顾，return 语句只能返回一个值）
- 当传递地址相对于复制大量数据可以节省内存空间和时间时

全书中均有说明前两种情况。第 8 章和第 10 章讨论第三种情况，即在引入数组和类时。

请回顾，当在函数的形参列表中在数据类型后面附加 & 时，该数据类型后面的变量成为引用参数。

> 可以使用关键字 const 将引用（形参）参数声明为常量。这将防止形参更改相应实参的值。第 9 章和第 10 章讨论常量引用参数。在此之前，你将使用的引用参数是本章定义的非 const 引用参数。根据引用参数的定义，常量值或表达式不能传递给非 const 引用参数。如果形参是非 const 引用参数，在函数调用期间，其对应的实参必须是一个变量。

## 示例 6-13

### 计算成绩

以下程序接受课程分数（0到100之间的值）并确定学生的课程成绩。该程序有三个函数：main、getScore 和 printGrade，如下所示：

- 1. main
  - a. 获取课程分数。
  - b. 打印课程成绩。
- 2. getScore
  - a. 提示用户输入。
  - b. 获取输入。
  - c. 打印课程分数。
- 3. printGrade
  - a. 计算课程成绩。
  - b. 打印课程成绩。

完整程序如下：

```cpp
//This program reads a course score and prints the
//associated course grade.

#include <iostream>
using namespace std;

void getScore(int& score);
void printGrade(int score);

int main()
{
    int courseScore;
    cout << "Line 1: Based on the course score, \n"
         << " this program computes the "
         << " course grade." << endl; //Line 1

    getScore(courseScore); //Line 2

    printGrade(courseScore); //Line 3

    return 0;
}

void getScore(int& score)
{
    cout << "Line 4: Enter course score: "; //Line 4
    cin >> score; //Line 5
    cout << endl << "Line 6: Course score is "
         << score << endl; //Line 6
}

void printGrade(int cScore)
{
    cout << "Line 7: Your grade for the course is "; //Line 7

    if (cScore >= 90) //Line 8
        cout << "A." << endl;
    else if (cScore >= 80)
        cout << "B." << endl;
    else if (cScore >= 70)
        cout << "C." << endl;
    else if (cScore >= 60)
        cout << "D." << endl;
    else
        cout << "F." << endl;
}
```

示例运行：在此示例运行中，用户输入处有阴影。

- 第1行：基于课程分数，
  本程序计算课程成绩。
- 第4行：输入课程分数：85
- 第6行：课程分数是 85
- 第7行：您的课程成绩是 B。

本程序的工作原理如下。程序从第1行开始执行，该行打印输出的第一行（参见示例运行）。第2行的语句使用实际参数 courseScore（在 main 中声明的变量）调用函数 getScore。因为函数 getScore 的形参 score 是引用参数，所以地址（即变量 courseScore 的内存位置）传递给 score。因此，score 和 courseScore 现在都引用同一内存位置，即 courseScore（参见图 6-5）。

![](img/aa84ba351d82a9d82a66bc1df372151c_437_0.png)

### 图 6-5 变量 courseScore 和形参 score

对 score 所做的任何更改都会立即更改 courseScore 的值。

控制权随后转移到函数 getScore，第4行的语句执行，打印输出的第二行。该语句提示用户输入课程分数。第5行的语句读取并存储用户输入的值（示例运行中为 85）到 score 中，这实际上是 courseScore（因为 score 是引用参数）。因此，此时变量 score 和 courseScore 的值均为 85（参见图 6-6）。

![](img/aa84ba351d82a9d82a66bc1df372151c_437_1.png)

### 图 6-6 第5行语句执行后的变量 courseScore 和形参 score

接下来，第6行的语句输出 score 的值，如示例运行的第三行所示。第6行执行后，控制权返回到函数 main（参见图 6-7）。

![](img/aa84ba351d82a9d82a66bc1df372151c_437_2.png)

### 图 6-7 第6行语句执行后且控制权返回到 main 时的变量 courseScore

接下来执行第3行的语句。这是使用实际参数 courseScore 调用函数 printGrade 的函数调用。因为函数 printGrade 的形参 cScore 是值参数，所以形参 cScore 接收相应实际参数 courseScore 的值。因此，cScore 的值为 85。将 courseScore 的值复制到 cScore 后，cScore 和 courseScore 之间不存在通信（参见图 6-8）。

