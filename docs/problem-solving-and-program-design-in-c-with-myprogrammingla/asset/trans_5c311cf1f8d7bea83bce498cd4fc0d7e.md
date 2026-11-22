

## 第 4.4 节练习

### 自查

- 1. 在需要的地方插入花括号，使含义与缩进一致。

```
if (x > y)
    x = x + 10.0;
    printf("x Bigger\n");
else
    printf("x Smaller\n");
    printf("y is %.2f\n", y);
```

- 2. 修正以下 if 语句；假设缩进正确。

```
if (deduct < balance);
    balance = balance - deduct;
    printf("New balance is $.2f\n", balance);
else;
    printf("Deduction of $.2f refused.\n", deduct);
    printf("Would overdraft account.\n");
printf("Deduction is $.2f Final balance = $.2f",
    deduct, balance);
```

- 3. 修改以下 if 语句的风格以提高其可读性。

```
if (engine_type == 'J') (printf("Jet engine");
speed_category = 1;
else(printf("Propellers"); speed_category
= 2);
```

### 编程

- 1. 编写一个 if 语句，用于计算并显示 n 个数的平均值，这些数的和存储在变量 total 中。只有当 n 大于 0 时才应计算此平均值；否则，应显示错误消息。

- 2. 编写一个交互式程序，包含一个 if 语句，在提示用户输入图形名称的首字符（S 或 C）后，可用于计算正方形（area = side^2）或圆形（area = π x radius^2）的面积。

## 4.5 算法中的决策步骤

决策步骤 从多个动作中选择一个动作的算法步骤

从多个动作中选择的算法步骤称为决策步骤。下一个问题中的算法包含决策步骤，用于根据用水量计算并显示客户的水费。决策步骤编码为 if 语句。

## 案例研究 水费问题

### 问题

编写一个程序来计算客户的水费。账单包括 35 美元的水需求费，加上每使用一千加仑水 1.10 美元的消耗（使用）费。消耗量根据最近和上一季度末的水表读数（以千加仑为单位）计算。如果客户的未付余额大于零，还将收取 2 美元的滞纳金。

### 分析

总水费是需求费和使用费、未付余额以及可能的滞纳金之和。需求费是程序常量（35 美元），但使用费必须计算。为此，我们必须知道之前和当前的水表读数（问题输入）。获得这些数据后，我们可以通过将两个水表读数之差乘以每 1000 加仑的费用（问题常量 1.10 美元）来计算使用费。接下来，我们可以确定适用的滞纳金（如果有），最后通过添加四个组成部分来计算水费。数据要求和初始算法如下。

### 数据要求

```
Problem Constants
DEMAND_CHG 35.00      /* basic water demand charge       */
PER_1000_GAL 1.10     /* charge per thousand gallons used */
LATE_CHG  2.00        /* surcharge on an unpaid balance   */
```

```
Problem Inputs
int previous    /* meter reading from previous quarter
                      in thousands of gallons             */
int current     /* meter reading from current quarter */
double unpaid   /* unpaid balance of previous bill    */
```

```
Problem Outputs
double bill         /* water bill                         */
double use_charge   /* charge for actual water use        */
double late_charge  /* charge for nonpayment of part
                           of previous balance                  */
```

```
Relevant Formulas
water bill = demand charge + use charge + unpaid balance
             + applicable late charge
```

## 设计

### 初始算法

- 1. 显示用户说明。
- 2. 获取数据：未付余额、之前和当前的水表读数。
- 3. 计算使用费。
- 4. 确定适用的滞纳金。
- 5. 计算账单金额。
- 6. 显示账单金额和费用。

图 4.7 中的结构图包含数据流信息，显示每个算法步骤的输入和输出。结构图显示，步骤 2“获取数据”为 unpaid、previous 和 current 提供输出值（数据流箭头向上）。同样，步骤 3“计算使用费”使用 previous 和 current 作为输入（数据流箭头向下），并提供 use_charge 作为输出。我们将在完成问题求解后讨论数据流信息的相关性。

### 图 4.7 水费问题的结构图

![](img/944e01ebbdc28f505e9d5f582696b394_216_0.png)

如结构图所示，我们使用函数来实现除步骤 2 和 5 以外的所有步骤。每个函数名称出现在其解决的子问题下方。接下来，我们将注意力转向函数子程序。我们将讨论每个函数，除了 instruct_water，因为它很简单。

### comp_use_charge 的分析与设计

结构图显示，函数 comp_use_charge 根据存储在 previous 和 current 中的数据计算 use_charge 的值。数据要求和算法如下。

### comp_use_charge 的数据要求

```
Input Parameters
int previous /* meter reading from previous quarter
in thousands of gallons */
int current /* meter reading from current quarter */
```

```
Return Value
double use_charge /* charge for actual water use */
```

```
Program Variable
int used /* thousands of gallons used this quarter */
```

```
Relevant Formulas
used = current meter reading – previous meter reading
use charge = used x charge per thousand gallons
```

### comp_use_charge 的算法

- 1. used 是 current 减 previous
- 2. use_charge 是 used 乘以 PER_1000_CHG

### comp_late_charge 的分析与设计

函数 comp_late_charge 根据未付余额返回 2.00 美元或 0.00 美元的滞纳金。因此，它需要一个决策步骤，如下面的算法所示。

### comp_late_charge 的数据要求

```
Input Parameter
double unpaid /* unpaid balance of previous bill */
```

```
Return Value
double late_charge /* charge for nonpayment of part
of previous balance */
```

### comp_late_charge 的算法

- 1. 如果 unpaid > 0，则评估滞纳金；否则不评估滞纳金

伪代码 描述算法步骤的英语短语和 C 语句的组合

上面的决策步骤用 **伪代码** 表示，伪代码是描述算法步骤的英语短语和 C 语句的混合体。缩进和保留字 if 和 else 显示每个决策步骤的逻辑结构。每个决策步骤都有一个条件（if 之后），可以用英语或 C 编写；同样，真任务和假任务可以用英语或 C 编写。

### display_bill 的分析与设计

void 函数 display_bill 显示账单金额以及（如果有）滞纳金和未付余额。bill、late_charge 和 unpaid 的值作为输入参数传递给该函数；display_bill 在屏幕上显示这些值。

### display_bill 的数据要求

| 参数 | 说明 |
|---|---|
| double late_charge | /* 未付部分之前余额的费用 */ |
| double bill | /* 账单金额 */ |
| double unpaid | /* 未付余额 */ |

### display_bill 的算法

- 1. 如果 late_charge > 0，则显示滞纳金和未付余额
- 2. 显示账单金额。

### 实现

按照第 3.1 节描述的方法编写程序（图 4.8）。首先为问题常量编写 #define 指令。在 main 函数中，声明结构图中出现的问题数据要求的所有变量。接下来，将初始算法的每个步骤作为 main 函数体中的注释编写。为了完成 main 函数，将每个算法步骤内联编码（作为 main 函数代码的一部分）或作为函数调用。对于每个函数调用，请参考结构图以确定输入参数的名称和接收函数结果的变量。

采用类似的方法编写每个函数子程序（图 4.8）。将函数数据要求中列出的所有标识符声明为形式参数

