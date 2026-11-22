

```
break;
sum = sum + number;
}
cout << "Sum of " << j-1 << " numbers in set-number" << i
<< "= " << sum << endl;
}
return 0;
}
```

## 输入输出

Enter five numbers for set-number1
1
2
3
-4
Sum of 3 numbers in set-number1 = 6
Enter five numbers for set-number2
1
2
3
4
-5
Sum of 4 numbers in set-number2 = 10

## 说明

在程序 6.13 中，number、i、j 和 sum 被声明为 int 类型的变量。该程序用于接受两组数字，每组最多包含五个数字，并在输入负数（-ve number）之前求出每组中正数（+ve numbers）的和。需要注意的是，该问题要求嵌套两个循环。外层循环用于选择每组数字，内层循环用于接受外层循环所选组的元素。变量 i 和 j 分别充当外层循环和内层循环的控制变量。变量 number 用于收集一组中的每个数字，sum 用于在输入负数之前收集各组中正数的和。
最初，外层循环控制变量 i 取值 1，表示第一组。然后内层循环控制变量 j 从 1 到 5 变化，使我们能够接受第一组最多五个数字并求出这些数字的和。重要的是，在内层循环中包含了 break 语句。当输入的数字为负数时，该语句将被执行。因此，一旦为某组输入了负数，内层循环就会被提前退出。在这种情况下，变量 sum 将收集该组少于预期五个数字的和。这对第二组也同样适用。
由于 break 语句包含在内层循环中，我们注意到它只会导致内层循环提前退出。

## 嵌套循环中的 continue 语句：

我们也已了解 continue 语句在单个循环中的工作原理。即使在循环嵌套的情况下，许多编程场景也需要使用它。需要注意的是，continue 语句也只影响其所在的循环。

## 内层循环中包含的 continue 语句：

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        if (test-expression3)
            continue;
        statements-2;
    }
    statements-1;
}
```

## 外层循环中包含的 continue 语句：

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        statements-2;
    }
    if (test-expression3)
        continue;
}
statements;
```

## 程序 6.14 用于说明嵌套循环中 continue 语句的用法

```
#include <iostream.h>
int main(void)
{
    int number, i, j, sum, count;
    for(i = 1; i <= 2; i++)
    {
        sum = 0;
        count = 0;
        cout << "Enter five numbers for set-number" << i << endl;
        for(j = 1; j <= 5; j++)
        {
            cin >> number;
            if (number < 0)
                continue;
            count++;
            sum = sum + number;
        }
        cout << "sum of " << count << " +ve numbers in set-number"
        << i << " = " << sum << endl;
    }
    return 0;
}
```

## 输入输出

Enter five numbers for set-number1
1
2
3
-4
5

sum of +ve numbers in set-number1 = 11

Enter five numbers for set-number2
1
2
-3
-4
5

sum of +ve numbers in set-number2 = 8

## 说明

在程序 6.14 中，number、i、j 和 sum 被声明为 int 类型的变量。该程序用于接受两组数字，每组最多包含五个数字，并求出每组中仅正数（+ve numbers）的和，忽略负数（–ve numbers，如果有）。与程序 6.13 的情况一样，该问题要求嵌套两个循环：外层循环用于选择每组数字，内层循环用于接受外层循环所选组的元素。变量 i 和 j 分别充当外层循环和内层循环的控制变量。变量 number 用于收集一组中的每个数字，变量 sum 收集各组中仅正数的和，忽略负数（如果有）。最初，外层循环控制变量 i 取值 1，表示第一组。然后内层循环控制变量 j 从 1 到 5 变化，使我们能够接受第一组最多五个数字并求出正数的和。重要的是，在内层循环中包含了 continue 语句。当输入的数字为负数时，该语句将被执行。因此，一旦为某组输入了负数，内层循环中其后的语句将被跳过，控制权返回到内层循环本身的开头。如果输入了负数，变量 sum 将收集该组少于预期五个数字的和。这对剩余的四组也同样适用。由于 continue 语句包含在内层循环中，我们注意到它只影响内层循环。

