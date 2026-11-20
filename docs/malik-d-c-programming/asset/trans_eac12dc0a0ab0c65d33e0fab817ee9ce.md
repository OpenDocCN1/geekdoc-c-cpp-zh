

```
cout << endl;
```

在 (a) 中，`while` 循环不产生任何输出，该语句永远不会执行。在 (b) 中，`do...while` 循环输出数字 11，并将 `i` 的值更改为 16。这是预期的，因为在 `do...while` 中，该语句必须 *始终* 至少执行一次。

`do...while` 循环可用于输入验证。假设程序提示用户输入一个测试分数，该分数必须大于或等于 0 且小于或等于 50。如果用户输入的分数小于 0 或大于 50，则应提示用户重新输入分数。以下 `do...while` 循环可用于实现此目标：

```
int score;

do
{
    cout << "Enter a score between 0 and 50: ";
    cin >> score;
    cout << endl;
}
while (score < 0 || score > 50);
```

## 示例 5-20

### 3 和 9 的整除性测试

假设 $m$ 和 $n$ 是整数且 $m$ 非零。如果存在某个整数 $I$ 使得 $n = mI$，则称 $m$ 为 $n$ 的 **除数**；也就是说，当 $m$ 整除 $n$ 时，余数为 0。

设 $n = a_d 10^d + a_{d-1} 10^{d-1} + \dots + a_0$ 为一个整数。设 $s = a_d + a_{d-1} + \dots + a_1 + a_0$ 为 $n$ 的各位数字之和。已知如果 $s$ 能被 3 和 9 整除，则 $n$ 能被 3 和 9 整除。换句话说，一个整数能被 3 和 9 整除，当且仅当其各位数字之和能被 3 和 9 整除。

例如，假设 $n = 27193257$。则 $s = 2 + 7 + 1 + 9 + 3 + 2 + 5 + 7 = 36$。因为 36 既能被 3 整除也能被 9 整除，所以 27193257 既能被 3 整除也能被 9 整除。

接下来，我们编写一个程序，通过先求出正整数的各位数字之和，然后检查该和是否能被 3 和 9 整除，来判断该正整数是否能被 3 和 9 整除。

要找出正整数的各位数字之和，我们需要提取该数的每一位数字。考虑数字 951372。注意，$951372 \, \% \, 10 = 2$，即 951372 的个位数字。还要注意，$951372 / 10 = 95137$；也就是说，当数字除以 10 时，会移除其最后一位数字。接下来，我们对数字 95137 重复此过程。当然，我们需要将提取的数字相加。

假设 sum 和 num 是 int 变量，且正整数存储在 num 中。因此，我们有以下用于求各位数字之和的算法：

```
sum = 0;
do
{
    sum = sum + num % 10; // extract the last digit and add it to sum
    num = num / 10;       // remove the last digit
} while (num > 0);
```

使用此算法，我们可以编写以下程序，该程序使用 do...while 循环来实现前述整除性测试算法。

```
//Program: Divisibility test by 3 and 9
#include <iostream>
using namespace std;
int main()
{
    int num, temp, sum;
    cout << "Enter a positive integer: ";
    cin >> num;
    cout << endl;
    temp = num;
    sum = 0;
    do
    {
        sum = sum + num % 10; //extract the last digit
        num = num / 10;       //remove the last digit
    }
    while (num > 0);
    cout << "The sum of the digits = " << sum << endl;
    if (sum % 9 == 0)
        cout << temp << " is divisible by 3 and 9" << endl;
    else if (sum % 3 == 0)
        cout << temp << " is divisible by 3, but not 9" << endl;
    else
        cout << temp << " is not divisible by 3 or 9" << endl;
}
```

### 示例运行 1

输入一个正整数：27193257

各位数字之和 = 36

27193257 能被 3 和 9 整除

### 示例运行 2

输入一个正整数：609321

各位数字之和 = 21

609321 能被 3 整除，但不能被 9 整除

### 示例运行 3

输入一个正整数：161905102

各位数字之和 = 25

161905102 不能被 3 或 9 整除

## 选择合适的循环结构

