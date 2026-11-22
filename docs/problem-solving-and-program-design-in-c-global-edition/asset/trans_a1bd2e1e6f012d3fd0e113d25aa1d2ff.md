
我们定义其类型的结构。接下来是数组元素为结构的声明。

```c
#define MAX_STU 50
#define NUM_PTS 10
typedef struct {
    int id;
    double gpa;
} student_t;
typedef struct {
    double x, y;
} point_t;
...
{
    student_t stulist[MAX_STU];
    point_t polygon[NUM_PTS];
}
```

示例数组 stulist 如图 10.11 所示。第一个学生的数据存储在结构 stulist[0] 中。各个数据项为 stulist[0].id 和 stulist[0].gpa。如图所示，stulist[0].gpa 为 2.71。

如果有用于扫描 student_t 结构的函数 scan_student，则可使用以下 for 语句将整个数组 stulist 填充为数据。

```c
for (i = 0; i < MAX_STU; ++i)
    scan_student(&stulist[i]);
```

此 for 语句将显示所有 id 编号：

```c
for (i = 0; i < MAX_STU; ++i)
    printf("%d\n", stulist[i].id);
```

在下一个案例研究中，我们将了解如何使用关于度量单位的描述性信息数组，以便实现将任何度量转换为同类别中的任何其他单位。

![](img/e2e5ec857f54673e4aa2136a3f11f564_617_0.png)

## 案例研究 通用度量转换

在当今计算机软件能够拼写检查文本并查找单词同义词的时代，使用打印表格手动转换英尺到米、升到夸脱等似乎很原始。

### 问题

我们希望有一个程序，它接受一个单位中的度量（例如，4.5 夸脱）并将其转换为另一个单位（例如，升）。例如，此转换请求

```
450 km miles
```

将导致以下程序输出

```
Attempting conversion of 450.0000 km to miles . . .
450.0000km = 279.6247 miles
```

如果请求在两个不同类别的单位（例如，液体体积到距离）之间进行转换，程序应输出错误消息。程序应在接受用户交互输入的转换问题之前，从输入文件中读取转换信息数据库。用户应能够通过名称（例如，kilograms）或缩写（例如，kg）指定单位。

### 分析

此程序的基本数据对象是度量单位。我们需要定义一种结构类型，将关于一个单位的所有相关属性分组。然后，我们可以将这些结构的数据库存储在数组中，并根据需要查找转换因子。要转换度量，用户需要以数字和字符串的形式提供度量（例如，5 kg 或 6.5 inches）。用户还必须输入所需单位的名称或缩写。

单位的属性包括其名称和缩写、其类别（质量、距离等），以及以其类别所选标准单位表示的单位。如果允许实际单位名称、类别名称和标准单位由输入文件的内容决定，则该程序可用于任何类别的度量以及基于我们字符集的任何语言中的单位。

### 数据需求

### 结构化数据类型

| 组件 | 描述 |
|------|------|
| name | 字符串，例如 "milligrams" |
| abbrev | 较短的字符串，例如 "mg" |
| class | 字符串 "liquid_volume"、"distance" 或 "mass" |
| standard | 等效于该单位的标准单位数量 |

### 问题常量

| 常量 | 值 | 描述 |
|------|-----|-----|
| NAME_LEN | 30 | 为单位名称分配的存储 |
| ABBREV_LEN | 15 | 为单位缩写分配的存储 |
| CLASS_LEN | 20 | 为度量类别分配的存储 |
| MAX_UNITS | 20 | 处理的不同单位的最大数量 |

### 问题输入

| 变量 | 描述 |
|------|-----|
| unit_t units[MAX_UNITS] | 表示单位转换因子数据库的数组 |
| double quantity | 要转换的值 |
| char old_units[NAME_LEN] | 要转换的单位的名称或缩写 |
| char new_units[NAME_LEN] | 要转换为的单位的名称或缩写 |

### 问题输出

给出转换的消息。

### 设计

### 算法

- 1. 加载度量单位数据库。
- 2. 获取要转换的值以及旧单位和新单位名称。
- 3. 重复直到遇到数据格式错误。
  - 4. 在数据库中搜索旧单位。
  - 5. 在数据库中搜索新单位。
- 6. if 转换不可能
- 7. 发出适当的错误消息。
- else
- 8. 计算并显示转换。
- 9. 获取要转换的值以及旧单位和新单位名称。

步骤 1 的细化如下。

