

下面的程序会读取输入，直到用户输入哨兵值，然后计算并打印平均值。

### ch04/sentinel.cpp

```
#include <iostream>
using namespace std;
int main()
{
    double sum = 0;
    int count = 0;
    double salary = 0;
    cout << "Enter salaries, -1 to finish: ";
    while (salary != -1)
    {
        cin >> salary;
        if (salary != -1)
        {
            sum = sum + salary;
            count++;
        }
    }
    if (count > 0)
    {
        double average = sum / count;
        cout << "Average salary: " << average << endl;
    }
    else
    {
        cout << "No data" << endl;
    }
    return 0;
}
```

### 程序运行：

```
Enter salaries, -1 to finish: 10 10 40 -1
Average salary: 20
```

数值哨兵只有在输入有某种限制时才有效。不过，在许多情况下并没有这种限制。假设你想计算一个可能包含0或负值的数据集的平均值。那么你不能使用0或-1来表示输入的结束。

在这种情况下，你可以读取输入数据，直到输入失败。如你在第3.8节中所见，条件

```
cin.fail()
```

如果前一次输入失败，则该条件为真。例如，假设输入是用这些语句读取的：

```
double value;
cin >> value;
```

如果用户输入的值不是数字（例如q），则输入失败。

你可以使用布尔变量来控制循环。在进入循环前将其设置为true，然后设置为false以退出循环。

我们现在遇到了额外的复杂性。只有在进入循环并尝试读取输入后，你才知道输入失败了。为了记住失败，请使用布尔变量：

```
cout << "Enter values, Q to quit: ";
bool more = true;
while (more)
{
   cin >> value;
   if (cin.fail())
   {
      more = false;
   }
   else
   {
      Process value.
   }
}
```

有些程序员不喜欢引入布尔变量来控制循环。第153页的专题4.2展示了退出循环的另一种机制。但是，在读取输入时，有一种更简单的方法。表达式

```
cin >> value
```

可以用于条件中。如果在读取value后cin没有失败，则其求值为true。因此，你可以用以下循环读取并处理一组输入：

```
cout << "Enter values, Q to quit: ";
while (cin >> value)
{
   Process value.
}
```

这个循环适用于处理单个输入序列。你将在第8章了解更多关于读取输入的内容。

![](img/a735f9b626e35f219906b2e4385b73b7_179_0.png)

- 21. 当提示输入值时，如果用户立即输入-1，sentinel.cpp程序会打印什么？
- 22. 为什么sentinel.cpp程序有两个形式为salary != -1的检查？
- 23. 如果将sentinel.cpp中salary变量的定义更改为double salary = -1;，会发生什么？
- 24. 我们提示用户"Enter values, Q to quit."。当用户输入不同的字母时会发生什么？
- 25. 用于读取一系列值的以下循环有什么问题？

```
cout << "Enter values, Q to quit: ";
while (!(cin.fail()))
{
   double value;
   cin >> value;
   sum = sum + value;
   count++;
}
```

立即练习 现在你可以尝试本章末尾的练习：R4.10、P4.6、P4.7。

## 专题 4.1

### 清除失败状态

![](img/a735f9b626e35f219906b2e4385b73b7_180_0.png)

当输入操作失败后，所有后续输入操作也会失败。如果你想读取两个数字序列并使用字母作为哨兵，则需要在读取第一个哨兵后清除失败状态。调用clear函数：

```
cout << "Enter values, Q to quit.\n";
while (cin >> values)
{
   Process input.
}
cin.clear();
```

假设用户输入了30 10 5 Q。输入Q导致了失败。因为只有成功处理的字符才会从输入中移除，Q字符仍然存在。将其读入一个虚拟变量：

```
string sentinel;
cin >> sentinel;
```

现在你可以继续读取更多输入。

## 专题 4.2

### 循环与一半问题和break语句

![](img/a735f9b626e35f219906b2e4385b73b7_180_1.png)

有些程序员不喜欢由布尔变量控制的循环，例如：

```
bool more = true;
while (more)
{
   cin >> value;
   if (cin.fail())
      more = false;
   else
   {
      Process value.
   }
}
```

循环终止的实际测试在循环中间，而不是在顶部。这被称为循环与一半，因为必须进入循环一半才能知道是否需要终止。

作为替代方案，你可以使用break保留字。

```
while (true)
{
   cin >> value;
   if (cin.fail()) { break; }
   Process value.
}
```

break语句跳出封闭循环，与循环条件无关。在循环与一半的情况下，break语句可能有益。但是，很难制定明确的规则来判断何时安全使用、何时应避免使用。本书不使用break语句。

## 输入和输出重定向

![](img/a735f9b626e35f219906b2e4385b73b7_181_0.png)

考虑`sentinel`程序，它计算输入序列的平均值。如果你使用这样的程序，那么很可能你已经在文件中拥有这些值，再全部输入一遍似乎很可惜。你的操作系统的命令行界面提供了一种方法，将文件链接到程序的输入，就好像文件中的所有字符都是由用户实际输入的一样。如果你输入

```
sentinel < numbers.txt
```

程序将被执行。其输入指令不再期望来自键盘的输入。所有输入命令都从文件`numbers.txt`获取输入。这个过程称为*输入重定向*。

> 使用输入重定向从文件读取输入。使用输出重定向将程序输出捕获到文件中。

输入重定向是测试程序的绝佳工具。当你开发程序并修复其错误时，每次运行程序都重复输入相同的输入很无聊。花几分钟将输入放入文件，并使用重定向。

你也可以重定向输出。在这个程序中，这不是很有用。如果你运行

```
sentinel < numbers.txt > output.txt
```

文件`output.txt`包含输入提示和输出，例如

```
Enter a value. -1 to finish: Enter a value, -1 to finish:
Enter a value. -1 to finish: Enter a value, -1 to finish:
Average: 15
```

但是，重定向输出对于产生大量输出的程序显然很有用。你可以打印包含输出的文件，或在提交评分前对其进行编辑。

## 4.6 问题解决：分镜脚本

当你设计一个与用户交互的程序时，你需要为该交互制定计划。用户提供哪些信息，以及按什么顺序？你的程序会显示哪些信息，以及以什么格式？当出现错误时应该发生什么？程序何时退出？

> 分镜脚本由动作序列中每个步骤的带注释草图组成。

这种规划类似于电影或电脑游戏的开发，其中使用*分镜脚本*来规划动作序列。分镜脚本由显示每个步骤草图的面板组成。注释解释正在发生的事情并记录任何特殊情况。分镜脚本也用于软件开发——参见图6。

在开始设计程序时，制作分镜脚本非常有帮助。你需要问自己，为了计算程序用户想要的答案，你需要哪些信息。你需要决定如何呈现这些答案。这些是在设计计算答案的算法之前需要解决的重要考虑因素。

> 开发分镜脚本有助于你理解程序所需的输入和输出。

让我们看一个简单的例子。我们想编写一个程序，帮助用户解决诸如“一品脱中有多少汤匙？”或“30厘米是多少英寸？”之类的问题。

用户提供哪些信息？

- 要转换的数量和单位
- 要转换到的单位

