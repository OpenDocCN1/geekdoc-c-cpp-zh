

- c. for (celsius = CSTEP;
   celsius >= CBEGIN;
   celsius -= CLIMIT)
- d. for (celsius = CLIMIT;
   celsius <= CSTEP;
   celsius += CBEGIN)

- 3. while 循环体至少执行多少次？针对 for 循环体回答这个问题。

- 4. 给定这些初始值，n、m 和 p 分别被赋予什么值？

  [i: 4] [j: 8]
  n = i++ * --j;
  m = i + j--;
  p = i + j;

- 5. 重写练习 4 中所示的代码，使其效果等价，但递增/递减运算符不得出现在包含其他算术运算符的表达式中。

- 6. 你在以下代码片段中看到了什么错误？修正代码，使其显示 0 到 100 之间的所有 4 的倍数。

```
for (mult4 = 0;
mult4 < 100;
mult4 += 4;
printf("%d\n", mult4);
```

- 7. a. 跟踪以下程序片段：

```
j = 10;
for (i = 1; i <= 5; ++i) {
    printf("%d %d\n", i, j);
    j -= 2;
}
```

- b. 重写前一个程序片段，使其产生相同的输出，但使用 0 作为 i 的初始值。

## 编程循环

- 1. 编写一个循环，显示角度测值表及其正弦和余弦值。假设初始和最终角度测值（以度为单位）分别存储在 init_degree 和 final_degree（int 类型变量）中，表项之间的角度变化量由 step_degree 给出（也是 int 类型变量）。请记住，数学库的 sin 和 cos 函数的参数是弧度。

- 2. 编写一个程序，显示厘米到英寸的转换表。表中最小和最大的厘米数为输入值。你的表应以 10 厘米为间隔给出转换结果。1 厘米等于 0.3937 英寸。

## 5.5 条件循环

在许多编程场景中，你无法在循环执行开始前确定循环重复的确切次数。如示例 5.2 中将一组数字相乘所示，重复次数取决于输入的数据。虽然我们事先不知道循环会执行多少次，但仍然可以编写条件来控制循环。这是另一种此类响应的情况。只要用户的响应不合理，你就希望继续提示用户输入数据值。

- 打印初始提示消息。
- 获取观察值的数量。
- 当数量为负数时
- 打印警告和另一条提示消息。
- 获取观察值的数量。

与我们之前考虑的计数循环类似，这种条件循环通常包含三个控制重复的部分：初始化、测试循环重复条件和更新。让我们分析确保输入有效的算法。显然，循环重复条件是

number of values < 0

除非 number of values 有意义，否则测试此条件没有意义，因此获取此值必须是初始化步骤。更新动作——即如果省略会导致循环无限重复的语句——仍需确定。在循环体内获取新的观察值数量正是如此。既然我们找到了这三个基本的循环部分，就可以在 C 语言中使用 while 语句编写这个验证输入循环：

```
printf("Enter number of observed values > ");
scanf("%d", &num_obs);        /* initialization */
while ( num_obs < 0 ) {
    printf("Negative number invalid; try again> ");
    scanf("%d", &num_obs);    /* update */
}
```

乍一看，初始化和更新步骤相同可能显得奇怪。事实上，在事先不知道输入值数量的情况下执行输入操作的循环中，这种情况非常常见。

示例 5.5 图 5.9 中的程序旨在协助监控超级石油公司炼油厂储油罐中的汽油供应。当储油罐中的汽油供应量低于储油罐 80,000 桶储存容量的 10% 时，程序将提醒主管。尽管主管始终以桶数来处理储油罐内容物，但用于给油罐车加油的泵以加仑为单位给出测量值。石油工业中使用的桶等于 42 美国加仑。

### 图 5.9 监控汽油储油罐的程序