- 1.1 打开数据库文件。
- 1.2 初始化下标变量 i。
- 1.3 从数据库文件中扫描一个单位结构。
- 1.4 重复直到遇到 EOF、数据格式错误或尝试溢出单位列表
  - 1.4.1 将单位结构存储在 units 数组中。
  - 1.4.2 更新 i。
  - 1.4.3 从文件中扫描下一个单位结构。
- 1.5 关闭数据库文件。

我们将为步骤 1（load_units）、步骤 1.3 和 1.4.3（scan_unit）、步骤 4 和 5 中使用的搜索，以及步骤 8 的转换方面开发单独的函数。我们可以将搜索函数基于图 7.14 中使用的线性搜索算法。

### 实现

实现我们通用转换程序的代码如图 10.12 所示。在通用转换程序中，使用两种输入源是合理的。单位数据库取自文件（units.txt），该文件可创建一次并用于多次程序运行。相比之下，程序期望转换问题将以交互方式输入。

### 测试

除了使用易于验证的值测试液体体积、距离和质量单位的转换外，还应选择测试用例来覆盖程序的每个错误消息功能。图 10.13 显示了一个小数据文件和转换程序的一次运行。该文件中的数据库假设标准单位为米、升和千克。请注意，程序所要求的只是数据库始终使用某些标准单位。它不规定这些单位必须是什么。

## 图 10.12 使用结构数组的通用度量转换程序

```c
/*
 * Converts measurements given in one unit to any other unit of the same
 * category that is listed in the database file, units.txt.
 * Handles both names and abbreviations of units.
 */
#include <stdio.h>
#include <string.h>

#define NAME_LEN 30 /* storage allocated for a unit name */
#define ABBREV_LEN 15 /* storage allocated for a unit abbreviation */
#define CLASS_LEN 20 /* storage allocated for a measurement class */
#define NOT_FOUND -1 /* value indicating unit not found */
#define MAX_UNITS 20 /* maximum number of different units handled */

typedef struct {
 char name[NAME_LEN]; /* character string such as "milligrams" */
 char abbrev[ABBREV_LEN]; /* shorter character string such as "mg" */
 char class[CLASS_LEN]; /* character string such as "pressure",
 "distance", "mass" */
 double standard; /* number of standard units equivalent
 to this unit */
} unit_t;

int fscan_unit(FILE *filep, unit_t *unitp);
void load_units(int unit_max, unit_t units[], int *unit_sizep);
int search(const unit_t units[], const char *target, int n);
double convert(double quantity, double old_stand, double new_stand);

int
main(void)
{
 unit_t units[MAX_UNITS]; /* units classes and conversion factors*/
 int num_units; /* number of elements of units in use */
 char old_units[NAME_LEN]; /* units to convert (name or abbrev) */
 char new_units[NAME_LEN]; /* units to convert to (name or abbrev)*/
 int status; /* input status */
 double quantity; /* value to convert */
 int old_index, /* index of units element where old_units found */
     new_index; /* index where new_units found */

 /* Load units of measurement database */
 load_units(MAX_UNITS, units, &num_units);

 /* Convert quantities to desired units until data format error
 (including error code returned when q is entered to quit) */
 printf("Enter a conversion problem or q to quit.\n");
 printf("To convert 25 kilometers to miles, you would enter\n");
 printf(">> 25 kilometers miles\n");
 printf("or, alternatively,\n");
 printf(">> 25 km mi\n");

 for (status = scanf("%lf%s%s", &quantity, old_units, new_units);
 status == 3;
 status = scanf("%lf%s%s", &quantity, old_units, new_units)) {
 printf("Attempting conversion of %4f %s to %s . . \n",
 quantity, old_units, new_units);
 old_index = search(units, old_units, num_units);
 new_index = search(units, new_units, num_units);
 if (old_index == NOT_FOUND)
 printf("Unit %s not in database\n", old_units);
 else if (new_index == NOT_FOUND)
 printf("Unit %s not in database\n", new_units);
 else if (strcmp(units[old_index].class,
 units[new_index].class) != 0)
 printf("Cannot convert %s (%s) to %s\n",
 old_units, units[old_index].class,
 new_units, units[new_index].class);
 else
 printf("%4.4f = %4f %s\n", quantity, old_units,
 convert(quantity, units[old_index].standard,
 units[new_index].standard),
 new_units);
 printf("\nEnter a conversion problem or q to quit.\n >");
 }
}
```
