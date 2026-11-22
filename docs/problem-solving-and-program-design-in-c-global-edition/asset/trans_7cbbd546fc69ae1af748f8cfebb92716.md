

## EXAMPLE 4.5

以下赋值语句将值赋给两个int类型变量，in_range和is_letter。如果n的值在-10到10之间（不包括端点），变量in_range得到1（真）；如果ch是大写或小写字母，is_letter得到1（真）。

```c
in_range = (n > -10 && n < 10);
is_letter = ('A' <= ch && ch <= 'Z') ||
('a' <= ch && ch <= 'z');
```

第一个赋值语句中的表达式，如果n同时满足列出的两个条件（n大于-10且n小于10），则为真；否则，表达式为假。

第二个赋值语句中的表达式使用了逻辑运算符&&和||。||之前的子表达式，如果ch是大写字母则为真；||之后的子表达式，如果ch是小写字母则为真。因此，如果任一子表达式为真（即ch是字母），is_letter得到1（真）；否则，is_letter得到0（假）。你可以删除括号而不影响运算符求值的顺序，因为&&的优先级高于||。

## EXAMPLE 4.6

下面的语句，如果n是偶数，则将值1（真）赋给even（int类型）：

```c
even = (n % 2 == 0);
```

因为所有偶数都能被2整除，所以当n是偶数时，n除以2的余数（在C语言中为n % 2）为0。括号中的表达式将余数与0进行比较，因此当余数为0时其值为1（真），当余数非零时其值为0（假）。

## Complementing a Condition

你已看到如何通过在逻辑表达式前加上符号!来对其取补。你也可以通过仅更改其运算符来对简单条件取补。

## EXAMPLE 4.7

条件`item == SENT`的两种补形式是`! (item == SENT)`和`item != SENT`。

右侧形式是通过更改相等运算符（即将`==`更改为`!=`）得到的。

通常，更改相等或关系运算符来对简单条件取补是很容易的。关系运算符<=应更改为>，<应更改为>=，依此类推。对更复杂的表达式使用!运算符。

## EXAMPLE 4.8

对于年龄超过25岁的单身人士，条件

```c
status == 'S' && age > 25
```

为真。该条件的补是

```c
!(status == 'S' && age > 25)
```

### DeMorgan's Theorem

### 德摩根定理

德摩根定理为我们提供了一种简化上述逻辑表达式的方法。德摩根定理指出：

- expr1 && expr2的补写作comp1 || comp2，其中comp1是expr1的补，comp2是expr2的补。
- expr1 || expr2的补写作comp1 && comp2，其中comp1是expr1的补，comp2是expr2的补。

使用德摩根定理，我们可以将

```c
age > 25 && (status == 'S' || status == 'D')
```

的补写作

```c
age <= 25 || (status != 'S' && status != 'D')
```

原始条件对任何年龄超过25岁且单身或离婚的人都为真。补条件对任何年龄25岁或以下的人，或任何目前已婚的人都为真。

## EXERCISES FOR SECTION 4.2

## 第4.2节练习

### Self-Check

### 自测

- 1. 假设x为15.0，y为25.0，以下条件的值分别是多少？

```c
x != y
x < x
x >= y - x
x == y + x - y
```

- 2. 如果a为6，b为9，c为14，flag为1，求每个表达式的值。由于短路求值，这些表达式的哪些部分未被求值？
  - a. c == a + b || !flag
  - b. a != 7 && flag || c >= 6
  - c. !(b <= 12) && a % 2 == 0
  - d. !(a > 5) || c < a + b

- 3. 逐步求值示例4.2中的表达式4。
- 4. 对练习2中的每个表达式取补。如果适用，使用德摩根定理。
- 5. 如果p的值为100，q的值为50，则该语句将什么值赋给int类型变量ans？
  `ans = (p > 95) + (q < 95);`

此语句并非作为合理的赋值语句示例展示，而是一个对读者来说几乎没有意义的语句示例。然而，该语句在C语言中仍然是合法且可执行的，因为C语言使用整数来表示逻辑值真和假。

### Programming

### 编程

- 1. 编写表达式来测试以下每种关系。
  - a. age在18到21之间（包含端点）。
  - b. water小于1.5且大于0.1。
  - c. year能被4整除。（提示。使用%。）
  - d. speed不大于55。
  - e. y大于x且小于z。
  - f. w等于6或不大于3。

