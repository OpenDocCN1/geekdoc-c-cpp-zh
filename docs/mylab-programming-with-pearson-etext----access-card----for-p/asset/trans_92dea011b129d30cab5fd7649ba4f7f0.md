

## input_data 的算法设计

函数 input_data 的函数声明和描述性注释如显示 7.5 所示。如我们程序主体部分的代码（也在显示 7.5 中所示）所指示，当调用 input_data 时，形式数组参数将被数组 production 替换，并且由于最后一个工厂编号与工厂数量相同，形式参数 last_plant_number 将被 NUMBER_OF_PLANTS 替换。input_data 的算法很简单：

- 对于 plant_number 等于 1、2、一直到 last_plant_number 中的每个值，执行以下操作。
- 读取编号为 plant_number 的工厂的所有数据。
- 对这些数字求和。
- 将 production[plant_number - 1] 设置为该总和。

## input_data 的编码

input_data 函数的算法转换为以下代码：

```cpp
//Uses iostream:
void input_data(int a[], int last_plant_number)
{
    using namespace std;
    for (int plant_number = 1;
        plant_number <= last_plant_number; plant_number++)
    {
        cout << endl
            << "Enter production data for plant number "
            << plant_number << endl;
        get_total(a[plant_number - 1]);
    }
}
```

代码很常规，因为所有工作都由函数 get_total 完成，而我们仍需要设计该函数。但在继续讨论函数 get_total 之前，让我们先观察一下函数 input_data 的几点。请注意，我们将编号为 plant_number 的工厂的数据存储在索引为 plant_number-1 的索引变量中；这是因为数组总是从索引 0 开始，而工厂编号从 1 开始。另外，请注意，我们使用索引变量作为函数 get_total 的参数。函数 get_total 实际上完成了函数 input_data 的所有工作。

函数 get_total() 为一个工厂完成所有输入工作。它读取该工厂的生产数据，对这些数据求和，并将总和存储在该工厂的索引变量中。但是 get_total 不需要知道其参数是一个索引变量。对于像 get_total 这样的函数，索引变量就像任何其他 int 类型的变量一样。因此，get_total 将有一个普通的按引用传递的 int 类型参数。这意味着

## 显示 7.5 图形程序大纲

```cpp
1 //Reads data and displays a bar graph showing productivity for each plant.
2 #include <iostream>
3 #include <cstdlib>
4 const int NUMBER_OF_PLANTS = 4;
5 
6 void input_data(int a[], int last_plant_number);
7 //Precondition: last_plant_number is the declared size of the array a.
8 //Postcondition: For plant_number = 1 through last_plant_number:
9 // a[plant_number - 1] equals the total production for plant plant_number.
10 
11 void scale(int a[], int size);
12 //Precondition: a[0] through a[size - 1] each has a nonnegative value.
13 //Postcondition: a[i] has been changed to the number of 1000s (rounded to
14 // an integer) that were originally in a[i], for all i such that 0 <= i <= size - 1.
15 
16 void graph(const int asterisk_count[], int last_plant_number);
17 //Precondition: asterisk_count[0] through asterisk_count[last_plant_number - 1]
18 // have nonnegative values.
19 //Postcondition: A bar graph has been displayed saying that plant
20 // N has produced asterisk_count[N - 1] 1000s of units, for each N such that
21 // 1 <= N <= last_plant_number
22 
23 int main( )
24 {
25 using namespace std;
26 int production[NUMBER_OF_PLANTS];
27 
28 cout << "This program displays a graph showing\n"
29 << "production for each plant in the company.\n";
30 
31 input_data(production, NUMBER_OF_PLANTS);
32 scale(production, NUMBER_OF_PLANTS);
33 graph(production, NUMBER_OF_PLANTS);
34 
35 return 0;
36 }
```

get_total 只是一个普通的输入函数，就像我们在讨论数组之前见过的其他函数一样。函数 get_total 读取一组以哨兵值结束的数字，在读取过程中对这些数字求和，并将其参数（一个 int 类型的变量）的值设置为这个总和。函数 get_total 对我们来说没有什么新内容。显示 7.6 展示了 get_total 和 input_data 的函数定义。这些函数嵌入在一个简单的测试程序中。

