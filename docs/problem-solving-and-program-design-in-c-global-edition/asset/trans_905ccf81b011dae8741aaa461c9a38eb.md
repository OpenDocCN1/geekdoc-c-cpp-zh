

## 新的 C 构造（续）

| 构造 | 效果 |
| :--- | :--- |
| 带有联合体分量的结构体类型定义 | |
| `typedef struct { char interp; multi_t val; } choose_t;` | 定义了一个结构体类型 `choose_t`，带有一个分量 `interp`，其值（`'S' 表示字符串，`'I' 表示整数，`'D' 表示双精度浮点数`）指示联合体分量 `val` 哪种解释是有效的。 |

## 快速检查练习

- 1. 结构体和数组的主要区别是什么？你会用哪种来存储课程的目录描述？用哪种来存储课程中学生的姓名？

- 2. 如何访问结构体类型变量的分量？
  练习 3–8 参照以下类型 `student_t` 和变量 `stu1` 及 `stu2`。
  `typedef struct { char fst_name[20], last_name[20]; int score; char grade; } student_t; . . . student_t stu1, stu2;`

- 3. 将以下语句识别为可能有效或肯定无效。如果无效，请解释原因。
  a. `student_t stulist[30];`
  b. `printf("%s", stu1);`
  c. `printf("%d %c", stu1.score, stu1.grade);`
  d. `stu2 = stu1;`
  e. `if (stu2.score == stu1.score) printf("Equal");`
  f. `if (stu2 == stu1) printf("Equal structures");`

- g. `scan_student(&stu);`
- h. `stu2.last_name = "Martin";`
- 4. 编写一条语句，显示 `stu1` 的首字母缩写（带句点）。
- 5. 变量 `stu2` 有多少个分量？
- 6. 为类型 `student_t` 的变量编写函数 `scan_student` 和 `print_student`。
- 7. 声明一个包含 40 个 `student_t` 结构体的数组，并编写一段代码，分行显示列表中所有学生的姓名（*姓，名*）。
- 8. 识别以下每个引用的类型：
  a. `stu1`
  b. `stu2.score`
  c. `stu2.fst_name[3]`
  d. `stu1.grade`
- 9. 什么时候应该在结构体变量中使用联合体类型分量？

## 快速检查练习答案

- 1. 结构体可以拥有不同类型的分量，但数组的元素必须全部是相同类型。对目录项使用结构体，对学生姓名列表使用字符串数组。
- 2. 结构体的分量通过直接选择运算符后跟分量名来访问。
- 3. a. 有效
  b. 无效：`printf` 不接受结构体参数。
  c. 有效
  d. 有效
  e. 有效
  f. 无效：相等运算符不能用于结构体类型。
  g. 有效：（假设参数类型是 `student_t *`）
  h. 无效：不能用 = 复制字符串，除非在声明中（此情况需要 `strcpy`）
- 4. `printf("%c.%c.", stu1.fst_name[0], stu1.last_name[0]);`
- 5. 4
- 6.
```c
int
scan_student(student_t *stup) /* output - student structure to fill */
{
    int status,
    char temp[4]; /* temporary storage for grade */
    status = scanf("%s%s%d%s", stu->fst_name,
    stu->last_name,
    &stu->score,
    temp);
    if (status == 4) {
    status = 1;
    (*stu).grade = temp[0];
    } else if (status == EOF) {
    status = 0;
    }
    return (status);
}
```

```c
void print_student(student_t stu) /* input - student structure to
display */
{
printf("Student: %s, %s\n", stu.last_name,
stu.fst_name);
printf(" Score: %d Grade: %c\n", stu.score,
stu.grade);
}
```

- 7. student_t students[40];
  for (i = 0; i < 40; ++i)
  printf("%s, %s\n", students[i].last_name,
  students[i].fst_name);

- 8. a. student_t
  b. int
  c. char
  d. char

- 9. 当所需的结构体分量取决于一个分量的值时，在结构体变量中使用联合体类型分量。

## 复习问题

- 1. 定义一个名为 college_t 的结构体类型，包含学院名称、学院地址和课程数量（即学院提供的课程数）。

- 2. 编写一个 C 程序，扫描数据以填充下面声明的变量 college，然后用合适的标签显示结构体的内容。

```c
#define STR_LENGTH 50
typedef struct {
    char college_name[STR_LENGTH],
           student_name[STR_LENGTH],
           country[STR_LENGTH];
    int code;
} university_t;
...
university_t college;
```

- 3. 你将如何调用函数 scan_university，将 college 作为输出参数传递？

- 4. 找出并纠正以下程序中的错误：

