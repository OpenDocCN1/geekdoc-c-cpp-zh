
- 6. 如果转换不可能
- 7. 发出适当的错误消息。
- else
- 8. 计算并显示转换。
- 9. 获取要转换的值以及旧单位和新单位名称。

步骤 1 的细化如下。

- 1.1 打开数据库文件。
- 1.2 初始化下标变量 i。
- 1.3 从数据库文件扫描一个单位结构。
- 1.4 重复直到 EOF、数据格式错误或单位列表尝试溢出
    - 1.4.1 将单位结构存储在 units 数组中。
    - 1.4.2 更新 i。
    - 1.4.3 从文件扫描下一个单位结构。
- 1.5 关闭数据库文件。

我们将为步骤 1 (load_units)、步骤 1.3 和步骤 1.4.3 (scan_unit)、步骤 4 和步骤 5 中使用的搜索，以及步骤 8 的转换方面开发独立的函数。我们的搜索函数可以基于图 7.14 中使用的线性搜索算法。

## 实现

实现我们通用转换程序的代码如图 10.12 所示。在通用转换程序中，使用两种输入源是合理的。单位数据库取自文件 (units.txt)，该文件可以创建一次，然后用于程序的多次运行。相比之下，程序期望转换问题将以交互方式输入。

## 测试

除了使用易于验证的值测试液体体积、距离和质量单位的转换外，我们还应选择测试用例，以测试程序的每个错误消息功能。图 10.13 显示了一个小数据文件和转换程序的一次运行。此文件中的数据库假设使用米、升和千克的标准单位。请注意，程序所要求的只是数据库始终一致地使用某些标准单位。它不规定这些单位必须是什么。

### 图 10.12 使用结构数组的通用度量转换程序

```c
/*
 * Converts measurements given in one unit to any other unit of the same
 * category that is listed in the database file, units.txt.
 * Handles both names and abbreviations of units.
 */

#include <stdio.h>
#include <string.h>

#define NAME_LEN    30        /* storage allocated for a unit name    */
#define ABBREV_LEN  15        /* storage allocated for a unit abbreviation */
#define CLASS_LEN   20        /* storage allocated for a measurement class */
#define NOT_FOUND   -1        /* value indicating unit not found    */
#define MAX_UNITS   20        /* maximum number of different units handled */

typedef struct {
    char    name[NAME_LEN];   /* character string such as "milligrams" */
    char    abbrev[ABBREV_LEN];/* shorter character string such as "mg" */
    char    class[CLASS_LEN];  /* character string such as "pressure",
                                   "distance", "mass"    */
    double  standard;         /* number of standard units equivalent
                                   to this unit    */
} unit_t;

int fscan_unit(FILE *filep, unit_t *unitp);
void load_units(int unit_max, unit_t units[], int *unit_sizep);
int search(const unit_t units[], const char *target, int n);
double convert(double quantity, double old_stand, double new_stand);

int
main(void)
{
    unit_t  units[MAX_UNITS];   /* units classes and conversion factors*/
    int     num_units;          /* number of elements of units in use  */
    char    old_units[NAME_LEN];/* units to convert (name or abbrev)   */
    char    new_units[NAME_LEN];/* units to convert to (name or abbrev)*/
    int     status;             /* input status    */
    double  quantity;           /* value to convert    */
```

### 图 10.12 (续)

