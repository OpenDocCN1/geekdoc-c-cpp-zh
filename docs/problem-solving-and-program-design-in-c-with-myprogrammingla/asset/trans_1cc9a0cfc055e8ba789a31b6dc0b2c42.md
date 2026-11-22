

| 用途 | 实现 |
|---|---|
| 函数输出参数 | 1. 函数形式参数声明为指针类型。<br>2. 调用中的实际参数是变量的地址。 |
| 数组（字符串） | 1. 数组变量声明显示数组大小。<br>2. 带无下标的数组名是一个指针：它表示初始数组元素的地址。 |
| 文件访问 | 1. 声明为 FILE * 类型的变量是指向包含文件访问信息的结构的指针。<br>2. 文件 I/O 函数（如 fscanf、fprintf、fread 和 fwrite）期望作为参数的文件指针类型为 FILE *。 |
| 作为另一个函数参数的函数 | 1. 声明可以包含 *，也可以不包含。<br>2. 仅函数名（无参数列表）是指向函数代码的指针。 |

原因，如果我们将字符串 surname 传递给一个函数，相应的形式参数可能声明为
char n[]
或
char *n

## 指向结构的指针

在第 10 章中，我们看到，我们自己定义的结构类型由 C 处理的方式与内置类型完全相同。具体来说，我们将结构化输出参数实现为指向结构的指针，而结构数组被表示为指向第一个数组元素的指针。

## 指针用途总结

表 13.1 总结了我们在前面章节中使用指针的方式。除了上述用途外，它还列出了这样一个事实：当我们进行程序控制的文件操作时，每个文件都表示为指向 FILE 结构的指针。

## 第 13.1 节练习

### 自查

- 1. 下面的不完整程序使用了多个指针变量。指出列出的哪些名称是指针，并对每个指针，注明它是文件指针、输出参数还是数组。
  - a. num_list
  - b. den_list
  - c. i
  - d. fracp
  - e. inp
  - f. nump
  - g. denomp
  - h. slash
  - i. status

```
#include <stdio.h>
#define SIZE 15
int fscan_frac(FILE *inp, int *nump, int *denomp);
int main(void)
{
int num_list[SIZE], den_list[SIZE], i;
FILE *fracp;
fracp = fopen("fracfile.txt", "r");
for (i = 0; i < SIZE; ++i)
fscan_frac(fracp, &num_list[i], &den_list[i]);
}
```

```
int fscan_frac(FILE *inp, int *nump, int *denomp)
{
char slash;
int status;
status = fscanf(inp, "%d %c%d", nump, &slash, denomp);
if (status == 3 && slash == '/')
status = 1;
else if (status != EOF)
status = 0;
return (status);
}
```

2. 在第 302 页的图 5.19 中，迭代逼近函数 bisect 的原型被声明为：
double bisect(double x_left, double x_right, double epsilon,
double f(double farg));
编写一个替代原型，明确显示参数 f 是一个函数指针。

## 13.2 动态内存分配

本节中，我们将遇到 C 使用指针的另一种场景——作为响应显式程序请求而分配的内存块的访问手段。我们已经看到，诸如下面的声明：

```
int     *nump;
char    *letp;
planet_t *planetp;
```

分配类型为“指向 int 的指针”、“指向 char 的指针”和“指向 planet_t 的指针”的变量，其中 planet_t 是像我们在第 10 章中定义的那样的用户定义结构类型。如果 nump、letp 和 planetp 是函数的局部变量，则它们在进入函数块时分配，如图 13.3 所示。

为了动态分配一个整型变量、一个字符型变量和一个结构化 planet_t 变量，我们调用 C 内存分配函数 malloc，它位于 stdlib 库中。该函数需要一个参数，即指示所需内存空间大小的数字。对我们计划在动态块中存储的数据类型应用 sizeof 运算符，即可得到所需的精确数字。因此，

```
malloc(sizeof (int))
```

该语句分配足够容纳一个 int 类型值的空间，并返回指向所分配块（其地址）的指针。

当然，在 C 中使用指针时，我们始终处理的是“指向某个特定类型的指针”，而不仅仅是“指针”。因此，malloc 返回值的数据类型 (void *) 应始终强制转换为我们需要的特定类型，例如

