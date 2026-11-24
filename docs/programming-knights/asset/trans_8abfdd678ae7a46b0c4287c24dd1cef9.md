

因此，在此设置中，提供的 n 个选项中**恰好有一个**选项会被执行。省略 else 选项是完全有效的。在这种情况下，如果所有布尔表达式求值均为 false，则 if 内部的任何语句都不会被执行。可以包含任意数量的“else if”。实际上，这些中的每一个都仅仅表示一层嵌套。

大多数程序员将这种语句视为带有多个选项的语句，而不是带有多层嵌套的语句。无论你如何构思它，给出的两组规则都是等价的，代码始终以相同的方式执行。最后，任何语句都可以替换为一组语句。这对于我们将看到的所有未来结构都成立。

## 7.8 The Matching Else Problem

### Description

一旦引入嵌套，如果程序员省略了花括号并且每个 if 和 else 子句只有一条语句，就会出现问题。特别是，在某些情况下我们可能不需要任何操作，因此 else 子句可能少于 if 子句。如果以嵌套方式设置如下：

```
if (<bool exp #1>)
    if (<bool exp #2>)
        stmt1;
    else
        stmt2;
stmt3;
```

我们现在引入了歧义。特别是，else 是与出现的第一个 if 绑定，还是与第二个 if 绑定？很容易看出两者都会导致有效但不同的程序执行。然而，在指定编程语言时，所有语句都需要无歧义。在这种情况下，规则是 else **始终**与最内层的 if 匹配。（因此，如果我们有三个嵌套的 if 和只有一个匹配的 else，此规则同样适用，等等。）在上面所示的框架中，缩进表明了这一点，但即使使用以下缩进（或任何缩进），该规则仍然成立：

```
if (<bool exp #1>)
    if (<bool exp #2>)
        stmt1;
    else
        stmt2;
stmt3;
```

### Chart Explaining Behavior

在每种情况下，stmt3 都会在最后执行，因为它不在任何 if 中。下表概述了该代码的行为，具体取决于 stmt1、stmt2 或两者都不执行的情况：

| 布尔表达式 #1 | 布尔表达式 #2 | 执行的内容 |
|---|---|---|
| 0 (假) | 0 (假) | 无 |
| 0 (假) | 1 (真) | 无 |
| 1 (真) | 0 (假) | stmt2 |
| 1 (真) | 1 (真) | stmt1 |

## 7.9 Short-Circuit Evaluation

### Motivation

在复合布尔表达式的情况下，只需查看更大表达式中的第一个子句，即可确定整个表达式的真假。例如，如果变量 b 等于 0，那么以下表达式：

```
(b != 0 && -a/b > 0)

(b == 0 || a/b >= 10)
```

分别可以被求值为 false 和 true，而无需查看第二个子句 a/b > 0 和 a/b >= 10。事实证明，编译器所做的正是如此！

在这种情况下，这样做是有益的，因为如果我们尝试在 b 为 0 时求值 a/b，我们会收到运行时错误，因为除以 0 是不可能的。这种情况是短路求值最实际的用途。在两种情况下，如果编译器不实践短路求值，就必须使用嵌套 if 语句结构。

### Example

考虑一个程序，它从直线方程 Ax + By = C 中读取系数 A、B 和 C 后，打印出直线斜率是否为正。使用此方程的直线斜率为 -A/B，前提是 B 不等于 0。我们将使用与上面所示第一个表达式完全相同的表达式来确定哪些直线具有正有限斜率：

```
#include <stdio.h>

int main() {
    double a, b, c;
    printf("Enter a, b and c from your line equation.\n");
    scanf("%lf%lf%lf", &a, &b, &c);

    if (b != 0 && -a/b > 0)
        printf("Your line has positive finite slope.\n");
    else
        printf("Your line does NOT have positive finite slope.\n");

    return 0;
}
```

## 7.10 If Statement Example: Age

### The Problem

考虑在给定某人的生日和当前日期的情况下确定其年龄的问题。通常，计算只需用当前年份减去出生年份。但这并不**总是**有效。举几个例子后，你会发现，只要某人的生日尚未到来，此计算就是不正确的。例如，如果你的出生日期是 1988 年 12 月 4 日，而当前是 2009 年 11 月 9 日，那么你并不是 2009 - 1988 = 21 岁，而是 20 岁。特别是，如果当年的生日尚未到来，则应从年份差的原始计算中减去一。

