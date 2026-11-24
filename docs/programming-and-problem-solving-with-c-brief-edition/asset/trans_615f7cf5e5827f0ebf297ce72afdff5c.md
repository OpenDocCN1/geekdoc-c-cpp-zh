

这种方法。计算平方根的初始值（guess），将 goodEnough 设置为 false，循环继续重新计算 guess，直到 guess*guess 的绝对值与原始值的差在 0.001 以内。<cmath> 中的函数 fabs 计算绝对值。

```
// ********
// This program calculates a square root using approximations.
// ********
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
  float square;
  float guess;
  cout << "Enter a floating-point value" << endl;
  cin >> square;
  guess = square / 4.0;
  bool goodEnough = false;
  while (!goodEnough)
  {
    guess = ((square / guess) + guess) / 2.0;
    cout << guess << endl;
    goodEnough = fabs(square - guess*guess) < 0.001;
  }
  cout << "The square root of " << square << " is " << guess
       << endl;
  return 0;
}
```

以下是示例运行的输出：

```
Enter a floating-point value
66.3
10.2875
8.36611
8.14547
8.14248
The square root of 66.3 is 8.14248
```

## 循环子任务

我们一直在探讨在程序中使用循环来影响控制流的方法。事实上，循环本身什么也不做。循环体必须执行一项任务，循环才能完成某事。在本节中，我们将探讨三种在循环中经常执行的任务——计数、求和和跟踪前一个值。

### 计数

循环中常见的任务是跟踪循环执行的次数。例如，以下程序片段读取并计数输入字符，直到遇到句点。（inChar 为 char 类型；count 为 int 类型。）本示例中的循环有一个计数器变量，但该循环不是计数控制循环，因为该变量未用作循环控制变量。

```
count = 0; // Initialize counter
cin.get(inChar); // Read the first character
while (inChar != '.')
{
    count++; // Increment counter
    cin.get(inChar); // Get the next character
}
```

循环持续读取，直到读到句点。循环结束后，count 包含的数值比读取的字符数少 1。也就是说，它统计了直到（但不包括）哨兵值（句点）之前的字符数。请注意，如果句点是第一个字符，则不会进入循环体，count 包含 0，这正是预期结果。此处使用了预读，因为循环由哨兵控制。

### 迭代计数器

每次循环迭代时递增的计数器变量。

本示例中的计数器变量称为迭代计数器，因为其值等于循环的迭代次数。

根据我们的定义，计数控制循环的循环控制变量是一个迭代计数器。然而，正如你刚才看到的，并非所有迭代计数器都是循环控制变量。

### 求和

另一种常见的循环任务是对一组数据值求和。请注意，在以下示例中，无论循环如何控制，求和操作的写法都是相同的。

```
sum = 0; // Initialize the sum
count = 1;
while (count <= 10)
{
    cin >> number; // Input a value
    sum = sum + number; // Add the value to sum
    count++;
}
```

在循环开始前将 sum 初始化为 0，以便第一次执行循环体时，语句

```
sum = sum + number;
```

将 sum 的当前值（0）与 number 相加，得到新的 sum 值。整个代码片段执行完毕后，sum 包含读取的十个值的总和，count 包含 11，number 包含读取的最后一个值。

在前面的示例中，count 在每次迭代中都会递增。count 的每个新值都对应一个新的 number 值。这是否意味着我们可以将 count 减 1 并检查 number 的前一个值？不可以。一旦将新值读入 number，前一个值就永远消失了——除非我们将其保存在另一个变量中。我们将在下一节中了解如何做到这一点。

让我们看另一个示例。我们想要统计并求和数据集中前十个奇数。我们需要测试每个数字，看它是偶数还是奇数。（我们可以使用取模运算符来判断：如果 number % 2 等于 1，则 number 是奇数；否则，它是偶数。）如果输入值是偶数，则不执行任何操作。如果是奇数，则递增计数器并将该值加到总和中。我们使用标志来控制循环，因为这不是普通的计数控制循环。以下是该应用程序及其输出的清单。

