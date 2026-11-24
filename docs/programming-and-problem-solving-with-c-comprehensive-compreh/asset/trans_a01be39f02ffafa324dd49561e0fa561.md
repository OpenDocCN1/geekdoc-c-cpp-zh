

```
11.6.4 for (day = 0; day <= 365; day++) {
    average = 0;
    total = 0;
    for (hour = 0; hour < 24; hour++) {
        total += allTemps[hour][day];
    }
    average = total / 24.0;
    cout << "Day " << day << " average = " << average << endl;
}
```

```
11.6.5 int game[3][4] = { { 1, 2, 2 }, { 0, 1, 0 }, { 1, 0, 2 } };
11.8.1 struct AccessPoint { int state; string month; };
AccessPoint building[15][10][12];
11.8.2 If the problem has a homogeneous collection of data that is ordered by more than two indexes.
11.8.3 float decadeTemps[24][366][10];
```

## 考试准备练习

- 1. 数组的组件可以是不同类型。正确或错误？
- 2. 数组的组件可以是任何类型。正确或错误？
- 3. 多维数组最多不超过四个维度。正确或错误？
- 4. 声明一维数组时，其大小必须用整数指定。正确或错误？
- 5. 索引表达式的类型可以是任何整型或枚举类型。正确或错误？
- 6. 如果程序尝试使用索引 -1 访问数组，会发生什么？
- 7. 数组上允许哪些聚合操作？
- 8. 术语“数组的基地址”指什么，在函数调用中如何使用？
- 9. 值返回函数可以返回哪种特殊类型的数组？
- 10. 如果要使用嵌套循环按行处理二维数组，在内层循环中应递增哪个维度的索引（行或列），在外层循环中应递增哪个？
- 11. 下列各数组各有多少个元素？
    - a. int x[27];
    - b. const int base = 10;
       int y[base + 5];
    - c. int z[100][100][100][100];
- 12. 以下代码段有什么问题？

```cpp
int prep[100];
for (int index = 1; index <= 100; index++)
    prep[index] = 0;
```

- 13. 以下代码段有什么问题？

```cpp
const int limit = 100;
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

- 14. 以下代码段有什么问题？

```cpp
typedef int Exrep[50];
Exrep Init(Exrep); // Prototype
```

- 15. 以下代码段有什么问题？

```cpp
int prepex[3][4] =
{
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9},
    {0, -1, -2}
};
```

- 16. 以下代码段存在什么潜在危险？

```cpp
int index;
int value;
int xeperp[100];
cin >> index >> value;
xeperp[index] = value;
```

- 17. 以下函数的副作用是什么？

```cpp
int Max (int trio[3])
{
    int temp;
    if (trio[0] > trio[1])
    {
        temp = trio[0];
        trio[1] = trio[0];
        trio[0] = temp;
    }
    if (trio[1] > trio[2])
    {
        temp = trio[2];
        trio[2] = trio[1];
        trio[1] = temp;
    }
    return trio[2];
}
```

- 18. 以下代码段输出什么？

```cpp
char pattern[5][5] =
{
    {'*', ' ', '*', ' ', '*'},
    { ' ', '*', ' ', '*', ' '},
    {'*', ' ', '*', ' ', '*'},
    { ' ', '*', ' ', '*', ' '},
    {'*', ' ', '*', ' ', '*'}
};
for (int outer = 0; outer < 5; outer++)
{
    for (int inner = 1; inner <= 5; inner++)
        cout << pattern[outer][inner % 5];
    cout << endl;
}
```

- 19. 鉴于练习18中 **pattern** 的声明，以下循环输出什么？

```cpp
for (int index = 0; index < 5; index++)
    cout << pattern[index][(index+2) % 5];