```c
typedef struct
{
    char name[15],
         start_date[15],
         double hrs_worked,
summer_help_t;
/* prototype for function scan_sum_hlp goes here */
int
main(void)
{
    struct operator;
    scan_sum_hlp(operator);
    printf("%s\nStarting date: %s\nHours worked:
           %.2f\n", operator);
    return(0);
}
```

- 5. 定义一个数据结构来存储以下员工数据：薪水、部门、地址（包括街道地址、城市、州、邮编）和工作时间表（包括一周的工作报告，每个报告都有描述、时间和天数分量）。定义所需的任何数据类型。

## 编程项目

- 1. 定义一个结构体类型 auto_t 来表示汽车。包括制造商和型号（字符串）、里程表读数、制造日期和购买日期（使用另一个名为 date_t 的用户定义类型）以及油箱（使用一个名为 tank_t 的用户定义类型，带有油箱容量和当前燃油水平分量，两者均以加仑为单位）。编写 I/O 函数 scan_date、scan_tank、scan_auto、print_date、print_tank 和 print_auto，并编写一个驱动函数，反复填充和显示 auto 结构体变量，直到输入文件中遇到 eof。

  这是一个可供尝试的小数据集：
  Mercury Sable 99842 1 18 2001 5 30 1991 16 12.5
  Mazda Navajo 123961 2 20 1993 6 15 1993 19.3 16.7

- 2. 一家钢铁制造公司维护所有员工的数据，包括每位员工的姓名、唯一 ID、年龄、原籍城市、联系电话、所属部门和总薪水。该公司想要一个程序，可以根据员工的原籍城市对员工进行排序，以便轻松追踪有多少员工来自同一地区。使用 'strcmp' 编写一个 C 程序模块，将所有可用的城市名称按升序排序。

- 3. 用科学计数法表示的数由其尾数（一个分数）和指数（一个整数）表示。定义一个类型 sci_not_t，为这两个部分分别设置独立的分量。定义一个函数 scan_sci，从输入源中获取表示科学计数法正数的字符串，并将其分解为分量以存储在 sci_not_t 结构体中。输入值的尾数（m）应满足以下条件：0.1 <= m < 1.0。此外，编写函数来计算两个 sci_not_t 值的和、差、积和商。所有这些函数的结果类型都应为 sci_not_t，并确保结果的尾数在规定范围内。还要定义一个 print_sci 函数。然后，创建一个驱动程序来测试你的函数。你的输出应采用以下形式：

  输入值：0.25000e3 0.2000e1
  和：0.25200e3
  差：0.24800e3
  积：0.50000e3
  商：0.12500e3

- 4. 估计含有在固体培养基上生长不良的细菌的样本中细菌数量的微生物学家可能会使用一种称为最可能数（MPN）法的统计技术。五个营养培养基试管中的每一个都接收 10 ml 的样本。第二组五个试管每个接收 1 ml 样本，第三组五个试管中每个只放入 0.1 ml 样本。观察到细菌生长的每个试管都记录为阳性，三组的数量组合在一起形成一个三元组，例如 5-2-1，这意味着所有接收 10 ml 样本的五个试管都显示细菌生长，1 ml 组中只有两个试管显示生长，0.1 ml 组中只有一个试管呈阳性。微生物学家会使用这个阳性组合三元组作为索引，查阅如下表格，以确定每 100 ml 样本中细菌的最可能数量

## 最可能数法细菌浓度表

| 阳性组合 | MPN 指数/100 毫升 | 95% 置信区间 下限 | 上限 |
| :--- | :--- | :--- | :--- |
| 4-2-0 | 22 | 9 | 56 |
| 4-2-1 | 26 | 12 | 65 |
| 4-3-0 | 27 | 12 | 67 |
| 4-3-1 | 33 | 15 | 77 |
| 4-4-0 | 34 | 16 | 80 |
| 5-0-0 | 23 | 9 | 86 |
| 5-0-1 | 30 | 10 | 110 |
| 5-0-2 | 40 | 20 | 140 |
| 5-1-0 | 30 | 10 | 120 |
| 5-1-1 | 50 | 20 | 150 |
| 5-1-2 | 60 | 30 | 180 |
| 5-2-0 | 50 | 20 | 170 |
| 5-2-1 | 70 | 30 | 210 |
| 5-2-2 | 90 | 40 | 250 |
| 5-3-0 | 80 | 30 | 250 |
| 5-3-1 | 110 | 40 | 300 |
| 5-3-2 | 140 | 60 | 360 |

*微生物学导论，第 7 版，Gerard J. Tortora、Berdell R. Funke 和 Christine L. Case 编（旧金山，加利福尼亚州：Benjamin Cummings，2001 年），第 177 页。