```
nump = (int *)malloc(sizeof (int));
letp = (char *)malloc(sizeof (char));
planetp = (planet_t *)malloc(sizeof (planet_t));
```

这三个赋值语句的结果如图 13.4 所示。请注意，分配新内存块的区域称为堆。函数 malloc 动态分配存储块的这个堆内存区域

![](img/944e01ebbdc28f505e9d5f582696b394_731_0.png)

### 图 13.4 为 int、char 和五个分量的 planet_t 结构动态分配变量

![](img/944e01ebbdc28f505e9d5f582696b394_732_0.png)

栈内存区域，其中函数数据区被分配和回收。存储区域与 **栈** 分开，栈是函数进入和退出时分配和回收函数数据区的内存区域。

可以使用间接运算符 (*) 将值存储在新分配的内存中，这是我们用来跟踪表示函数输出参数的指针时使用的同一运算符。用于跟踪表示函数输出参数的指针的语句如下：

`*nump = 307;`
`*letp = 'Q';`
`*planetp = blank_planet;`

如果假设 `blank_planet` 有以下声明，则会导致图 13.5 中的内存快照：

`planet_t blank_planet = {'*', 0, 0, 0, 0};`

## 访问动态分配结构的分量

在第 10 章中，我们看到，通过指针访问的结构分量可以使用间接运算符 (*) 和直接分量选择运算符 (.) 的组合来引用，例如

`(*planetp).name`

我们还遇到了 C 的单个运算符，它结合了这两个运算符的功能。这种间接分量选择运算符由字符序列 ->（一个减号后跟一个大于号）表示。因此，这两个表达式是等价的。

```
(*structp).component             structp->component
```

这两种表示法都可用于访问动态分配结构的分量。我们将使用更简洁的 ->。

图 13.6 中是显示我们动态分配的行星的语句（假设第 10.1 节中的 planet_t 定义）。

### 图 13.6 引用动态分配结构的分量

```
printf("%s\n", planetp->name);
printf(" Equatorial diameter: %.0f km\n", planetp->diameter);
printf(" Number of moons: %d\n", planetp->moons);
printf(" Time to complete one orbit of the sun: %.2f years\n",
       planetp->orbit_time);
printf(" Time to complete one rotation on axis: %.4f hours\n",
       planetp->rotation_time);
```

## 使用 calloc 进行动态数组分配

我们可以使用函数 malloc 分配任何内置或用户定义类型的单个内存块。要动态创建任何内置或用户定义类型元素的数组，我们使用 stdlib 中的连续分配函数 calloc。函数 calloc 接受两个参数：所需的数组元素数量和一个元素的大小。函数 calloc 将数组元素初始化为零。图 13.7 分配并填充三个数组——一个通过

### 图 13.7 使用 calloc 分配数组

```
#include <stdio.h> /* gives access to calloc */
int scan_planet(planet_t *plnp);

int
main(void)
{
    char    *string1;
    int     *array_of_nums;
    planet_t *array_of_planets;
    int     str_siz, num_nums, num_planets, i;
    printf("Enter string length and string> ");
    scanf("%d", &str_siz);
    string1 = (char *)calloc(str_siz, sizeof (char));
    scanf("%s", string1);
    printf("\nHow many numbers?> ");
    scanf("%d", &num_nums);
    array_of_nums = (int *)calloc(num_nums, sizeof (int));
    array_of_nums[0] = 5;
    for (i = 1; i < num_nums; ++i)
        array_of_nums[i] = array_of_nums[i - 1] * i;
    printf("\nEnter number of planets and planet data> ");
    scanf("%d", &num_planets);
    array_of_planets = (planet_t *)calloc(num_planets,
                                         sizeof (planet_t));
    for (i = 0; i < num_planets; ++i)
        ... scan_planet(&array_of_planets[i]);
}
```

Enter string length and string> 9 enormous

How many numbers?> 4

Enter number of planets and planet data> 2
Earth 12713.5 1 1.0 24.0
Jupiter 142800.0 4 11.9 9.925