```
/*
 * Monitor gasoline supply in storage tank. Issue warning when supply
 * falls below MIN_PCT % of tank capacity.
 */
#include <stdio.h>

/* constant macros */
#define CAPACITY 80000.0 /* number of barrels tank can hold */
#define MIN_PCT 10 /* warn when supply falls below this
percent of capacity */
#define GALS_PER_BRL 42.0 /* number of U.S. gallons in one barrel */

/* Function prototype */
double monitor_gas(double min_supply, double start_supply);

int
main(void)
{
    double start_supply, /* input - initial supply in barrels */
    min_supply, /* minimum number of barrels left without
    warning */
    current; /* output - current supply in barrels */

    /* Compute minimum supply without warning */
    min_supply = MIN_PCT / 100.0 * CAPACITY;

    /* Get initial supply */
    printf("Number of barrels currently in tank> ");
    scanf("%lf", &start_supply);

    /* Subtract amounts removed and display amount remaining
    as long as minimum supply remains. */
    current = monitor_gas(min_supply, start_supply);

    /* Issue warning
    printf("Only %.2f barrels are left.\n\n", current);
    printf("**** WARNING ****\n");
```

### 图 5.9（续）

```
printf("Available supply is less than %d percent of tank's\n",
MIN_PCT);
printf("%.2f-barrel capacity.\n", CAPACITY);

return (0);
}
/*
* Computes and displays amount of gas remaining after each delivery
* Pre : min_supply and start_supply are defined.
* Post: Returns the supply available (in barrels) after all permitted
* removals. The value returned is the first supply amount that is
* less than min_supply.
*/
double
monitor_gas(double min_supply, double start_supply)
{
double remov_gals, /* input - amount of current delivery */
remov_brls, /* in barrels and gallons */
current; /* output - current supply in barrels */

for (current = start_supply;
current >= min_supply;
current -= remov_brls) {
printf("%.2f barrels are available.\n", current);
printf("Enter number of gallons removed> ");
scanf("%lf", &remov_gals);
remov_brls = remov_gals / GALS_PER_BRL;

printf("After removal of %.2f gallons (%.2f barrels)\n",
remov_gals, remov_brls);
}

return (current);
}
```

储油罐中当前的桶数> 8500.5
8500.50 桶可用。

### 图 5.9（续）

```
Enter number of gallons removed> 5859.0
After removal of 5859.00 gallons (139.50 barrels),
8361.00 barrels are available.

Enter number of gallons removed> 7568.4
After removal of 7568.40 gallons (180.20 barrels),
8180.80 barrels are available.

Enter number of gallons removed> 8400.0
After removal of 8400.00 gallons (200.00 barrels),
only 7980.80 barrels are left.

*** WARNING ***
Available supply is less than 10 percent of tank's
80000.00-barrel capacity.
```

main 函数首先提示操作员输入储油罐中当前储存的汽油量。接下来，它调用函数 `monitor_gas` 来监控汽油的移除，并在当前供应量低于最低供应量水平后立即停止移除。每次将汽油泵入油罐车后，操作员输入移除的加仑数，函数 `monitor_gas` 更新仍可用的桶数（`current`）。当供应量低于 10% 限制时，循环退出，`monitor_gas` 将 `current` 的值返回给 main 函数，main 函数随即发出警告。

计数循环在此程序中不合适，因为在发出警告之前，我们事先不知道需要处理多少次油罐车送货。然而，`for` 语句仍然是一个不错的选择，因为我们确实有初始化、测试和更新步骤。

让我们仔细看看函数 `monitor_gas` 中的循环。从逻辑上讲，只要储油罐中的供应量不低于最低值，我们就希望继续记录移除的汽油量。循环重复条件，即 `for` 循环标题中的第二个表达式，表明只要满足以下条件，我们就会留在循环中：

```
current >= min_supply
```

由于 `min_supply` 不变，`current` 是控制循环的变量。因此，`for` 语句标题中的第一个和第三个表达式处理此变量值的初始化和更新。

使用所示数据跟踪此程序时，我们首先遇到计算 `min_supply` 值为 `8000.0` 的赋值语句，该值基于油罐容量和最小百分比。在调用 `scanf` 之前的 `printf` 调用

