

可读性是优秀程序的标志之一。

当我们在一个 If 内部放置另一个 If 时，我们就创建了一个 *嵌套控制结构*。控制结构的嵌套很像搅拌碗，较小的碗被放入较大的碗中。以下是用伪代码编写的示例：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_299_0.png)

一般来说，任何涉及 *多分支*（超过两种可选行动方案）的问题都可以使用嵌套 If 语句来编码。例如，要根据月份编号打印月份名称，我们可以使用一系列 If 语句（非嵌套）：

```cpp
if (month == 1)
    cout << "January";
if (month == 2)
    cout << "February";

if (month == 3)
    cout << "March";
...
if (month == 12)
    cout << "December";
```

但等效的嵌套 If 结构，

```cpp
if (month == 1)
    cout << "January";
else
    if (month == 2)    // Nested If
        cout << "February";
    else
        if (month == 3)    // Nested If
            cout << "March";
        else
            if (month == 4)    // Nested If
.
.
.
```

它更高效，因为它进行的比较更少。第一个版本——即一系列独立的 If 语句——始终会测试每个条件（全部 12 个），即使第一个条件已满足。相比之下，嵌套 If 方案在选择一个替代方案后会跳过所有剩余的比较。尽管现代计算机速度很快，但许多应用程序需要大量计算，低效算法可能会浪费数小时的计算机时间。始终要留意让程序更高效的方法，只要这样做不会让其他程序员难以理解。通常，为了可读性，牺牲一点效率是更好的选择。

在上一个示例中，注意 then 和 else 子句的缩进如何导致语句不断向右移动。或者，我们可以使用一种特殊的缩进风格来处理深度嵌套的 If-Then-Else 语句，以表明这种复杂的分支结构只是在一组替代方案中选择一种。这种通用的多分支被称为 If-Then-Else-If 控制结构：

```cpp
if (month == 1)
    cout << "January";
else if (month == 2)    // Nested If
    cout << "February"; // Nested If
else if (month == 3)    // Nested If
    cout << "March";    // Nested If
else if (month == 4)
    .
    .
    .
else
    cout << "December";
```

这种风格防止缩进不断向右延伸。更重要的是，它直观地传达了我们正在基于变量 month 使用 12 个分支的想法。

需要注意序列 If 语句与嵌套 If 之间的一个区别：一系列 If 语句可以选择多个替代方案，但嵌套 If 只能选择一个选项。要了解这一点为何重要，请考虑填写问卷的类比。有些问题类似于一系列 If 语句，要求你圈出适用于你的列表中的所有项目（例如所有爱好）。其他问题要求你只圈出列表中的一个项目（例如你的年龄段），因此类似于嵌套 If 结构。这两种问题都出现在编程问题中。能够识别所问的是哪种类型的问题，可以让你立即选择合适的控制结构。

嵌套 If 的另一个特别有用的用途是，当你想从一系列连续的值范围中进行选择时。例如，假设我们想根据以下信息打印适合室外温度的活动：

| Activity | Condition |
| :--- | :--- |
| 游泳 | temperature > 85 |
| 网球 | 70 < temperature <= 85 |
| 高尔夫 | 32 < temperature <= 70 |
| 滑雪 | 0 < temperature <= 32 |
| 跳舞 | temperature <= 0 |

乍一看，你可能想为每个温度范围编写单独的 If 语句。然而，仔细检查后会发现，这些条件是相互依赖的。也就是说，如果执行了其中一个语句，则不应执行其他任何语句。我们实际上是在一组可能性中选择一个替代方案——正是可以使用嵌套 If 结构作为多分支的那种情况。这个问题与我们之前根据编号打印月份名称的示例之间的唯一区别是，我们必须在分支的 If 表达式中检查数字范围。

当范围是连续时，我们可以利用这一事实来使代码更高效。我们按范围的连续顺序排列分支。然后，如果到达了某个特定分支，我们知道前面的范围已被排除在考虑之外。因此，If 表达式只需将温度与每个范围的最小值进行比较。要了解其工作原理，请查看以下 Activity 程序。

