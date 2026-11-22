
### 图 7.16 函数 select_sort

```c
/*
 * Finds the position of the smallest element in the subarray
 * list[first] through list[last].
 * Pre: first < last and elements 0 through last of array list are defined.
 * Post: Returns the subscript k of the smallest element in the subarray;
 *       i.e., list[k] <= list[i] for all i in the subarray
 */
int get_min_range(int list[], int first, int last);

/*
 * Sorts the data in array list
 * Pre: first n elements of list are defined and n >= 0
 */
void
select_sort(int list[], /* input/output – array being sorted */
            int n)      /* input – number of elements to sort */
{
    int fill,
        temp,
        index_of_min;
    /* index of first element in unsorted subarray */
    /* temporary storage */
    /* subscript of next smallest element */
    for (fill = 0; fill < n-1; ++fill) {
        /* Find position of smallest element in unsorted subarray */
        index_of_min = get_min_range(list, fill, n-1);

        /* Exchange elements at fill and index_of_min */
        if (fill != index_of_min) {
            temp = list[index_of_min];
            list[index_of_min] = list[fill];
            list[fill] = temp;
        }
    }
}
```

## 第 7.6 节练习

### 自查

- 1. 对于图 7.14 中的查找函数，如果：
  - a. 存储的最后一个 ID 与目标匹配？
  - b. 有多个 ID 与目标匹配？

- 2. 跟踪以下两个列表上的选择排序执行过程：

  ```
  8 53 32 54 74 3
  7 18 28 37 42 42
  ```

  - 显示每次交换后的数组。排序每个列表需要多少次交换？需要多少次比较？

- 3. 如何修改选择排序算法以按降序（分数最高者优先）获取分数？

### 编程

- 1. 根据数组输入参数语法显示中的函数 get_min_sub 编写函数 get_min_range（参见第 412 页）。函数 get_min_range 返回包含 int 类型值的数组部分中最小值的下标。它有三个参数：一个数组、子数组中的第一个下标和子数组中的最后一个下标。

- 2. 执行选择排序的另一种方法是将最大值放在位置 n-1，次大值放在位置 n-2，依此类推。编写此版本。

- 3. 修改函数 select_sort 的函数头和声明，使其能够对 double 类型值的数组进行排序。注意——某些变量仍应为 int 类型！

## 7.7 并行数组和枚举类型

并行数组：两个或多个具有相同元素个数的数组，用于存储关于一组数据对象的相关信息。

在本节中，我们讨论一组称为并行数组的数组，它们具有相同数量的元素。如果有 n 个元素，这些并行数组包含同一种类的 n 个对象的数据。此外，下标 i 处的所有数组元素都包含这 n 个对象中第 i 个对象的数据。

### 示例 7.11

我们为学生记录程序声明两个并行数组，如下所示：

```c
int id[NUM_STUDENTS];
double gpa[NUM_STUDENTS];
```

此处假设 NUM_STUDENTS 已经出现在类似于以下内容的 #define 指令中：

```c
#define NUM_STUDENTS 50
```

数组 id 和 gpa 各有 50 个元素。数组 id 的每个元素可用于存储整数值；数组 gpa 的每个元素可用于存储 double 类型的值。如果在用于评估绩点平均分范围和分布的问题中使用这些声明，可以将第一个学生的 ID 存储在 id[0] 中，并将同一学生的 gpa 存储在 gpa[0] 中。这些数组的示例如下所示。

![](img/944e01ebbdc28f505e9d5f582696b394_429_0.png)

图 7.17 显示了一个简单程序，该程序将数据读入这两个并行数组并显示存储的信息。我们仅显示每个数组前两个元素的输出。

### 图 7.17 并行数组中的学生数据

```c
/* Read data for parallel arrays and echo stored data. */
#include <stdio.h>
#define NUM_STUDENTS 50

int
main(void)
{
    int id[NUM_STUDENTS];
    double gpa[NUM_STUDENTS];
    int i;

    for (i = 0; i < NUM_STUDENTS; ++i) {
        printf("Enter the id and gpa for student %d ", i);
        scanf("%d%lf", &id[i], &gpa[i]);
        printf("%d %4.2f\n", id[i], gpa[i]);
    }
    return (0);
}
```

```
Enter the id and gpa for student 0: 5503 2.71
5503 2.71
Enter the id and gpa for student 1: 4556 3.09
4556 3.09
```

### 枚举类型