## 测试 input_data

每个函数都应该在一个只包含该函数作为未测试函数的程序中进行测试。函数 input_data 包含对函数 get_total 的调用。因此，我们应该在一个专门的驱动程序中测试 get_total。一旦 get_total 已经完全测试，我们就可以使用它，就像在显示 7.6 中的程序一样，来测试函数 input_data。

在测试函数 input_data 时，我们应该包括对工厂所有可能类型的生产数据进行测试。我们应该包括一个没有生产数据的工厂（就像我们在显示 7.6 中为工厂 4 所做的那样）；我们应该包括一个只有一个生产数据的工厂的测试（就像我们在显示 7.6 中为工厂 3 所做的那样）；并且我们应该包括一个有多个生产数据的工厂的测试（就像我们在显示 7.6 中为工厂 1 和 2 所做的那样）。我们应该测试非零和零生产数据，这就是为什么我们在显示 7.6 中为工厂 2 的输入列表中包含了一个 0。

## scale 的算法设计

函数 scale 更改数组 production 中每个索引变量的值，使其显示要打印的星号数量。由于每 1000 个生产单位应有一个星号，因此每个索引变量的值必须除以 1000.0。然后，为了得到整数个星号，将此数字四舍五入到最接近的整数。此方法可用于缩放任何大小的任意数组 a 中的值，因此 scale 的函数声明（如在显示 7.5 中所示，此处重复）是用任意数组 a 和某个任意大小来表述的：

```cpp
void scale(int a[], int size);
//Precondition: a[0] through a[size - 1] each has a
//nonnegative value.
//Postcondition: a[i] has been changed to the number of 1000s
//(rounded to an integer) that were originally in a[i], for
//all i such that 0 <= i < size - 1.
```

当调用函数 scale 时，数组参数 a 将被数组 production 替换，形式参数 size 将被 NUMBER_OF_PLANTS 替换，因此函数调用如下所示：

```cpp
scale(production, NUMBER_OF_PLANTS);
```

函数 scale 的算法如下：

```cpp
for (int index = 0; index < size; index++)
```

将 a[index] 的值除以 1000，并将结果四舍五入到最接近的整数；结果是 a[index] 的新值。

## scale 的编码

scale 的算法转换为如下给出的 C++ 代码，其中 round 是我们仍需要定义的一个函数。函数 round 接受一个 double 类型的参数，并返回一个 int 类型的值，该值是最接近其参数的整数；也就是说，函数 round 将其参数四舍五入到最接近的整数。

## 显示 7.6 测试函数 input_data（第 1 部分，共 3 部分）

```cpp
//Tests the function input_data.
#include <iostream>
//const int NUMBER_OF_PLANTS = 4;

void input_data(int a[], int last_plant_number);
//Precondition: last_plant_number is the declared size of the array a.
//Postcondition: For plant_number = 1 through last_plant_number:
//a[plant_number-1] equals the total production for plant number plant_number.

void get_total(int& sum);
//Reads nonnegative integers from the keyboard and
//places their total in sum.

int main( )
{
using namespace std;
int production[NUMBER_OF_PLANTS];
char ans;

do
{
input_data(production, NUMBER_OF_PLANTS);
cout << endl
<< "Total production for each"
<< " of plants 1 through 4:\n";
for (int number = 1; number <= NUMBER_OF_PLANTS; number++)
cout << production[number - 1] << " ";

cout << endl
<< "Test Again?(Type y or n and Return): ";
cin >> ans;
}while ( (ans != 'N') && (ans != 'n') );

cout << endl;

return 0;
}
//Uses iostream:
void input_data(int a[], int last_plant_number)
{
using namespace std;
for (int plant_number = 1;
plant_number <= last_plant_number; plant_number++)
{
cout << endl
<< "Enter production data for plant number "
```

