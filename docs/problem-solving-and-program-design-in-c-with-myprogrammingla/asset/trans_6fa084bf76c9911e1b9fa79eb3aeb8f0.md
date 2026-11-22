

## 图 4.8 水费问题程序

```c
/*
 * Computes and prints a water bill given an unpaid balance and previous and
 * current meter readings. Bill includes a demand charge of $35.00, a use
 * charge of $1.10 per thousand gallons, and a surcharge of $2.00 if there is
 * an unpaid balance.
 */
#include <stdio.h>

#define DEMAND_CHG 35.00 /* basic water demand charge */
#define PER_1000_CHG 1.10 /* charge per thousand gallons used */
#define LATE_CHG 2.00 /* surcharge assessed on unpaid balance */

/* Function prototypes */
void instruct_water(void);
double comp_use_charge(int previous, int current);
double comp_late_charge(double unpaid);
void display_bill(double late_charge, double bill, double unpaid);

int
main(void)
{
    int previous; /* input - meter reading from previous quarter
                   in thousands of gallons */
    int current; /* input - meter reading from current quarter */
    double unpaid; /* input - unpaid balance of previous bill */
    double bill; /* output - water bill */
    int used; /* thousands of gallons used this quarter */
    double use_charge; /* charge for actual water use */
    double late_charge; /* charge for nonpayment of part of previous
                          balance */

    /* Display user instructions. */
    instruct_water();

    /* Get data: unpaid balance, previous and current meter
       readings.
(continued)
```

### 图 4.8（续）

```c
41. printf("Enter unpaid balance> $");
42. scanf("%lf", &unpaid);
43. printf("Enter previous meter reading> ");
44. scanf("%d", &previous);
45. printf("Enter current meter reading> ");
46. scanf("%d", &current);
47.
48. /* Compute use charge. */
49. use_charge = comp_use_charge(previous, current);
50.
51. /* Determine applicable late charge */
52. late_charge = comp_late_charge(unpaid);
53.
54. /* Figure bill. */
55. bill = DEMAND_CHG + use_charge + unpaid + late_charge;
56.
57. /* Print bill. */
58. display_bill(late_charge, bill, unpaid);
59.
60. return (0);
61. }
62.
63. /*
64. * Displays user instructions
65. */
66. void
67. instruct_water(void)
68. {
69. printf("This program figures a water bill ");
70. printf("based on the demand charge\n");
71. printf("$%.2f and a $%.2f per 1000 ", DEMAND_CHG, PER_1000_CHG);
72. printf("gallons water use charge.\n");
73. printf("A $%.2f surcharge is added to ", LATE_CHG);
74. printf("accounts with an unpaid balance.\n");
75. printf("\nEnter unpaid balance, previous ");
76. printf("and current meter readings\n");
77. printf("on separate lines after the prompts.\n");
78. printf("Press <return> or <enter> after ");
79. printf("typing each number.\n\n");
80. }
```

### 图 4.8（续）

```c
/*
 * Computes use charge
 * Pre : previous and current are defined.
 */
double
comp_use_charge(int previous, int current)
{
   int used;    /* gallons of water used (in thousands) */
   double use_charge; /* charge for actual water use */

   used = current - previous;
   use_charge = used * PER_1000_CHG;

   return (use_charge);
}

/*
 * Computes late charge.
 * Pre : unpaid is defined.
 */
double
comp_late_charge(double unpaid)
{
   double late_charge; /* charge for nonpayment of part of previous balance */

   if (unpaid > 0)
      late_charge = LATE_CHG; /* Assess late charge on unpaid balance. */
   else
      late_charge = 0.0;

   return (late_charge);
}

/*
 * Displays late charge if any and bill.
 * Pre : late_charge, bill, and unpaid are defined.
 */
void
display_bill(double late_charge, double bill, double unpaid)
```

### 图 4.8（续）

```c
{
 if (late_charge > 0.0) {
 printf("\nBill includes $%.2f late charge", late_charge);
 printf(" on unpaid balance of $%.2f\n", unpaid);
 }
 printf("\nTotal due = $%.2f\n", bill);
}
```

## 图 4.9 水费程序示例运行

该程序根据需求费用（$35.00）和每 1000 加仑 $1.10 的用水费用计算水费。

对有未付余额的账户加收 $2.00 的附加费。

在提示符后分行输入未付余额、之前和当前的水表读数。输入每个数字后按 <return> 或 <enter>。

