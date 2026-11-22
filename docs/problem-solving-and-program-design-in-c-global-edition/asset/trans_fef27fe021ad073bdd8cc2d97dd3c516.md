

"use charge," the subproblem's task is to use previous and current to compute use_charge, so they are inputs to this step. In the same way, the role of the other variables changes as we go from step to step in the problem.

## 使用函数子程序修改程序

Often what appears to be a new problem will turn out to be a variation of one that you have already solved. Consequently, an important skill in problem solving is the ability to recognize that one problem is similar to another solved earlier. As you progress through this course, you will start to build up your own personal library of programs and functions. Whenever possible, you should try to adapt or reuse parts of successful programs.

Writing programs that can be easily changed or modified to fit other situations is advisable; programmers and program users will often want to make slight improvements to a program after they use it. If the original program is well designed and modular, the programmer will be able to accommodate changing specifications with a minimum of effort. As you will find by working through the next problem, when changes are needed it may be possible to modify one or two functions rather than rewriting the entire program.

## 案例研究 带节水要求的水费账单

### 问题

We need to modify the water bill program so that customers who fail to meet conservation requirements are charged for all their water use at twice the rate of customers who meet the guidelines. Residents of this water district are required to use no more than 95% of the amount of water they used in the same quarter last year in order to qualify for the lower use rate of $1.10 per thousand gallons.

### 分析

This problem is a modification of the water bill problem solved in the last section. Customers who meet the conservation guidelines should be charged the basic use rate of $1.10 per thousand gallons; those who do not should be charged at twice this rate. We can solve this problem by adding the use figure from last year to our problem inputs and modifying function comp_use_charge. The additions to the data requirements and revised algorithm for function comp_use_charge follow.

### 数据要求补充

### 问题常量

```
OVERUSE_CHG_RATE 2.0    /* double use charge as non-conservation penalty */
CONSERVE_RATE 95        /* percent of last year's use allowed this year */
```

### 问题输入

```
int use_last_year    /* use for same quarter last year */
```

### COMP_USE_CHARGE 算法

- 1. used 为 current 减 previous
- 2. 如果满足指南
   - use_charge 为 used 乘以 PER_1000_CHARGE
- 否则
   - 通知客户超额用水
   - use_charge 为 used 乘以 overuse_chg_rate 乘以 PER_1000_CHG

Figure 4.10 shows the revised function. If the condition (used <= CONSERVE_RATE / 100.0 * use_last_year) is true, the conservation guidelines are met and the use charge is computed as before; otherwise, the customer is notified of the overuse, and the overuse charge rate is factored into the computation of the use charge.

### 图 4.10 修订后的函数 comp_use_charge

```
/*
 * Computes use charge with conservation requirements
 * Pre: previous, current, and use_last_year are defined.
 */
double
comp_use_charge(int previous, int current, int use_last_year)
{
    int used; /* gallons of water used (in thousands) */
    double use_charge; /* charge for actual water use */
    used = current - previous;
    if (used <= CONSERVE_RATE / 100.0 * use_last_year) {
    /* conservation guidelines met */
        use_charge = used * PER_1000_CHARGE;
    } else {
        printf("Use charge is at %.2f times ", OVERUSE_CHG_RATE);
        printf("normal rate since use of\n");
        printf("%d units exceeds %d percent ", used, CONSERVE_RATE);
        printf("of last year's %d-unit use.\n", use_last_year);
        use_charge = used * OVERUSE_CHG_RATE * PER_1000_CHG;
    }

    return (use_charge);
}
```

We must change the prototype for function comp_use_charge to match its heading and replace the call to function comp_use_charge in Fig. 4.8 with use_charge = comp_use_charge(previous, current, use_last_year);

To complete the program revision, change function instruct_water to display the new user instructions. Also, modify the main function to prompt for and get the value of use_last_year.

## 4.6 节练习

编程

- 1. 编写带节水要求的水费账单问题的完整程序。

## 4.7 嵌套 if 语句和多重选择决策

嵌套 if 语句 是指将另一个 if 语句作为其真任务或假任务的 if 语句。

Until now, we have used if statements to code decisions with one or two alternatives. In this section, we use nested if statements (one if statement inside another) to code decisions with multiple alternatives.

> 示例 4.15 以下嵌套 if 语句有三个备选方案。它根据 x 分别是大于零、小于零还是等于零，将三个变量（num_pos、num_neg 或 num_zero）之一加 1。方框显示了嵌套 if 语句的逻辑结构：第二个 if 语句是第一个 if 语句的假任务（else 之后）。

```
/* increment num_pos, num_neg, or num_zero depending on x */
if (x > 0)
    num_pos = num_pos + 1;
else
    if (x < 0)
        num_neg = num_neg + 1;
    else /* x equals 0 */
        num_zero = num_zero + 1;
```

The execution of the nested if statement proceeds as follows: the first condition (x > 0) is tested; if it is true, num_pos is incremented and the rest of the if statement is skipped. If the first condition is false, the second condition (x < 0) is tested; if it is true, num_neg is incremented; otherwise, num_zero is incremented. It is important to realize that the second condition is tested only when the first condition is false. Table 4.10 traces the execution of this statement when x is -7. Because x > 0 is false, the second condition (x < 0) is tested.

### 嵌套 if 与 if 序列的比较

Beginning programmers sometimes prefer to use a sequence of if statements rather than a single nested if statement. For example, the nested if statement in Example 4.15 is rewritten as a sequence of if statements.

```
if (x > 0)
    num_pos = num_pos + 1;
if (x < 0)
    num_neg = num_neg + 1;
if (x == 0)
    num_zero = num_zero + 1;
```

Although this sequence is logically equivalent to the original, it is neither as readable nor as efficient. Unlike the nested if statement, the sequence does not clearly show that exactly one of the three assignment statements is executed for a

| 语句部分 | 效果 |
| :--- | :--- |
| if (x > 0) | -7 > 0 为假。 |
| if (x < 0) | -7 < 0 为真。 |
| num_neg = num_neg + 1 | 向 num_neg 加 1。 |

particular x. It is less efficient because all three of the conditions are always tested. In the nested if statement, only the first condition is tested when x is positive.

### 嵌套 if 的多重选择决策形式

Nested if statements can become quite complex. If there are more than three alternatives and indentation is not consistent, it may be difficult for you to determine the logical structure of the if statement. In situations like Example 4.15 in which each false task (except possibly the last) is followed by an if-then-else statement, you can code the nested if as the multiple-alternative decision described next.

### 多重选择决策

```
SYNTAX: if (condition)
statement
else if (condition)
statement
.
.
.
else if (condition)
statement
else
statement
```

```
EXAMPLE: /* increment num_pos, num_neg, or num_zero depending
on x */
if (x > 0)
num_pos = num_pos + 1;
else if (x < 0)
num_neg = num_neg + 1;
else /* x equals 0 */
num_zero = num_zero + 1;
```

INTERPRETATION: The conditions in a multiple-alternative decision are evaluated in sequence until a true condition is reached. If a condition is true, the statement following it is executed, and the rest of the multiple-alternative decision is skipped. If a condition is false, the statement following it is skipped, and the next condition is tested. If all conditions are false, then statement following the final else is executed.

Notes: In a multiple-alternative decision, the words else and if the next condition appear on the same line. All the words else align, and each dependent statement is indented under the condition that controls its execution.