许多编程问题的良好解决方案需要新的数据类型。例如，在预算程序中，您可能需要区分以下费用类别：娱乐、房租、公用事业、食品、服装、汽车、保险和杂项。ANSI C 允许您通过创建带有有意义值列表的枚举类型，将数字代码与每个类别关联起来。

例如，枚举类型 expense_t 有八个可能的值：

```c
typedef enum
{entertainment, rent, utilities, food, clothing,
automobile, insurance, miscellaneous}
expense_t;
```

我们的新类型名 expense_t 的使用方式与使用 int 或 double 等标准类型相同。以下是变量 expense_kind 的声明：

```c
expense_t expense_kind;
```

按所示定义类型 expense_t 会导致枚举常量 entertainment 被表示为整数 0，常量 rent 被表示为整数 1，utilities 被表示为 2，依此类推。变量 expense_kind 和这八个枚举常量的处理方式与处理任何其他整数相同。图 7.18 显示了一个程序，该程序扫描表示费用代码的整数，并调用一个使用 switch 语句显示代码含义的函数。

标识符的作用域规则（参见第 6.4 节）适用于枚举类型和枚举常量。枚举常量必须是标识符；它们不能是数值、字符或字符串常量（例如，"entertainment" 不能作为枚举类型的值）。我们建议将类型定义放在任何 #define 和 #include 指令之后（参见图 7.18），以便可以在程序的所有部分中使用这些类型。保留字 typedef 可用于命名多种用户定义类型。我们将在第 10 章和第 13 章中研究其中一些用法。

### 图 7.18 预算费用的枚举类型

```c
/* Program demonstrating the use of an enumerated type */
#include <stdio.h>
typedef enum
{entertainment, rent, utilities, food, clothing,
automobile, insurance, miscellaneous}
expense_t;
void print_expense(expense_t expense_kind);
int
main(void)
{
expense_t expense_kind;
printf("Enter an expense code between 0 and 7>>");
scanf("%d", &expense_kind);
printf("Expense code represents ");
print_expense(expense_kind);
printf(".\n");
return (0);
}
/*
* Display string corresponding to a value of type expense_t
*/
void
print_expense(expense_t expense_kind)
{
switch (expense_kind) {
case entertainment:
printf("entertainment");
break;
case rent:
printf("rent");
break;
case utilities:
    printf("utilities");
    break;
case food:
    printf("food");
    break;
case clothing:
    printf("clothing");
    break;
case automobile:
    printf("automobile");
    break;
case insurance:
    printf("insurance");
    break;
case miscellaneous:
    printf("miscellaneous");
    break;

default:
    printf("\n*** INVALID CODE ***\n");
}
}
```

### 枚举类型定义

```
SYNTAX: typedef enum
       (identifier_list)
       enum_type;

EXAMPLE: typedef enum
         {monday, tuesday, wednesday, thursday,
         friday, saturday, sunday}
         day_t;
```

> 解释：定义了一个名为 enum_type 的新数据类型。该类型的有效值是 identifier_list 的标识符。第一个标识符由整数 0 表示，第二个由整数 1 表示，依此类推。
>
> 注意：在给定作用域中，特定标识符只能出现在一个 identifier_list 中。

标识符不能出现在多个枚举类型定义中。例如，定义

```c
typedef enum {
    monday, tuesday, wednesday, thursday, friday
} weekday_t;
```

不能与语法显示中所示的类型 day_t 一起使用。

关系运算符、赋值运算符甚至算术运算符都可以与枚举类型一起使用，就像与其他整数一样。对于类型 day_t，以下关系成立：

```
sunday < monday
wednesday < friday
tuesday >= sunday
```

我们可以结合使用算术运算符和强制类型转换来找到紧随当前值之后和之前的枚举常量。

### 示例 7.12

如果 today 和 tomorrow 是 day_t 类型的变量，则以下 if 语句根据 today 的值为 tomorrow 赋值：

```c
if (today == sunday)
    tomorrow = monday;
else
    tomorrow = (day_t)(today + 1);
```

由于一周的天数是循环的，当 today 为 sunday 时，tomorrow 应设置为 monday。类型 day_t 中的最后一个值（saturday）单独处理，因为向其整数表示加 1 会产生与有效 day_t 值不关联的结果。

由于 C 处理枚举类型值的方式与处理其他整数相同，C 不提供范围检查来验证存储在枚举类型变量中的值是否有效。例如，此赋值语句不会导致运行时错误，尽管它显然无效。

```c
today = saturday + 3;
```
