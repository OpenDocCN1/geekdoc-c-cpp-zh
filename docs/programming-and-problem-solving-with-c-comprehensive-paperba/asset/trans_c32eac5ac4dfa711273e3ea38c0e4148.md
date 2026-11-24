

- 5. 索引表达式的类型可以是任何整型或枚举类型。判断正误？

- 6. 如果程序尝试使用 -1 作为索引访问数组，会发生什么？

- 7. 数组上允许哪些聚合操作？

- 8. “数组的基地址”术语指什么，在函数调用中如何使用？

- 9. 值返回函数可以返回哪种特殊类型的数组？

- 10. 如果要使用嵌套循环按行处理二维数组，应该在内层循环中递增哪个维度的索引（行或列），在外层循环中递增哪个？

- 11. 下列各数组中各有多少个元素？
  - a. int x[27];
  - b. const int base = 10;
    int y[base + 5];
  - c. int z[100][100][100][100];

- 12. 下列代码段有什么问题？
```cpp
int prep[100];
for (int index = 1; index <= 100; index++)
   prep[index] = 0;
```

- 13. 下列代码段有什么问题？
```cpp
const int Limit = 100;
int eprep[limit];
int exam[limit];
for (int index = 0; index <= limit - 1; index++)
{
   eprep[index] = 0;
   exam[index] = 0;
}
if (eprep == exam)
   cout << "Equal";
```

- 14. 下列代码段有什么问题？
```cpp
typedef int Exprep[50];
Exprep Init(Exprep); // Prototype
```

- 15. 下列代码段有什么问题？
```cpp
int prepex[3][4] =
{
   {1, 2, 3},
   {4, 5, 6},
   {7, 8, 9},
   {0, -1, -2}
};
```

- 16. 下列代码段存在什么潜在危险？
```cpp
int index;
int value;
int xeperp[100];
cin >> index >> value;
xeperp[index] = value;
```

- 17. 下列函数的副作用是什么？
```cpp
int Max (int trio[3])
{
    int temp;
    if (trio[0] > trio[1])
    {
        temp = trio[1];
        trio[1] = trio[0];
        trio[0] = temp;
    }
    if (trio[0] > trio[2])
    {
        temp = trio[2];
        trio[2] = trio[1];
        trio[1] = temp;
    }
    return trio[2];
}
```

- 18. 下列代码段输出什么？
```cpp
char pattern[5][5] =
{
    {'.', '.', '.', '.', '*'},
    {'.', '.', '.', '*', '.'},
    {'.', '.', '*', '.', '.'},
    {'.', '*', '.', '.', '.'},
    {'*', '.', '.', '.', '.'}
};
for (int outer = 0; outer < 5; outer++)
    for (int inner = 0; inner < 5; inner++)
        cout << pattern[outer][inner] % 5;
        cout << endl;
}
```

- 19. 鉴于练习 18 中 pattern 的声明，下列循环输出什么？
```cpp
for (int index = 0; index < 5; index++)
    cout << pattern[index][(index*2) % 5];
```

- 20. 鉴于练习 18 中 pattern 的声明，下列循环输出什么？
```cpp
for (int outer = 0; outer < 5; outer++)
    for (int inner = 0; inner < 5; inner++)
        cout << pattern[inner][outer];
        cout << endl;
}
```

- 21. 鉴于以下声明：
```cpp
int examPrep [12][15];
```
  - a. 编写一个循环，在 cout 上一行打印数组的第一行。
  - b. 编写一个循环，在 cout 上一行打印数组的第一列。
  - c. 编写一个循环，打印数组的前七行，每行单独一行。
  - d. 编写一个循环，将整个数组倒序且颠倒打印，使最后一行首先出现，且最后一列在左侧。

- 22. 索引表达式（类似于用于数组的那些）可以附加到任何指针变量上，即使它不指向数组。判断正误？

## 编程热身练习

- 1. 编写以下声明。
  - a. 一个名为 topTenList 的数组，包含十个 string 类型的值。
  - b. 一个表示光谱七种主要颜色的枚举类型，以及一个可由光谱类型索引的匹配数组声明。该数组应称为 colorMix，并包含 float 类型的值。
  - c. 一个表示日历页最多 6 周天数的二维数组。将数组命名为 month，并声明一个由星期名称组成的枚举类型，可用于索引数组列。周应由 int 索引。对于数组的元素类型，声明一个结构体，包含一个名为 day 的 int 字段和一个名为 activity 的 string 字段。

