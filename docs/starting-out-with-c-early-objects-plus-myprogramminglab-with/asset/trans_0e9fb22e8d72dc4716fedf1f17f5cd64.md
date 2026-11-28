

正如我们所指示的，程序 3-18 创建的输出最多允许显示五位有效数字，并在八个字符宽的字段中右对齐打印。然而，结果显然不是我们想要的。稍后，我们将介绍另一个提供对输出格式更多控制的操纵符。

## fixed 操纵符

如果数字太大，无法使用 `setprecision` 指定的位数来打印，许多系统会以科学计数法打印它。例如，以下是使用较大数字作为输入时程序 3-18 的输出。

```
Enter the sales for day 1: 145678.99[Enter]
Enter the sales for day 2: 205614.85[Enter]
Enter the sales for day 3: 198645.22[Enter]
----------------------------------------
Sales Figures
Day 1: 1.4568e+005
Day 2: 2.0561e+005
Day 3: 1.98645e+005
Total: 5.4994e+005
```

为防止这种情况，你可以使用另一个流操纵符 `fixed`，它指示浮点输出应以 `fixed-point`，即十进制，`notation` 打印。

```
cout << fixed;
```

然而，关于 `fixed` 操纵符最重要的是，当它与 `setprecision` 操纵符一起使用时，`setprecision` 的行为会发生变化。它指定浮点数小数点后要显示的位数，而不是要显示的总位数。这通常是我们想要的。例如，如果我们将程序 3-18 的第 25 行重写为

```
cout << fixed << setprecision(2);
```

并使用相同的示例数据重新运行程序，我们将得到以下结果：

```
Enter the sales for day 1: 321.57[Enter]
Enter the sales for day 2: 269.60[Enter]
Enter the sales for day 3: 307.00[Enter]
----------------------------------------
Sales Figures
Day 1: 321.57
Day 2: 269.60
Day 3: 307.00
Total: 898.17
```

通过一起使用 `fixed` 和 `setprecision`，我们得到了所需的输出。然而，请注意，在此示例中，我们将精度设置为 2，即我们希望看到的小数位数，而不是 5。

## showpoint 操纵符

默认情况下，浮点数不显示尾随零，且没有小数部分的浮点数不显示小数点。例如，这段代码

```
double x = 456.0;
cout << x << endl;
```

只会显示 456，除此之外不再显示其他内容。

另一个有用的操纵符 showpoint 允许覆盖这些默认设置。当使用 showpoint 时，它指示对于浮点数应打印小数点和小数位数，即使显示的值没有小数位数。以下是添加 showpoint 操纵符后的相同代码。

```
double x = 456.0;
cout << showpoint << x << endl;
```

它显示以下输出：

456.000

显示三个零是因为如果我们不指定想要多少位小数，将显示六位有效数字。我们可以一起使用 fixed、showpoint 和 setprecision 操纵符，如下所示，以更好地控制输出的外观。

```
double x = 456.0;
cout << fixed << showpoint << setprecision(2) << x << endl;
```

此版本的代码产生以下输出：

456.00

程序 3-19 进一步说明了这些操纵符的用法。与 setprecision 类似，fixed 和 showpoint 操纵符将保持生效，直到程序员显式更改它们为止。

## 程序 3-19

```
// This program illustrates the how the showpoint, setprecision, and
// fixed manipulators operate both individually and when used together.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   double x = 6.0;

   cout << x << endl;
   cout << showpoint << x << endl;
   cout << setprecision(2) << x << endl;
   cout << fixed << x << endl;
   return 0;
}
```

## 程序输出

6
6.00000
6.000
6.0
6.00

当在第 11 行第一次打印 x 时，尚未设置任何操纵符。因此，由于显示的值不需要小数位数，只显示数字 6。当在第 12 行第二次打印 x 时，已设置 showpoint 操纵符，因此显示小数点后跟零。但是，由于尚未设置 setprecision 操纵符，我们无法控制要打印多少个零，因此显示 6.00000。当在第 13 行第三次打印 x 时，已设置 setprecision 操纵符。但是，由于尚未设置 fixed 操纵符，setprecision(2) 表示应显示两位有效数字，因此显示 6.0。最后，当在第 14 行最后一次打印 x 时，fixed 和 setprecision 操纵符都已设置，指定要打印恰好两位小数，因此显示 6.00。

实际上，当同时使用 fixed 和 setprecision 操纵符时，没有必要使用 showpoint 操纵符。例如，

```
cout << fixed << setprecision(2);
```

将自动在两位小数之前显示小数点。然而，许多程序员仍然更喜欢像这里所示这样使用它：

```
cout << fixed << showpoint << setprecision(2);
```

## left 和 right 操纵符

通常，如你所见，输出是右对齐的。这意味着如果打印字段大于要显示的值，则该值将打印在字段的最右侧，前面带有空格。有时，你可能希望强制将值打印在字段的左侧，右侧用空格填充。为此，你可以使用 left 操纵符。它将保持生效，直到你使用 right 操纵符将其设置回去。这些操纵符可以用于任何类型的值，甚至字符串。程序 3-20 说明了 left 和 right 操纵符。它还说明 fixed、showpoint 和 setprecision 操纵符对整数无效，仅对浮点数有效。

## 程序 3-20

```
// This program illustrates the use of the left and right manipulators.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
#include <string> // Header file needed to use string objects
using namespace std;

int main()
{
   string month1 = "January",
          month2 = "February",
          month3 = "March";

   int days1 = 31,
       days2 = 28,
       days3 = 31;

   double high1 = 22.6,
          high2 = 37.4,
          high3 = 53.9;
```

```
Program 3-20 (continued)

20    cout << fixed << showpoint << setprecision(1);
21    cout << "Month   Days   High\n";
22
23    cout << left << setw(12) << month1
24         << right << setw(4) << days1 << setw(9) << high1 << endl;
25    cout << left << setw(12) << month2
26         << right << setw(4) << days2 << setw(9) << high2 << endl;
27    cout << left << setw(12) << month3
28         << right << setw(4) << days3 << setw(9) << high3 << endl;
29
30    return 0;
31 }
32
```

| 月份 | 天数 | 高温 |
|---|---|---|
| January | 31 | 22.6 |
| February | 28 | 37.4 |
| March | 31 | 53.9 |

第 13 章介绍了其他流操纵符和输出格式化方法。然而，本章介绍的操纵符通常足以产生你想要的输出。表 3-12 总结了这六个操纵符。

| 流操纵符 | 描述 |
|---|---|
| setw(n) | 为下一个输出值设置最小打印字段宽度为 n。 |
| fixed | 以定点（即小数）形式显示浮点数。 |
| showpoint | 即使没有小数部分，也会为浮点数显示小数点和尾随零。 |
| setprecision(n) | 设置浮点数的精度。 |
| left | 使后续输出左对齐。 |
| right | 使后续输出右对齐。 |

## 检查点

- 3.24 编写带有流操纵符的 cout 语句，执行以下操作：
  - A) 在九个空格宽的字段中以两位小数精度显示数字 34.789。
  - B) 在五个空格宽的字段中以三位小数精度显示数字 7.0。应显示小数点和任何尾随零。
  - C) 以定点表示法显示数字 5.789e+12。
  - D) 在七个空格宽的字段中左对齐显示数字 67。