```
Enter unpaid balance> $71.50
Enter previous meter reading> 4198
Enter current meter reading> 4238

Bill includes $2.00 late charge on unpaid balance of $71.50

Total due = $152.50
```

或局部变量，具体取决于函数如何使用标识符。确保函数定义中的参数顺序与函数调用中的实参顺序一致。编写每个函数定义后，将其复制到函数 main 之前的函数原型区域中。

## 测试

要测试此程序，请使用能导致两个判定步骤的每个分支都执行的数据集进行运行。例如，一个数据集应有正的未付余额，另一个应有零的未付余额。图 4.9 显示了示例运行。

## 程序风格：函数中名称的一致使用

请注意，我们在 main 函数和两个函数子程序中都使用相同的标识符 late_charge 来指代客户的滞纳金。我们在函数 main 和 comp_late_charge 中将 late_charge 声明为局部变量，在函数 display_bill 中将其声明为形式参数。虽然 C 语言不要求我们在所有三个函数中都使用相同的名称来指代客户的滞纳金，但这样做是完全允许的。使用相同的名称可以避免因使用不同名称来指代同一信息而产生的混淆。

内聚函数 执行单一操作的函数

## 程序风格：内聚函数

函数 comp_late_charge 仅计算滞纳金——不显示它。该任务留给函数 display_bill。执行单一操作的函数称为内聚函数。编写内聚函数是良好的编程风格，因为内聚函数更易于阅读、编写、调试和维护，并且更有可能被重用。

## 程序风格：使用常量宏增强可读性并便于维护

图 4.8 中的函数子程序引用了常量宏 DEMAND_CHG、PER_1000_CHG 和 LATE_CHG。在与常量宏定义出现在同一源文件中的任何函数体内引用此类名称都是完全允许的。

我们同样可以轻松地将这些名称所代表的值（35.00、1.10 和 2.00）直接放置在需要它们的语句中。生成的语句将是

```c
printf("This program figures a water bill ");
printf("based on the demand charge\n");
printf("$%.2f and a $%.2f per 1000 ",
       35.00, 1.10);
printf("gallons charge \n");
printf("A $%.2f surcharge is added to ", 2.00);
printf("accounts with an unpaid balance.\n");
use_charge = used * 1.10;
late_charge = 2.00; /* Assess late charge on unpaid
balance. */
bill = 35.00 + use_charge + unpaid + late_charge;
```

然而，使用常量宏名称而非实际值有两个优点。首先，原始语句更易于理解，因为它们使用了描述性名称 DEMAND_CHG、PER_1000_CHG 和 LATE_CHG，而不是没有内在含义的数字。其次，使用常量宏编写的程序比使用常量值编写的程序更易于维护。例如，如果我们想在图 4.8 的水费程序中使用不同的常量值，只需更改常量宏定义即可。但是，如果我们将常量值直接插入语句中，则需要更改任何操作这些常量值的语句。

## 第 4.5 节练习

### 自查

- 1. 假设使用超过 100,000 加仑的部分费用翻倍，修改函数 comp_use_charge 的算法。基本费用针对前 100,000 加仑的使用量评估。

- 2. 修改第 3.1 节中的平垫圈问题，使用户可以计算一批圆形或方形垫圈的重量。给出带有细化的算法。为新问题绘制带有数据流信息的结构图，显示主程序及其子问题之间的关系。假设用户可以指定垫圈类型是圆形还是方形。

### 编程

- 1. 编写自查练习 1 中描述的函数 comp_use_charge。

## 4.6 更多问题求解

### 结构图中的数据流信息

在图 4.7 中，结构图中的数据流信息显示每个单独算法步骤的输入和输出。数据流信息是系统文档的重要组成部分，因为它显示每个步骤处理哪些程序变量以及处理这些变量的方式。如果一个步骤为变量赋予新值，则该变量被视为该步骤的输出。如果一个步骤显示变量的值或在计算中使用变量而不更改其值，则该变量被视为该步骤的输入。

图 4.8 显示，变量在算法的不同子问题中可能扮演不同的角色。在原始问题陈述的上下文中，previous 和 current 是问题输入（由问题用户提供的数据）。然而，在子问题“获取数据”的上下文中，子问题的任务是将 previous 和 current 的值传递给主程序；因此，previous 和 current 被视为该步骤的输出。在子问题“计算

