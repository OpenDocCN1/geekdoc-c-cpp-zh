

6. 对于作为局部变量声明的数组，函数数据区为所有数组元素分配空间。

7. 对于作为函数参数声明的数组，函数数据区仅为传递的实参数组的首元素指针分配空间。

8. 没有下标的数组名始终指向首个数组元素的地址；也就是说，它是一个指针。

9. 创建数组结果的函数应要求调用模块传递一个输出参数数组，用于存储结果。

10. 定义枚举类型需要列出作为类型值的标识符。每个值都由一个整数表示。使用枚举类型使程序更易读，因为类型的值对于特定应用程序是有意义的。

## 新的 C 结构

| 示例 | 效果 |
|---|---|
| **数组操作** | |
| **局部变量** | |
| `double data[30];`<br>`int matrix[2][3];` | 为数组 `data` 中的 30 个类型 `double` 项目分配存储空间（`data[0]`、`data[1]`，...，`data[29]`），并为二维数组 `matrix` 中的六个类型 `int` 项目（2 行 3 列）分配存储空间（`matrix[0][0]`、`matrix[0][1]`、`matrix[0][2]`、`matrix[1][0]`、`matrix[1][1]`、`matrix[1][2]`）。 |
| **初始化** | |
| `char vowels[5] =`<br>`{'A', 'E', 'I', 'O', 'U'};` | 为数组 `vowels` 中的五个类型 `char` 项目分配存储空间并初始化数组内容：`vowels[0]='A'`、`vowels[1]='E'`，...，`vowels[4]='U'`。 |
| `int id[2][2] =`<br>`{{1, 0}, {0, 1}};` | 为 2 x 2 矩阵 `id` 分配四个位置，并初始化存储，使 `id[0][0]=1`、`id[0][1]=0`、`id[1][0]=0` 和 `id[1][1]=1`。 |
| **输入参数** | |
| `void print_alpha(const char alpha[], const int m[], int a_size, int m_size) or ... (const char *alpha, ...` | 说明函数 `print_alpha` 仅将数组 `alpha` 和 `m` 用作输入参数——`print_alpha` 不会更改它们的内容。 |

## 新的 C 结构（续）

| 示例 | 效果 |
|---|---|
| 输出或输入/输出参数<br>`void fill(int nums[], int n)`<br>或<br>`fill(int *nums, int n)` | 说明函数 `fill` 既可以查看也可以修改传递给 `nums` 的实际参数数组。 |
| 数组引用<br>`if (data[0] < 39.8)`<br>`for (i = 0; i < 30; ++i)`<br>`data[i] /= 2.0;`<br>`for (i = 0; i < 2; ++i)`<br>`for (j = 0; j < 3; ++j)`<br>`printf("%6d", matrix[i][j]);`<br>`printf("\n");` | 将数组 `data` 的首元素值与 39.8 进行比较。<br>将数组 `data` 的每个元素除以 2，更改数组内容。<br>以 2 行 3 列显示 `matrix` 的内容。 |
| 枚举类型定义<br>`typedef enum`<br>`(keyboard, mouse, microphone,`<br>`laser, scanner, synthesizer)`<br>`periph_t;` | 定义了一个带有值 `keyboard`、`mouse`、`microphone`、`laser`、`scanner` 和 `synthesizer` 的枚举类型 `periph_t`。值将由整数 0（`keyboard`）到 5（`synthesizer`）表示。 |
| 枚举变量声明和赋值<br>`periph_t peripheral;`<br>`peripheral = scanner;` | 变量 `peripheral` 可以表示 `periph_t` 枚举常量中的任何一个。整数 4 存储在 `peripheral` 中，表示值 `scanner`。 |

## 快速检查练习

- 1. 什么是数据结构？
- 2. 数组下标表达式的数据类型是什么？
- 3. 同一数组的两个元素可以是不同的数据类型吗？
- 4. 如果数组声明有十个元素，程序必须使用全部十个吗？
- 5. 数组访问的两种方法称为 ________ 和 ________

- 6. 一个 ________ 循环允许我们轻松按 ________ 顺序访问数组的元素。

- 7. 这两个原型暗示了数组 `b` 使用上的什么区别？

```c
int fun_one(int b[], int n);
int fun_two(const int b[], int n);
```

- 8. 再看一遍练习 7 中的原型。为什么两个数组声明都不指定大小？

- 9. 设 `nums` 为包含 5 个类型 `int` 位置的数组。描述以下循环的工作原理。

