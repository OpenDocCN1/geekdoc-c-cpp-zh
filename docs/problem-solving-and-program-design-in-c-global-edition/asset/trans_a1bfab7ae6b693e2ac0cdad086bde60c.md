

鉴于所示值已存储在 `resort` 中，请完成下表以检查您对组件选择的理解。

```
Variable resort, a structure of type location_t
.place Hawaii \0 ? ? . . .
.longitude 158 0 W
.latitude 21 30 N
```

| 引用 | 引用的数据类型 | 值 |
| :--- | :--- | :--- |
| resort.latitude | long_lat_t | 21 30 'N' |
| resort.place | | |
| resort.longitude.direction | | |
| | int | 30 |
| resort.place[3] | | |

3. 教材的目录条目包括作者姓名、书名、出版社和出版年份。声明结构体类型 `catalog_entry_t` 和变量 `book`，并编写语句将该教材的相关数据存储在 `book` 中。

## 10.2 作为输入和输出参数的结构体类型数据

当结构体变量作为输入参数传递给函数时，其所有组件值都会被复制到函数对应形参的组件中。当此类变量用作输出参数时，必须以与传递标准类型 `char`、`int` 和 `double` 的输出参数相同的方式应用取地址运算符。

### 示例 10.3

我们来自示例 10.1 和示例 10.2 的天文台程序经常需要作为一个整体输出关于行星的所有描述性数据。图 10.2 显示了一个用于此目的的函数。

要显示我们结构体 `current_planet` 的值，我们将使用调用语句

```
print_planet(current_planet);
```

### 图 10.2 带有结构体输入参数的函数

```
/* 
 * Displays with labels all components of a planet_t structure 
 */
void print_planet(planet_t pl) /* input – one planet structure */
{
    printf("%s\n", pl.name);
    printf(" Equatorial diameter: %.0f km\n", pl.diameter);
    printf(" Number of moons: %d\n", pl.moons);
    printf(" Time to complete one orbit of the sun: %.2f years\n",
           pl.orbit_time);
    printf(" Time to complete one rotation on axis: %.4f hours\n",
           pl.rotation_time);
}
```

拥有像 print_planet 这样的输出函数，有助于我们将行星对象视为更高抽象层次的概念，而不是作为组件的临时集合。

另一个有助于我们将行星视为数据对象的函数是执行两个行星相等性比较的函数。虽然 C 允许使用赋值运算符复制结构体，但相等和不等运算符不能作为一个整体应用于结构体类型。图 10.3 显示了一个 planet_equal 函数，它以两个行星作为输入参数，并根据所有组件是否匹配返回 1 或 0。

### 图 10.3 比较两个结构体值是否相等的函数

```
#include <string.h>
/*
 * Determines whether or not the components of planet_1 and planet_2 match
 */
int
planet_equal(planet_t planet_1, /* input – planets to
                                           compare */
             planet_t planet_2) /* */
{

### 图 10.3（续）

```
return (strcmp(planet_1.name, planet_2.name) == 0 &&
       planet_1.diameter == planet_2.diameter &&
       planet_1.moons == planet_2.moons &&
       planet_1.orbit_time == planet_2.orbit_time &&
       planet_1.rotation_time == planet_2.rotation_time);
}
```

行星输入函数也将帮助我们将 current_planet 作为 planet_t 数据进行处理。图 10.4 显示了 scan_planet 函数，它类似于 scanf，因为它接受一个输出参数，如果其单个输出参数成功填充则返回值 1，如果出现错误则返回值 0，如果遇到文件末尾则返回负值 EOF。

从本示例可以看出，使用 * 和 . 运算符操作结构体输出参数确实需要您牢记 C 的运算符优先级规则。为了使用 scanf 将值存储在地址存储在 plnp 中的结构体的一个组件中，我们必须按顺序执行以下步骤：

- 1. 跟随 plnp 中的指针到达结构体。
- 2. 选择感兴趣的组件。
- 3. 除非该组件是数组（例如，图 10.4 中的组件 name），否则获取其地址以传递给 scanf。

当我们检查优先级图表（参见表 10.1）时，我们发现引用 &*plnp.diameter 会尝试在步骤 1 之前执行步骤 2。出于此原因，图 10.4 中的函数通过对间接引用（指针跟随）运算符（即一元运算符 *）的应用加括号来覆盖默认运算符优先级。

图 10.5 显示了在 main 中执行以下语句时函数 main 和 scan_planet 的数据区域：status = scan_planet(&current_planet);

我们假设 scan_planet 调用 scanf 的赋值语句刚刚执行完毕，并且它已成功为输出参数结构体的所有组件获取了输入值。

在表 10.2 中，我们分析了来自函数 scan_planet 的引用 &(*plnp).diameter。C 还提供了一个单一运算符，它结合了间接引用和组件选择运算符的功能。这种间接组件选择

### 图 10.4 带有结构体输出参数的函数

```
/*
 * Fills a type planet_t structure with input data. Integer returned as
 * function result is success/failure/EOF indicator.
 *
 * 1 => successful input of one planet
 * 0 => error encountered
 * EOF => insufficient data before end of file
 *
 * In case of error or EOF, value of type planet_t output argument is
 * undefined.
 */
int
scan_planet(planet_t *plnp) /* output - address of planet_t structure
                             to fill */
{
    int result;

    result = scanf("%s%lf%d%lf%lf", (*plnp).name,
                   &(*plnp).diameter,
                   &(*plnp).moons,
                   &(*plnp).orbit_time,
                   &(*plnp).rotation_time);

    if (result == 5)
        result = 1;
    else if (result == EOF)
        result = 0;

    return (result);
}
```

运算符由字符序列 ->（减号后跟大于号）表示。因此，这两个表达式是等价的。

```
(*structp).component structp->component
```

如果我们使用 -> 运算符重写图 10.4 中的 scan_planet 函数，则对 result 的赋值将为

```
result = scanf("%s%lf%d%lf%lf", plnp->name,
             &plnp->diameter,
             &plnp->moons,
             &plnp->orbit_time,
             &plnp->rotation_time);
```

### 图 10.5 在执行 status = scan_planet(&current_planet) 期间 main 和 scan_planet 的数据区域

![](img/e2e5ec857f54673e4aa2136a3f11f564_602_0.png)

在下一节中，我们将看到如何编写一个函数，用输入数据填充 planet_t 结构体，并将此结构体作为函数值返回。这种处理结构体输入的替代方法避免了对间接引用的需求，但它不能像 scan_planet 那样以函数值的形式返回状态指示器。

### 表 10.2 引用 &(*plnp).diameter 的逐步分析

| 引用 | 类型 | 值 |
|---|---|---|
| plnp | planet_t * | main 中称为 current_planet 的结构体的地址 |
| *plnp | planet_t | main 中称为 current_planet 的结构体 |
| (*plnp).diameter | double | 12713.5 |
| &(*plnp).diameter | double * | main 中称为 current_planet 的结构体中彩色组件的地址 |

## 第 10.2 节练习

### 自查

- 1. 编写函数 print_long_lat、long_lat_equal 和 scan_long_lat，以执行 long_lat_t 类型数据的输出、相等性比较和输入（参见第 10.1 节末尾的自查练习 1）。
- 2. 假设您有一个函数 verify_location，它操作类型为 location_t 的结构体输入/输出参数（参见第 10.1 节末尾的自查练习 2）。下图显示了在调用 code = verify_location(resort) 执行期间函数 main 和 verify_location 的数据区域。

用图中适用于 verify_location 的引用完成下表（如果需要此类引用的话）。

![](img/e2e5ec857f54673e4aa2136a3f11f564_603_0.png)

