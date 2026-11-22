

```c
void trail(float a)
{
    float b;
    b = a * 1.1;
    a += 2.0;
}
```

8. 让我们在实验程序中做一些更改。在以下版本中，main 的 a 和 b 在 /* values here */ 处是什么？

```c
/* experimental */
void trail(float *a);
int main(void)
{
    float a, b;
    a = 1.8; b = 2.1;
    trail(&a);
    trail(&b); /* values here */
    ....
}
```

```c
void trail(float *a)
{
    float b;
    b = *a * 1.1;
    *a = *a + 2.0;
}
```

## 快速检查练习的答案

- 1. 实际参数，形式参数
- 2. 输入
- 3. fclose
- 4. 单元测试
- 5. 桩
- 6. 作用域
- 7. a = 2.1, b = 1.8
- 8. a = 3.8, b = 4.1

## 复习问题

- 1. 编写一个名为 `letter_grade` 的函数，它具有一个类型为 `int` 的输入参数，名为 `points`，并通过输出参数 `gradep` 返回使用直线等级制的相应字母等级（90–100 为 A，80–89 为 B，依此类推）。通过第二个输出参数（`just_missed`）返回学生是否刚好错过下一个更高等级的指示（89、79 等为 true）。

- 2. 为什么会选择编写一个计算单个数值或字符值的函数作为非 void 函数，通过 `return` 语句返回结果，而不是编写带有输出参数的 `void` 函数？

- 3. 解释函数调用时内存单元的分配。输入参数在函数数据区中存储什么？对输出参数回答同样的问题。

- 4. 以下程序大纲中的哪些函数 `can` 调用函数 `grumpy`？所有函数原型和声明均已显示；仅省略了可执行语句。

```c
int grumpy(int dopey);

char silly(double grumpy);

double happy(int goofy, char greedy);

int
main(void)
{
    double p, q, r;

    . . .
}

int
grumpy(int dopey)
{
    double silly;

    . . .
}

char
silly(double grumpy)
{
    . . . happy();

    . . .
}

double
happy(int goofy, char greedy)
{
    char grumpy;
    . . .
}
```

- 5. 绘制函数 main 和 trail 的数据区，它们在快速检查练习 8 中第一次调用 trail 返回之前立即出现的状态。

- 6. 针对以下陈述提出反驳理由：
  - a. 使用参数使得函数每次执行时都能处理不同的数据，从而使得该函数在其他程序中难以重复使用。
  - b. 参数可用于向函数传入输入或从函数获取输出，但不能两者兼用。

## 编程项目

- 1. 编写一个程序，统计整数中奇数位和偶数位的个数。用户应输入所需的整数，程序统计该整数中奇数位和偶数位的个数。编写一个函数来确定奇数位和偶数位的个数，并将结果显示给用户。

- 2. 一家医院供应公司想要推销一个用于协助计算静脉输注速率的程序。设计并实现一个程序，与用户按以下方式交互：

```text
INTRAVENOUS RATE ASSISTANT

Enter the number of the problem you wish to solve.

GIVEN A MEDICAL ORDER IN         CALCULATE RATE IN
(1) ml/hr & tubing drop factor   drops / min
(2) 1 L for n hr                 ml / hr
(3) mg/kg/hr & concentration in mg/ml   ml / hr
(4) units/hr & concentration in units/ml   ml / hr
(5) QUIT

Problem => 1
Enter rate in ml/hr=> 150
Enter tubing's drop factor(drops/ml)=> 15
The drop rate per minute is 38.
```

```text
Enter the number of the problem you wish to solve.

GIVEN A MEDICAL ORDER IN          CALCULATE RATE IN
(1) ml/hr & tubing drop factor    drops / min
(2) 1 L for n hr                  ml / hr
(3) mg/kg/hr & concentration in mg/ml   ml / hr
(4) units/hr & concentration in units/ml   ml / hr
(5) QUIT

Problem=> 2
Enter number of hours=> 8
The rate in milliliters per hour is 125.
```

```text
Enter the number of the problem you wish to solve.

GIVEN A MEDICAL ORDER IN          CALCULATE RATE IN
(1) ml/hr & tubing drop factor    drops / min
(2) 1 L for n hr                  ml / hr
(3) mg/kg/hr & concentration in mg/ml   ml / hr
(4) units/hr & concentration in units/ml   ml / hr
(5) QUIT

Problem=> 3
Enter rate in mg/kg/hr=> 0.6
Enter patient weight in kg=> 70
Enter concentration in mg/ml=> 1
The rate in milliliters per hour is 42.
```