这导致了解决该问题的以下思路：

- (1) 首先猜测当前年份减去出生年份。
- (2) 然后，如果确定用户今年的生日尚未到来，根据需要调整此猜测。

### The Solution

有了这个草图后，我们可以检查一个解决此问题的程序：

```
#include <stdio.h>

#define CUR_YEAR 2009
#define CUR_MONTH 11
#define CUR_DAY 9

int main() {
    int day, month, year, age;

    printf("Enter your birth month, day and year.\n");
    scanf("%d%d%d", &month, &day, &year);

    // Initial guess for the age.
    age = CUR_YEAR - year;

    // The birth month hasn't happened yet.
    if (month > CUR_MONTH)
        age--;

    // It's this month, but not yet.
    else if (month == CUR_MONTH && day > CUR_DAY)
        age--;

    printf("You are %d years old.\n", age);
    return 0;
}
```

## 7.11 If Statement Example: Price Is Right Guessing Game

### The Problem

在《价格猜猜看》中，参赛者试图猜测物品的价格，且不能超过其实际价格。在这个程序中，两个用户将尝试猜测一个在 1 到 100 之间（包含 1 和 100）随机选择的整数的值，而不是猜测物品的价格。获胜者将是猜测值最接近随机数且不大于它的人。我们假设两个用户输入的猜测值互不相同。要复习生成随机数，请参阅第 6.9 节。

### The Solution

让我们来看看下面解决此问题的程序。如果我们想提供每个玩家如何获胜（无论是默认获胜还是正当获胜）的详细信息，则结果有五种可能性。当另一名玩家猜测过高时，一名玩家默认获胜。

```c
#include <stdio.h>
#include <time.h>

int main() {

int guess1, guess2, secretNum;

srand(time(0));
secretNum = rand()%100 + 1;

printf("Player 1, enter your guess(1-100).\n");
scanf("%d", &guess1);

printf("Player 2, enter your guess(1-100).\n");
scanf("%d", &guess2);

// Calculate difference from the secret number.
int diff1 = secretNum - guess1;
int diff2 = secretNum - guess2;

printf("The secret number was %d\n", secretNum);

// Both “bust”
if (diff1 < 0 && diff2 < 0)
    printf("Both of you guessed too high and lost.\n");

// Player 2 busts
else if (diff2 < 0)
    printf("P1 won because P2 guessed too high\n");

// Player 1 busts
else if (diff1 < 0)
    printf("P2 won because P1 guessed too high\n");

// Player 1 wins regularly.
else if (diff1 < diff2)
    printf("Player 1, you won!\n");

// Player 2 wins regularly.
else
    printf("Player 2, you won\n");

    return 0;
}
```

注意：此程序可以修改为在没有 diff1 和 diff2 变量的情况下工作。你能做到吗？

## 7.12 If Statement Example: Leap Year

### The Problem

闰年的当前定义如下：

- (1) 必须能被 4 整除。

但是，有些年份符合此标准但**不是**闰年。这些年份是：

- (2) 能被 100 整除，但不能被 400 整除。

因此，2000 年后能被 4 整除但**不是**闰年的年份列表从：2100、2200、2300、2500、2600、2700 和 2900 开始。

现在，让我们设计一个程序，提示用户输入一个年份，并打印出该年份是否为闰年。

我们可以创建一个用作标志的变量，以跟踪某年是否为闰年。如果是，则将标志设置为 true；如果不是，则设置为 false。然后，我们可以使用标志的值来打印相应的消息。

设置此类标志时使用的一种标准技术是将其设置为默认值，然后仅在必要时更改它。例如，我们可以将标志初始化为 true，假设读取的年份将是闰年，并且只有在找到相反证据时才更改它。

使用上面的大纲，有两种情况“证明”某年**不是**闰年。我们可以使用两个单独的 if 语句来检查这些情况。

特别是，我们必须考虑如何构建一个布尔表达式来测试整除性，因为每个标准都直接涉及整除性。虽然我们可能认为除法运算符是测试整除性的理想运算符，但我们很快就会意识到，我们并不关心 4 能进到年份中多少次。相反，关键在于此除法的余数。如果余数为 0，则该年份

