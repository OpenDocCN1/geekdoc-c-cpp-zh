

文件结束将成为流失败的原因。但请记住，任何输入错误都会导致流失败。例如，前面的循环会在输入数据中包含无效字符导致输入失败时终止。这一事实再次强调了回显打印的重要性。它帮助我们在遇到EOF之前验证所有数据是否都已正确读取。

EOF控制的循环与哨兵控制的循环类似，程序预先不知道将输入多少个数据项。在哨兵控制循环的情况下，程序读取数据直到遇到哨兵值。对于EOF控制循环，它读取数据直到到达文件末尾。

下面的程序使用EOF控制的循环来读取并打印文件中的int值。

```
// Program ReadFile reads and prints all integer numbers on file
// myData.dat using an EOF-controlled loop.
#include <iostream>
#include <fstream>
using namespace std;

int main ()
{
   ifstream inData;
   inData.open("myData.dat");

   int intValue;

   cout << "Numbers on file myData.dat: " << endl;
   inData >> intValue;
   while (inData)
   {
      cout << intValue << " ";
      inData >> intValue;
   }
   cout << endl;
   inData.close();

   return 0;
}
```

以下是示例运行的输出：

```
Numbers on file myData.dat:
1066 1492 766 1918 1935 1941 2008 2010
```

## 标志控制的循环

标志是一个用于控制程序逻辑流的布尔变量。我们可以在While循环之前将布尔变量设置为**真**；然后，当我们想要停止执行循环时，可以将其重置为**假**。也就是说，我们可以使用布尔变量来记录控制过程的事件是否已发生。例如，下面的代码段读取并求和值，直到输入值为负数。（**nonNegative**是布尔标志；所有其他变量的类型都是**int**.）

```
sum = 0;
nonNegative = true;    // Initialize flag
while (nonNegative)
{
    cin >> number;
    if (number < 0)      // Test input value
        nonNegative = false;  // Set flag if event occurred
    else
        sum = sum + number;
}
```

请注意，我们可以使用标志来编写哨兵控制的循环。事实上，此代码使用负值作为哨兵。

您不必将标志初始化为**真**；可以将其初始化为**假**。如果这样做，必须在While表达式中使用非运算符(!)，并在事件发生时将标志重置为**真**。下面的程序（计算输入值的平方根）采用了这种方法。计算平方根的初始值（**guess**），将**goodEnough**设置为**假**，循环继续重新计算**guess**，直到**guess*guess**的绝对值与原始值相差在0.001以内。<cmath>中的函数**fabs**计算绝对值。

```
//********************************************************************
// This program calculates a square root using approximations.
//********************************************************************
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
   float square;
   float guess;
   cout << "Enter a floating-point value" << endl;
   cin >> square;
   guess = square / 4.0;
   bool goodEnough = false;
   while (!goodEnough)
   {
      guess = ((square/ guess) + guess) / 2.0;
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

我们一直在探讨使用循环来影响程序控制流的方法。事实上，循环本身什么也不做。循环体必须执行任务，循环才能完成某项工作。在本节中，我们将探讨三种在循环中经常执行的任务——计数、求和和跟踪前一个值。

### 计数

循环中常见的任务是跟踪循环执行的次数。例如，下面的程序片段读取并计数输入字符，直到遇到句点。（inChar的类型是char；count的类型是int。）本示例中的循环有一个计数器变量，但该循环不是计数控制循环，因为该变量未用作循环控制变量。

```
count = 0; // Initialize counter
cin.get(inChar); // Read the first character
while (inChar != '.')
{
    count++; // Increment counter
    cin.get(inChar); // Get the next character
}
```

循环持续到读取句点为止。循环结束后，**count**包含的数值比读取的字符数少1。也就是说，它计算字符数，直到但不包括哨兵值（句点）。请注意，如果句点是第一个字符，则不会进入循环体，**count**包含0，这正是应有的结果。我们在此使用预读，因为循环是哨兵控制的。

本示例中的计数器变量称为**迭代计数器**，因为其值等于循环的迭代次数。

> **迭代计数器** 每次循环迭代时递增的计数器变量。

根据我们的定义，计数控制循环的循环控制变量是一个迭代计数器。但是，正如您刚才看到的，并非所有迭代计数器都是循环控制变量。

### 求和

另一种常见的循环任务是对一组数据值求和。请注意，在下面的示例中，无论循环如何控制，求和操作的写法都是相同的。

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

在循环开始前，我们将sum初始化为0，以便第一次执行循环体时，语句

```
sum = sum + number;
```

将sum的当前值（0）与number相加，从而生成sum的新值。整个代码片段执行完毕后，sum包含读取的十个值的总和，count包含11，number包含最后读取的值。

在前面的示例中，count在每次迭代中都会递增。对于count的每个新值，都有一个新的number值。这是否意味着我们可以将count减1并检查number的先前值？不。一旦将新值读入number，先前的值就永远消失了——除非我们将其保存在另一个变量中。我们将在下一节中了解如何做到这一点。

让我们看另一个示例。我们想要计数并求和数据集中的前十个奇数。我们需要测试每个数字，看它是偶数还是奇数。（我们可以使用取模运算符来判断：如果number % 2等于1，则number是奇数；否则，它是偶数。）如果输入值是偶数，我们不执行任何操作。如果它是奇数，我们递增计数器并将值添加到求和中。我们使用标志来控制循环，因为这不是一个普通的计数控制循环。以下是应用程序及其输出的清单。

```
//*******************************************************************
// This program reads and sums odd numbers until 10 numbers
// have been read.
//*******************************************************************
#include <iostream>
using namespace std;
int main()
{
   int count = 0;          // Initialize event counter
   int sum = 0;       // Initialize sum
   bool lessThanTen = true; // Initialize loop control flag
   int number;          // Used for reading
   cout << "Enter a data set that contains at least 10 odd numbers"
      << endl;
   while (lessThanTen)
   {
      cin >> number;     // Get the next value
      if (number % 2 == 1) // Is the value odd?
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

### 示例输出：

```
Enter a data set that contains at least 10 odd numbers
21 23 25 35 39 22 44 97 99 99 21 35 46 99
The sum of the first 10 odd numbers is 494.
```

在本示例中，计数器变量的值与循环执行的次数之间没有关系。我们本可以这样写While表达式：

`while (count < 10)`

但这可能会误导读者，让他们认为循环以正常方式进行计数控制。相反，我们使用标志lessThanTen来控制循环，以强调只有在读取奇数时才会递增count。本示例中的计数器是一个事件计数器；它初始化为0并递增