//****************Activity program
// This program outputs an appropriate activity
// for a given temperature
//************************************************
#include <iostream>
using namespace std;

int main()
{
   int temperature; // The outside temperature

   // Read and echo temperature
   cout << "Enter the outside temperature: " << endl;
   cin >> temperature;
   cout << "The current temperature is " << temperature << endl;

   // Print activity
   cout << "The recommended activity is ";
   if (temperature > 85)
      cout << "swimming." << endl;
else if (temperature > 70)
    cout << "tennis." << endl;
else if (temperature > 32)
    cout << "golf." << endl;
else if (temperature > 0)
    cout << "skiing." << endl;
else
    cout << "dancing." << endl;
return 0;
}

要了解此程序中 If-Then-Else-If 结构的工作原理，请考虑测试 **温度** 是否大于 70 的分支。如果到达了该分支，我们知道 **温度** 必须小于或等于 85，因为该条件会导致采用这个特定的 **else** 分支。因此，我们只需测试 **温度** 是否高于该范围的底部（> 70）。如果该测试失败，那么我们进入下一个 else 子句，知道 **温度** 必须小于或等于 70。每个后续分支检查其范围的底部，直到我们到达最终的 **else**，它处理所有剩余的可能性。

然而，如果范围不是连续的，我们必须将数据值与每个范围的最高值和最低值进行比较。我们仍然使用 If-Then-Else-If，因为它是从多个可能性中选择单个分支的最佳结构，并且我们可以按连续顺序排列范围，以便人类读者更容易遵循。在这种情况下，当范围之间存在间隙时，无法减少比较次数。

## 悬空 else

当 If 语句嵌套时，你可能会对 **if-else** 配对感到困惑。也就是说，一个 **else** 属于哪个 if？例如，假设如果学生的平均分低于 60，我们想打印 "Failing"；如果平均分至少为 60 但小于 70，我们想打印 "Passing but marginal"；如果平均分为 70 或更高，我们不想打印任何内容。我们使用嵌套在 If-Then 中的 If-Then-Else 来编码此信息：

```cpp
if (average < 70.0)
    if (average < 60.0)
        cout << "Failing";
    else
        cout << "Passing but marginal";
```

我们如何知道 **else** 属于哪个 **if**？以下是 C++ 编译器遵循的规则：在没有花括号的情况下，**else** 始终与最接近的前一个没有已配对 **else** 的 **if** 配对。我们缩进代码以反映这种配对。

假设我们这样编写片段：

```cpp
if (average >= 60.0) // Incorrect version
    if (average < 70.0)
        cout << "Passing but marginal";
    else
        cout << "Failing";
```

在这里，我们希望 else 分支附加到外部 If 语句，而不是内部 If，因此我们按看到的方式缩进代码。当然，缩进不影响代码的执行。尽管 else 与第一个 if 对齐，但编译器将其与第二个 if 配对。紧跟在嵌套 If-Then 后面的 else 称为悬空 else。它在逻辑上不属于嵌套 If，但由编译器将其附加到该 If 上。

要将 else 附加到第一个 if 而不是第二个 if，可以将外部 then 子句转换为一个块：

```cpp
if (average >= 60.0) // Correct version
{
    if (average < 70.0)
        cout << "Passing but marginal";
}
else
    cout << "Failing";
```

{} 对表示内部 If 语句已完成，因此 else 必须属于外部 if。

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_303_0.png)

- 5.4.1 嵌套分支的用途是什么？（第 203–205 页）
- 5.4.2 编写嵌套 If 语句，打印消息指示温度是否低于冰点、处于冰点、高于冰点但未沸腾，或沸腾及以上。（第 203–205 页）
- 5.4.3 当一个 If 语句位于另一个 If 语句内部时，我们拥有哪种类型的控制结构？（第 203 页）
- 5.4.4 当我们有许多（超过 2 个）可选行动方案时，使用哪种类型的分支控制结构？（第 204 页）
- 5.4.5 C++ 编译器使用以下规则解决什么问题：在没有