```
//************************************************************
// This program reads and sums odd numbers until 10 numbers
// have been read.
//************************************************************
#include <iostream>
using namespace std;

int main ()
{
   int count = 0; // Initialize event counter
   int sum = 0;   // Initialize sum
   bool lessThanTen = true;  // Initialize loop control flag
   int number;         // Used for reading
   cout << "Enter a data set that contains at least 10 odd numbers"
       << endl;
   while (lessThanTen)
   {
      cin >> number;    // Get the next value
      if (number % 2 == 1)  // Is the value odd?
      {
         count++;       // Yes--increment counter
         sum = sum + number; // Add value to sum
         lessThanTen = (count < 10); // Update loop control flag
      }
   }
   cout << "The sum of the first 10 odd numbers is " << sum
       << "." << endl;
   return 0;
}
```

示例输出：

![](img/2f70687b46b1c97cd2f65c31b526af4b_288_0.png)

在本示例中，计数器变量的值与循环执行的次数之间没有关系。我们本可以这样编写 While 表达式：

```
while (count < 10)
```

### 事件计数器

但这可能会误导读者，让他们认为循环以常规方式进行计数控制。相反，我们使用标志 lessThanTen 来控制循环，以强调仅在读取奇数时才会递增 count。本示例中的计数器是一个事件计数器；它初始化为 0，并且仅在发生特定事件时才递增。前一个示例中的计数器是一个迭代计数器；它初始化为 1，并在每次循环迭代期间递增。在离开本示例之前，我们需要指出代码中使用的一个快捷方式。请看以下两条语句：

```
int count = 0; // Initialize event counter
int sum = 0; // Initialize sum
```

我们在同一条语句中声明并初始化了这两个变量。这种做法完全合法。事实上，我们在之前的一个程序中也使用过一次这种快捷方式。你注意到了吗？在第 3 章中，我们将更仔细地探讨这种结构。

### 跟踪前一个值

有时我们想要记住变量的前一个值。假设我们想要编写一个程序，统计包含 C++ 程序的文件中不等运算符（!=）的数量。我们可以通过简单地统计输入中感叹号（!）后跟等号（=）出现的次数来实现这一点。完成此任务的一种方法是一次读取输入文件的一个字符，跟踪两个最近的字符——即当前值和前一个值。在每次循环迭代中，读取一个新的当前值，旧的当前值变为前一个值。当到达 EOF 时，循环结束。以下是以这种方式统计不等运算符的程序：

![](img/2f70687b46b1c97cd2f65c31b526af4b_289_0.png)

```
while (inFile)
{
   if (currChar == '=' &&  // Test for !=
       prevChar == '!')
           count++;        // Increment counter
   prevChar = currChar;    // Update previous value to current
   inFile.get(currChar);   // Get next value
}
cout << count << " != operators were found." << endl;
return 0;
}
```

文件 myfile.dat：

```
<= !!! ==' ]= | =!
```

输出：

![](img/2f70687b46b1c97cd2f65c31b526af4b_290_0.png)

请仔细研究这个循环，因为它将会很有用。有许多问题要求你除了跟踪当前值外，还必须跟踪最后读取的值。

## 软件维护案例研究：使程序通用化

维护任务：在第 5 章中，我们更新了程序 Mortgage，使其从键盘读取，并将利率作为小数或百分比读取。目前有几位朋友正在使用该程序，其中一位询问是否可以修改它，以显示贷款期限内支付的利息总额。既然你现在了解了循环，就可以将程序包装在一个循环中。负贷款金额没有意义，因此我们使用负值来结束程序。

你意识到，最初为帮助父母而编写的程序已经变成了一个通用程序，用于处理多种贷款。与其修改程序 Mortgage，不如基于程序 Mortgage 创建一个名为 LoanPayments 的新程序。原始功能将保留，将显示贷款期间的利息总额，并且用户可以继续输入值。

更改：由于你最近刚刚处理过该程序，无需研究清单。将需要以下更改：

- 更改程序名称并更新其文档。
- 更新提示，说明负贷款金额将结束程序。
- 计算利息总额。
- 打印利息总额。
- 将整个程序包装在一个循环中。