```

- 20. 鉴于练习18中 **pattern** 的声明，以下循环输出什么？

```cpp
for (int outer = 0; outer < 5; outer++)
{
    for (int inner = 0; inner < 5; inner++)
        cout << pattern[inner][outer];
    cout << endl;
}
```

- 21. 鉴于以下声明：

```cpp
int examPrep[12][15];
```

    - a. 编写一个循环，在 cout 上一行打印数组的第一行。
    - b. 编写一个循环，在 cout 上一行打印数组的第一列。
    - c. 编写一个循环，打印数组的前七行，每行一行。
    - d. 编写一个循环，倒序且颠倒地打印整个数组，使最后一行首先出现，且最后一列在左侧。

- 22. 索引表达式（如用于数组的那些）可以附加到任何指针变量上，即使它不指向数组。正确或错误？

## 编程热身练习

- 1. 编写以下声明。
    - a. 一个名为 topTenList 的数组，包含十个 string 类型的值。
    - b. 一个表示光谱七种主要颜色的枚举类型，以及一个可用光谱类型索引的匹配数组声明。该数组应称为 colorMix，并包含 float 类型的值。
    - c. 一个表示日历页上天数的二维数组，最多6周。将数组命名为 month，并声明一个由星期名称组成的枚举类型，可用于索引数组列。周应由 int 索引。对于数组的组件类型，声明一个结构体，包含一个名为 day 的 int 字段和一个名为 activity 的 string 字段。

- 2. 编写一个命名数组类型的声明，然后声明三个该类型的数组。数组类型应称为 DataSet，三个数组应称为 input、output 和 working。每个数组应容纳五个 float 值。

- 3. 使用练习2中声明的 DataSet 类型，声明一个包含三个数据集的数组，名为 set。

- 4. 使用练习3中声明的 set 数组，编写一个嵌套 for 循环，将三个数据集的所有值初始化为 0.0。

- 5. 编写一个名为 Equals 的函数的函数头，该函数接受两个练习2中声明的 DataSet 类型的数组并返回一个 bool 结果。数组参数应为 const，因为它们是函数的仅输入参数。

- 6. 编写练习5中描述的 Equals 函数的函数体。如果第一个数组的每个元素都等于第二个数组中对应的元素，则应返回 true。

- 7. 一个画廊需要跟踪其绘画和照片。墙上最多挂着120件艺术品。每件作品由以下信息描述：艺术家（string）标题（string）媒介（油画、水彩、粉彩、丙烯、印刷品、彩色照片、黑白照片）尺寸（struct）高度（int）宽度（int）挂置的房间（主厅、绿房、蓝房、北房、南房、入口、阳台）价格（float）编写一个表示艺术品的结构体声明。根据需要声明结构体和枚举类型，以构成 Artwork 类型的字段。再编写一个命名数组类型的声明，用于保存画廊中所有艺术品的列表。最后，声明一个此类型的数组，名为 currentList，以及一个 int 变量 numPieces。numPieces 变量包含数组中表示的作品数量。

- 8. 编写从练习7中声明的数组中检索以下值的表达式。
    - a. 第37件艺术品。
    - b. 第12件艺术品的标题。
    - c. 第85件艺术品的宽度。
    - d. 第120件艺术品的房间。
    - e. 第78件艺术品的艺术家姓名的首字母。

- 9. 编写一个 for 循环，打印练习7中定义的 currentList 数组中每件艺术品的艺术家、标题和价格列表。

- 10. 编写一个代码段，计算练习7中描述的画廊中所有艺术品的价格总和。

- 11. 编写一个代码段，输出练习7中描述的画廊蓝房中所有艺术品的标题。

- 12. 编写一个代码段，计算练习7中描述的画廊中面积大于400平方英寸的油画的价格总和。

- 13. 钢琴的调音采用的是略微不等的音阶（称为“平均律音阶”），而不是完全科学的音阶（即每个音的频率是其低八度相同音频率的两倍，称为“纯律音阶”）。因此，我们不能简单地计算一个音的频率，而必须将其保存在表中。声明一个二维数组（scale）来保存平均律音阶的频率。频率由 float 值表示。行维度由表示八度的 int 值索引（共有八个八度，编号0到7），另一个维度应由表示音符名称的枚举类型（Notes）索引。编写枚举类型的声明时，仅使用升号（不使用降号）。因此，一个八度的音符名称依次为 C、CSHARP、D、DSHARP、E、F、FSHARP、G、GSHARP、A、ASHARP 和 B。

- 14. 编写一个代码段，从名为 frequencies.dat 的文件中读取频率表到练习13中声明的 scale 数组。文件中的频率值每行一个。

- 15. 编写一个代码段，输出练习13中声明的 scale 数组第四八度中所有音符的频率。

- 16. 编写一个代码段，输出练习13中声明的 scale 数组中所有 C 音的频率。

- 17. 声明一个名为 humidity 的四维数组，由10年（0-9）、52周（0-51）、50个州（0-49）以及一个包含 MAX、MIN 和 AVERAGE 的枚举类型（名为 Type）索引。该数组保存湿度测量值（每个组件为 float）。

- 18. 编写一个名为 Reset 的 C++ 函数，将练习17中声明的 humidity 数组的所有组件设置为零。

- 19. 声明一个名为 TimePlace 的结构体类型，它有三个字段，分别对应练习17中声明的 humidity 数组的前三个索引值（年、周、州）。TimePlace 应有一个名为 difference 的第四个字段，类型为 float。然后编写一个名为 MaxSpread 的 C++ 函数，以 humidity 数组为参数；扫描它以找到一周内湿度差异最大的年、周和州；并将这些值作为 TimePlace 结构体返回。如果有多个周具有最大差异，则应返回第一个。

- 20. 编写一个代码段，输出练习17中 humidity 数组的 AVERAGE 组件，针对第23个州最近5年的所有周。