- 2. 为以下情况编写赋值语句：
  - a. 如果n小于-k或大于+k，则向between赋值0；否则，赋值1。
  - b. 如果digit是num的除数，则向divisor赋值1；否则，赋值0。
  - c. 如果ch是小写字母，则向lowercase赋值1；否则，赋值0。

## 4.3 The if Statement

## 4.3 if语句

你现在知道如何编写一个C表达式，它相当于诸如“静息心率是否超过每分钟75次？”这样的问题。接下来，我们需要探讨一种使用表达式的值来选择行动方案的方法。在C语言中，if语句是主要的选择控制结构。

### if Statement with Two Alternatives

### 具有两个分支的if语句

if语句

```c
if (rest_heart_rate > 75)
    printf("Keep up your exercise program!\n");
else
    printf("Your heart is doing well!\n");
```

从两个printf调用中选择一个。如果条件求值为1（真）（即rest_heart_rate大于75），则选择括号条件后面的语句；如果条件求值为0（假）（即rest_heart_rate不大于75），则选择else后面的语句。

flowchart 显示控制结构逐步执行的图表

图4.4a是前面if语句的流程图。流程图是使用方框和箭头来显示控制结构逐步执行的图表。流程图中的菱形方框表示决策。进入决策始终只有一条路径，出来有两条路径（标记为true和false）。矩形方框表示赋值语句或过程。

图4.4a显示，首先求值条件(rest_heart_rate > 75)。如果条件为真，程序控制沿标记为true的箭头，执行右侧的显示语句。如果条件为假，程序控制沿标记为false的箭头，执行左侧的显示语句。

图4.5显示了一个使用此if语句的程序。

### FIGURE 4.4 Flowcharts of if Statements with (a) Two Alternatives and (b) One Alternative

### 图4.4 具有(a)两个分支和(b)一个分支的if语句的流程图

![](img/e2e5ec857f54673e4aa2136a3f11f564_206_0.png)

### FIGURE 4.5 Program Using an if Statement for Selection

### 图4.5 使用if语句进行选择的程序

```c
/* Displays message about heart rate. */
#include <stdio.h>

int main(void)
{
   int pulse;         /* resting pulse rate for 10 secs */
   int rest_heart_rate; /* resting heart rate for 1 minute */

   /* Enter your resting pulse rate */
   printf("Take your resting pulse for 10 seconds.\n");
   printf("Enter your pulse rate and press return> ");
   scanf("%d", &pulse);

   /* Calculate resting heart rate for minute */
   rest_heart_rate = pulse * 6;
   printf("Your resting heart rate is %d.\n", rest_heart_rate);

   /* Display message based on resting heart rate */
   if (rest_heart_rate > 75)
      printf("Keep up your exercise program!\n");
   else
      printf("Your heart is doing well!\n");

   return (0);
}
```

### Sample Run 1

### 示例运行1

请在10秒内测量您的静息脉搏。
输入您的脉搏率并按回车键> 13
您的静息心率为78。
请继续您的锻炼计划！

### Sample Run 2

### 示例运行2

请在10秒内测量您的静息脉搏。
输入您的脉搏率并按回车键> 9
您的静息心率为54。
您的心脏状况良好！

### if Statement with One Alternative

### 具有一个分支的if语句

上一节的if语句有两个分支，但对于给定的rest_heart_rate值只执行其中一个。你也可以编写只有一个分支的if语句，仅在条件为真时执行。

图4.4b中图示的if语句

```c
/* Multiply Product by a nonzero x */
if (x != 0.0)
    product = product * x;
```

具有一个分支，仅在x不为零时执行。它导致product乘以x，并将新值保存在product中，替换旧值。如果x为零，则不执行乘法。

### A Comparison of One and Two Alternative if Statements

### 单分支和双分支if语句的比较

### EXAMPLE 4.9

下面的if语句有两个分支。

```c
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
else
    printf("Frigate\n");
```

它根据类型char变量csr_or_frgt中存储的字符，显示Cruiser或Frigate之一。

### EXAMPLE 4.10

以下if语具有一个分支；仅当csr_or_frgt的值为'C'时，它才显示消息Cruiser。无论是否显示Cruiser，都会显示消息Combat ship。

```c
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
printf("Combat ship\n");
```

### EXAMPLE 4.11

程序片段

```c
if csr_or_frgt == 'C'        /* error - missing parentheses */
    printf("Cruiser\n");
printf("Combat ship\n");
```

是示例4.10中if语句的错误版本。条件周围缺少括号是一个语法错误，将由编译器检测到（并可能纠正）。