三种循环在 C++ 中都有其适用场景。如果你知道，或者程序可以预先确定所需的重复次数，则 **for** 循环是正确的选择。如果你不知道，且程序无法预先确定所需的重复次数，且次数可能为 0，则 **while** 循环是正确的选择。如果你不知道，且程序无法预先确定所需的重复次数，且次数至少为 1，则 **do...while** 循环是正确的选择。

## break 和 continue 语句

**break** 语句在 **switch** 结构中执行时，可立即退出 **switch** 结构。同样，你可以在 **while**、**for** 和 **do...while** 循环中使用 **break** 语句来立即退出循环结构。**break** 语句通常用于两个目的：

- 提前退出循环。
- 跳过 **switch** 结构的其余部分。

**break** 语句执行后，程序继续执行结构后的第一条语句。在循环中使用 **break** 语句可以消除对某些（标志）变量的使用。以下 C++ 代码段有助于说明这一想法。（假设所有变量均已正确声明。）

```
sum = 0;
isNegative = false;

cin >> num;

while (cin && !isNegative)
{
    if (num < 0) //if num is negative, terminate the loop
        //after this iteration
    {
        cout << "Negative number found in the data." << endl;
        isNegative = true;
    }
    else
    {
        sum = sum + num;
        cin >> num;
    }
}
```

这个 while 循环旨在求一组正数的和。如果数据集中包含负数，则循环会随一条适当的错误消息终止。这个 while 循环使用标志变量 isNegative 来指示负数的存在。变量 isNegative 在 while 循环之前初始化为 false。在将 num 加到 sum 之前，会检查 num 是否为负数。如果 num 为负数，则屏幕上会显示一条错误消息，并将 isNegative 设置为 true。在下一次迭代中，当对 while 语句中的表达式求值时，其结果为 false，因为 !isNegative 为 false。（注意，因为 isNegative 为 true，所以 !isNegative 为 false。）

以下 while 循环在不使用变量 isNegative 的情况下编写：

```
sum = 0;
cin >> num;

while (cin)
{
    if (num < 0) //if num is negative, terminate the loop
    {
        cout << "Negative number found in the data." << endl;
        break;
    }

    sum = sum + num;
    cin >> num;
}
```

在这种形式的 while 循环中，当发现负数时，if 语句中的表达式求值为 true；在打印适当消息后，break 语句终止循环。（在循环中执行 break 语句后，循环中的其余语句将被丢弃。）

`break` 语句是避免使用额外变量来控制循环并产生优雅代码的有效方法。但是，`break` 语句在循环中必须非常谨慎地使用。在循环中过度使用这些语句会产生意大利面条代码（带有许多退出条件的循环），这可能非常难以理解和管理。使用 `break` 语句时应格外小心，并确保使用 `break` 语句能使代码更易读而非更难读。如果不确定，请不要使用 `break` 语句。

`continue` 语句用于 `while`、`for` 和 `do...while` 结构。当在循环中执行 `continue` 语句时，它会跳过循环中的其余语句，并进入循环的下一次迭代。在 `while` 和 `do...while` 结构中，`expression`（即循环继续测试）会在 `continue` 语句之后立即求值。在 `for` 结构中，`update statement` 会在 `continue` 语句之后执行，然后执行循环 `condition`（即循环继续测试）。

如果前面的程序段遇到负数，`while` 循环将终止。如果你想丢弃负数并读取下一个数字，而不是终止循环，请将 `break` 语句替换为 `continue` 语句，如以下示例所示：

```
sum = 0;
cin >> num;

while (cin)
{
    if (num < 0)
    {
        cout << "Negative number found in the data." << endl;
        cin >> num;
        continue;
    }

    sum = sum + num;
    cin >> num;
}
```

如前所述，三种循环在 C++ 中都有其适用场景，且一种循环通常可以替换另一种。然而，`continue` 语句的执行正是 `while` 和 `do...while` 结构与 `for` 结构不同之处。当在 `while` 或 `do...while` 循环中执行 `continue` 语句时，更新语句可能不会执行。在 `for` 结构中，更新语句 *始终* 执行。