```text
Enter the number of the problem you wish to solve.

GIVEN A MEDICAL ORDER IN          CALCULATE RATE IN
(1) ml/hr & tubing drop factor    drops / min
(2) 1 L for n hr                  ml / hr
(3) mg/kg/hr & concentration in mg/ml   ml / hr
(4) units/hr & concentration in units/ml   ml / hr
(5) QUIT

Problem=> 4
Enter rate in units/hr=> 1000
Enter concentration in units/ml=> 25
The rate in milliliters per hour is 40.
```

```text
Enter the number of the problem you wish to solve.

GIVEN A MEDICAL ORDER IN          CALCULATE RATE IN
(1) ml/hr & tubing drop factor    drops / min
(2) 1 L for n hr                  ml / hr
(3) mg/kg/hr & concentration in mg/ml   ml / hr
(4) units/hr & concentration in units/ml   ml / hr
(5) QUIT
```

### 实现以下函数：

get_problem—显示用户菜单，然后输入并作为函数返回值返回所选的问题编号。
get_rate_drop_factor—提示用户输入问题 1 所需的数据，并通过输出参数将这些数据发送回调用模块。
get_kg_rate_conc—提示用户输入问题 3 所需的数据，并通过输出参数将这些数据发送回调用模块。
get_units_conc—提示用户输入问题 4 所需的数据，并通过输出参数将这些数据发送回调用模块。
fig_drops_min—以速率和滴定因子作为输入参数，并以函数值返回 drops/min（四舍五入到最接近的整数滴数）。
fig_ml_hr—以作为输入参数的输送 1 升所需的小时数，并以函数值返回 ml/hr（四舍五入）。
by_weight—以输入参数（速率 mg/kg/hr、患者体重 kg、药物浓度 mg/ml）为输入，并以函数值返回 ml/hr（四舍五入）。
by_units—以输入参数（速率 units/hr、浓度 units/ml）为输入，并以函数值返回 ml/hr（四舍五入）。

(提示：使用由哨兵控制的循环。在循环前调用 get_problem 一次以初始化问题编号，并在循环体末尾再次调用它以更新问题编号。)

- 3. 编写一个程序来显示以下内容并计算给定图形的面积：
输入您希望求解的问题编号。

```text
(1) Area of a parallelogram (4) Area of a circle
(2) Area of a triangle (5) QUIT
(3) Area of a trapezoid
```

- 4. 下表总结了三种常用的非垂直直线数学模型。

![](img/944e01ebbdc28f505e9d5f582696b394_388_0.png)

| 模式 | 方程 | 已知条件 |
| :--- | :--- | :--- |
| 两点式 | \(m = \frac{y_2 - y_1}{x_2 - x_1}\) | \((x_1, y_1), (x_2, y_2)\) |
| 点斜式 | \(y - y_1 = m(x - x_1)\) | \(m, (x_1, y_1)\) |
| 斜截式 | \(y = mx + b\) | \(m, b\) |

设计并实现一个程序，允许用户将两点式或点斜式转换为斜截式。您的程序应与用户按以下方式交互：

选择您希望转换为斜截式的形式：

- 1) 两点式（您知道直线上的两个点）
- 2) 点斜式（您知道直线的斜率和一个点）

```text
=> 2
Enter the slope=> 4.2
Enter the x-y coordinates of the point separated by a space=> 1 1
Point-slope form
y - 1.00 = 4.20(x - 1.00)
Slope-intercept form
y = 4.20x - 3.20

Do another conversion (Y or N)=> Y
```

选择您希望转换为斜截式的形式：

- 1) 两点式（您知道直线上的两个点）
- 2) 点斜式（您知道直线的斜率和一个点）

```text
=> 1
Enter the x-y coordinates of the first point separated by a space=> 4 3
Enter the x-y coordinates of the second point separated by a space=> -2 1
Two-point form
(1.00 - 3.00)
---------------
m = 
(-2.00 - 4.00)
Slope-intercept form
y = 0.33x + 1.66

Do another conversion (Y or N)=> N
```

### 实现以下函数：

- get_problem—显示用户菜单，然后输入并作为函数返回值返回所选的问题编号。
- get2_pt—提示用户输入两个点的 x-y 坐标，输入四个坐标值，并通过输出参数将它们返回给调用函数。
- get_pt_slope—提示用户输入斜率和点的 x-y 坐标，输入三个值，并通过输出参数将它们返回给调用函数。