## 摘要

- 重复执行一段语句称为循环或迭代。
- 初始化、条件和更新是构建有效循环所需的三个组成部分。更重要的是，这三者都应至少共享一个变量。
- C++ 提供三种循环结构，即 for 循环、while 循环和 do-while 循环。
- for 循环和 while 循环是预测试循环，而 do-while 循环是后测试循环。
- 在 `do-while` 循环的情况下，循环体中的语句保证至少执行一次，而前面的循环结构则不保证。
- 当预先知道迭代次数时，for 循环更可取，因为其结构简单。
- 循环可以嵌套，即一个循环可以用在另一个循环内。在这种情况下，内层循环会为外层循环变量的每个值完成一次。本质上，嵌套循环实现了语句执行的重复。
- `break` 语句在循环中使用时会导致循环提前退出。更重要的是，它应与 `if` 语句关联。
- `continue` 语句在循环中使用时会导致跳过其后的语句，在若干次迭代后循环完成。`continue` 语句也应与 `if` 语句关联。

## 复习问题

- 6.1 循环的必要性是什么？
- 6.2 区分选择结构和循环结构。
- 6.3 如何借助 `if` 和 `goto` 语句构建一个循环？
- 6.4 请列出构建循环所需的三个必要条件。
- 6.5 下面程序的输出将是什么：

```
int main(void)
{
    int i;
    for(i = 1; i < 10; i--)
    {
        cout << i;
        return 0;
    }
}
```

- 6.6 请附带语法解释 `for` 循环。
- 6.7 请附带语法解释 `while` 循环。
- 6.8 请解释 `do-while` 循环。
- 6.9 区分 `while` 循环和 `do-while` 循环。
- 6.10 为什么需要嵌套循环？
- 6.11 区分 `break` 和 `continue` 语句。

## 判断题

- 6.1 构建循环时，初始化、条件和更新三者缺一不可。
- 6.2 测试表达式总是与循环相关联。
- 6.3 缺少更新语句会导致无限循环。
- 6.4 `while` 循环至少执行一次。
- 6.5 `for` 循环是一种后测试循环结构。
- 6.6 Do-while 循环甚至一次都不执行该块。
- 6.7 for 循环可以嵌套在 while 循环中。
- 6.8 break 语句会导致其所在循环提前退出。
- 6.9 continue 语句只能在循环中使用。
- 6.10 for (i = 0; i < 9; i++).
  ```
  {
      continue;
  }
  ```
  是一条有效语句。
- 6.11 break 和 continue 语句都应与 if 语句关联。
- 6.12 continue 语句也会提前终止循环。

## 编程练习

- 6.1 编写一个程序来计算一个数的阶乘。
  示例
  输入 = 4，输出 = 24
- 6.2 编写一个程序来判断一个数是否为阿姆斯特朗数。
  （如果一个数的各位数字立方和等于该数本身，则称该数为阿姆斯特朗数。示例：153 = 1^3 + 5^3 + 3^3 = 1 + 125 + 27）。
- 6.3 编写一个程序来计算多位整数各位数字之和。
  示例 输入 = 2345，输出 = 14
- 6.4 编写一个程序来生成范围 m 和 n 中所有能被整数 d 整除的整数。
- 6.5 编写一个程序来生成整数 n 的所有除数。
- 6.6 编写一个程序来查找数字在数字中出现的次数。
- 6.7 编写一个程序来反转给定的整数。
  示例 输入 = 2345，输出 = 5432
- 6.8 编写一个程序来求序列的和：
  1 - 1/2 + 1/3 - 1/4 + ...
- 6.9 编写一个程序来求序列的和：
  1/3 + 3/7 + 5/11 + 7/15 + ...
- 6.10 编写一个程序来计算正弦级数：
  sin(x) = x - x^3/3! + x^5/5! - x^7/7! + x^9/9! - ...