- 2. 编写一个命名数组类型的声明，然后声明该类型的三个数组。数组类型应称为 DataSet，三个数组应称为 input、output 和 working。每个数组应包含五个 float 值。

- 3. 使用练习 2 中声明的 DataSet 类型，声明一个包含三个数据集的数组，名为 set。

- 4. 使用练习 3 中声明的 set 数组，编写一个嵌套 For 循环，将三个数据集的所有值初始化为 0.0。

- 5. 为名为 Equals 的函数编写函数头，该函数接受练习 2 中声明的 DataSet 类型的两个数组并返回 bool 结果。数组参数应为 const，因为它们是函数的仅输入参数。

- 6. 编写练习 5 中描述的 Equals 函数的函数体。如果第一个数组的每个元素都等于第二个数组中对应的元素，则应返回 true。

- 7. 一个画廊需要跟踪其绘画和照片。墙上最多挂有 120 件艺术品。每件艺术品由以下信息描述：
  - 艺术家 (string)
  - 标题 (string)
  - 媒介（oil、watercolor、pastel、acrylic、print、color photo、black-and-white photo）
  - 尺寸 (struct)
    - 高度 (int)
    - 宽度 (int)
  - 悬挂房间（main、green、blue、north、south、entry、balcony）
  - 价格 (float)
  编写一个表示艺术品的结构体声明。根据需要声明结构体和枚举类型，以构成 Artwork 类型的字段。再编写一个命名数组类型的声明，用于存储画廊中所有艺术品的列表。最后，声明该类型的一个名为 currentList 的数组和一个 int 变量 numPieces。numPieces 变量包含数组中表示的作品数量。

- 8. 编写表达式，从练习 7 中声明的数组中检索以下值。
  - a. 第 37 件艺术品。
  - b. 第 12 件艺术品的标题。
  - c. 第 85 件艺术品的宽度。
  - d. 第 120 件艺术品的房间。
  - e. 第 78 件艺术品艺术家姓名的首字母。

- 9. 编写一个 For 循环，打印 currentList 数组中每件艺术品的艺术家、标题和价格列表。

- 10. 编写一个代码段，计算练习 7 中描述的画廊中所有艺术品的价格总和。

- 11. 编写一个代码段，输出练习 7 中描述的画廊蓝房间中所有艺术品的标题。

- 12. 编写一个代码段，计算练习 7 中描述的画廊中尺寸大于 400 平方英寸的油画的价格总和。

- 13. 钢琴的调音采用的是略微不等 temperament（称为“平均律”），而不是完全科学的音阶（即同一个音高八度的频率是低八度同音的两倍，称为“纯律”）。因此，我们不能简单计算音符的频率，而必须将其保存在表格中。声明一个二维数组（scale）来保存平均律的频率。频率用 float 值表示。行维度由表示八度的 int 值索引（共有八个八度，编号 0 到 7），另一维度应由表示音符名称的枚举类型（Notes）索引。编写枚举类型声明时，仅使用升号（不使用降号）。因此，一个八度的音符名称按顺序为 C、CSHARP、D、DSHARP、E、F、FSHARP、G、GSHARP、A、ASHARP 和 B。

- 14. 编写一个代码段，从名为 frequencies.dat 的文件中读取频率表到练习 13 中声明的 scale 数组。文件中的频率值每行一个。

- 15. 编写一个代码段，输出练习 13 中声明的 scale 数组第四个八度中所有音符的频率。

- 16. 编写一个代码段，输出练习 13 中声明的 scale 数组中所有 C 音的频率。

- 17. 声明一个名为 humidity 的四维数组，其索引分别为 10 年（0–9）、52 周（0–51）、50 个州（0–49）以及一个包含 MAX、MIN 和 AVERAGE 的枚举类型（名为 Type）。该数组存储湿度测量值（每个分量为 float）。

- 18. 编写一个名为 Reset 的 C++ 函数，将练习 17 中声明的 humidity 数组的所有分量设置为零。

- 19. 声明一个名为 TimePlace 的结构体类型，它有三个字段，分别对应练习 17 中声明的 humidity 数组的前三个索引值（年、周、州）。TimePlace 应有一个名为 difference 的第四个字段，类型为 float。然后编写一个名为 MaxSpread 的 C++ 函数，该函数以 humidity 数组为参数，扫描该数组以找到一周内湿度差异最大的年、周和州，并将这些值作为 TimePlace 结构体返回。如果有多个周具有最大差异，则应返回第一个。