```c
product = 1; i = 0;
for (value = scanf("%d", &n);
     value == 1 && i < 5;
     value = scanf("%d", &n))
     product *= value; nums[i++] = product;
```

- 10. 数组 `p` 有多少个元素？展示如何引用每个元素。

```c
int p[3][2];
```

- 11. 如果 `p` 是声明为 `double p[100];` 的数组，并且你看到类似 `sort_items(p, 100);` 的函数调用，你能判断会对 `p` 执行什么操作吗？

- 12. 考虑以下枚举类型定义：

```c
typedef enum {variables, keywords, constants, headers, loops}
class_t;
```

以下各项的值是多少？
a. `(class_t)4`
b. `(int)variables`
c. `(class_t)(7 - (int)headers)`

此代码片段显示什么？

```c
for (class_t class = loops; class >= variables; --class)
    printf("%d ", class);
printf("\n");
```

## 快速检查练习答案

- 1. 数据结构是主内存中相关值的分组。
- 2. 类型 int
- 3. 否
- 4. 否
- 5. 顺序，随机
- 6. 索引，顺序
- 7. 在 `fun_one` 中，`b` 可用作输出参数或输入/输出参数。在 `fun_two` 中，`b` 严格是输入参数数组。
- 8. 不需要 `b` 的大小，因为函数不为复制参数数组分配存储空间。仅将实际参数数组的起始地址存储在形参中。
- 9. 只要 `scanf` 继续返回值 1，除非下标 `i` 大于 5，否则循环体将更新乘积变量，并将乘积值存储在 `nums` 的下一个元素中，并递增循环计数器。循环在 EOF（`scanf` 返回负值）、无效数据或 `i` 不再小于 5 时退出。
- 10. `p` 有六个元素：`p[0][0]`、`p[0][1]`、`p[1][0]`、`p[1][1]`、`p[2][0]`、`p[2][1]`。
- 11. 通过查看函数调用 `sort_items`，可以判断数组的元素将被排序，因为数组的偏移量和数组的大小已作为参数传递给函数调用。
- 12. a. Loops
      b. 0
      c. Loops

```
4 3 2 1 0
```

## 复习问题

- 1. 找出以下 C 语句中的错误：

```c
int p[12], i;
for (i = 12; i > 0; --i)
    p[i] = i * i;
```

- 2. 会检测到该错误吗？如果会，何时检测？

声明一个名为 `months` 的整数类型值数组，可以使用一年中的任何月份作为下标来引用，其中 0 表示一月，1 表示二月，依此类推。

- 3. 以下代码中标记为 /* this one */ 的语句是有效的。正确还是错误？

```c
int counts[20], i;
/* Prompt the user for the even integer */
printf("Enter an even integer between 1 and 20> ");
scanf("%d", &i);
counts[20] = i; /* this one */
counts[i] = 1;
```

- 4. 选择数组元素进行处理的两种常见方式是什么？

- 5. 编写一个 C 程序片段，显示包含 20 个整数的数组 `x` 中最小和最大数的索引。假设数组 `x` 的每个元素已赋值。

- 6. 编写一个名为 `reverse` 的 C 函数，将名为 `x` 的数组作为输入参数，将名为 `y` 的数组作为输出参数。第三个函数参数是 `n`，即 `x` 中的值的数量。该函数应将 `x` 中的整数按逆序复制到 `y` 中（即，`y[0]` 获得 `x[n - 1]`，...，`y[n - 1]` 获得 `x[0]`）。

- 7. 编写一个程序片段，显示名为 `table` 的 5 x 3 类型 `double` 数组中每行值的总和。将显示多少个行总和？每个总和包含多少个元素？

- 8. 针对列总和回答复习问题 7。

- 9. 编写一个函数，用于显示（作为字符串）枚举类型 `season_t` 的值：

```c
typedef enum
{winter, spring, summer, fall}
season_t;
```

## 编程项目

- 1. 编写一个程序来评分 n 道选择题考试（n 在 5 到 50 之间），并提供关于最常错题的反馈。您的程序将从文件 `examdat.txt` 获取数据。文件的第一行包含考试的题数，后跟一个空格，然后是一个 n 字符的正确答案字符串。编写一个函数 `fgetAnswers`，从打开的输入文件中输入答案。随后的每一行包含一个整数学生 ID，后跟一个空格，然后是该学生的答案。函数 `fgetAnswers` 也可以调用以输入学生的答案。您的程序应生成一个输出文件 `report.txt`，包含答案键、每个学生的 ID 和每个学生的百分比得分。