```c
int old_index, /* index of units element where */
new_index; /* index where new_units found */

/* Load units of measurement database */
load_units(MAX_UNITS, units, &num_units);

/* Convert quantities to desired units until data format error
(including error code returned when q is entered to quit) */
printf("Enter a conversion problem or q to quit.\n");
printf("To convert 25 kilometers to miles, you would enter\n");
printf("-> 25 kilometers miles\n");
printf("or, alternatively,\n");
printf("-> 25 km mi> ");

for (status = scanf("%lf%s%s", &quantity, old_units, new_units);
status == 3;
status = scanf("%lf%s%s", &quantity, old_units, new_units)) {
printf("Attempting conversion of %4.4f %s to %s ...\n",
quantity, old_units, new_units);
old_index = search(units, old_units, num_units);
new_index = search(units, new_units, num_units);
if (old_index == NOT_FOUND)
printf("Unit %s not in database\n", old_units);
else if (new_index == NOT_FOUND)
printf("Unit %s not in database\n", new_units);
else if (strcmp(units[old_index].class,
units[new_index].class) != 0)
printf("Cannot convert %s (%s) to %s (%s)\n",
old_units, units[old_index].class,
new_units, units[new_index].class);
else
printf("%4.4f %s = %4.4f %s\n", quantity, old_units,
convert(quantity, units[old_index].standard,
units[new_index].standard),
new_units);
printf("\nEnter a conversion problem or q to quit.\n > ");
}
```

### 图 10.12 (续)

```c
return (0);
}

/*
 * Gets data from a file to fill output argument
 * Returns standard error code: 1 => successful input, 0 => error,
 * negative EOF value => end of file
 */
int
fscan_unit(FILE *filep, /* input - input file pointer */
unit_t *unitp) /* output - unit_t structure to fill */
{
int status;

status = fscanf(filep, "%s%s%s%lf", unitp->name,
unitp->abbrev,
unitp->class,
&unitp->standard);

if (status == 4)
status = 1;
else if (status == EOF)
status = 0;

return (status);
}

/*
 * Opens database file units.txt and gets data to place in units until end
 * of file is encountered. Stops input prematurely if there are more than
 * unit_max data values in the file or if invalid data is encountered.
 */
void
load_units(int unit_max, /* input - declared size of units */
unit_t units[], /* output - array of data */
int *unit_sizep) /* output - number of data values
stored in units */
{
```

### 图 10.12 (续)

```c
FILE * inp;
unit_t data;
int i, status;
/* Gets database of units from file */
inp = fopen("units.txt", "r");
i = 0;
for (status = fscan_unit(inp, &data);
     status == 1 && i < unit_max;
     status = fscan_unit(inp, &data)) {
    units[i++] = data;
}
fclose(inp);
/* Issue error message on premature exit */
if (status == 0) {
    printf("\n*** Error in data format ***\n");
    printf("*** Using first %d data values ***\n", i);
} else if (status == EOF) {
    printf("\n*** Error: too much data in file ***\n");
    printf("*** Using first %d data values ***\n", i);
}
/* Send back size of used portion of array */
*unit_sizep = i;
}
/*
 * Searches for target key in name and abbrev components of first n
 * elements of array units
 *
 * Returns index of structure containing target or NOT_FOUND
 */
int
search(const unit_t units[], /* array of unit_t structures to search */
       const char *target,   /* key searched for in name and abbrev
                                components */
       int n)                /* number of array elements to search */
{
```

### 图 10.12 (续)

```c
int i,
found = 0, /* whether or not target has been found */
where; /* index where target found or NOT_FOUND */
/* Compare name and abbrev components of each element to target */
i = 0;
while (!found && i < n) {
if (strcmp(units[i].name, target) == 0 ||
strcmp(units[i].abbrev, target) == 0)
found = i;
else
++i;
}
/* Return index of element containing target or NOT_FOUND */
if (found)
where = i;
else
where = NOT_FOUND;
return (where);
}
```

给定两种度量在标准单位中的表示形式，将一种度量转换为另一种。例如，给定标准单位为英寸，将 24 英尺转换为码：quantity = 24，old_stand = 12（1 英尺有 12 英寸），new_stand = 36（1 码有 36 英寸），结果是 24 * 12 / 36，等于 8

```c
double
convert(double quantity, /* value to convert */
double old_stand, /* number of standard units in one of
quantity's original units */
double new_stand) /* number of standard units in 1 new unit */
{
return (quantity * old_stand / new_stand);
}
```
