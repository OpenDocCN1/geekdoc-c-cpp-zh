

## 显示 7.5 图形程序大纲

```cpp
1 //Reads data and displays a bar graph showing productivity for each plant.
2 #include <iostream>
3 
4 const int NUMBER_OF_PLANTS = 4;
5 
6 void input_data(int a[], int last_plant_number);
7 //Precondition: last_plant_number is the declared size of the array a.
8 //Postcondition: For plant_number = 1 through last_plant_number:
9 //a[plant_number - 1] equals the total production for plant plant_number.
10 
11 void scale(int a[], int size);
12 //Precondition: a[0] through a[size - 1] each has a nonnegative value.
13 //Postcondition: a[i] has been changed to the number of 1000s (rounded to
14 //an integer) that were originally in a[i], for all i such that 0 <= i <= size - 1.
15 
16 void graph(const int asterisk_count[], int last_plant_number);
17 //Precondition: asterisk_count[0] through asterisk_count[last_plant_number - 1]
18 //have nonnegative values.
19 //Postcondition: A bar graph has been displayed saying that plant
20 //number N has produced asterisk_count[N - 1] 1000s of units, for each N such that
21 //1 <= N <= last_plant_number
22 
23 int main( )
24 {
25     using namespace std;
26     int production[NUMBER_OF_PLANTS];
27 
28     cout << "This program displays a graph showing\n"
29         << "production for each plant in the company.\n";
30 
31     input_data(production, NUMBER_OF_PLANTS);
32     scale(production, NUMBER_OF_PLANTS);
33     graph(production, NUMBER_OF_PLANTS);
34 
35     return 0;
36 }
```

get_total 只是一个普通的输入函数，就像我们在讨论数组之前见过的其他函数一样。函数 get_total 读取一组以哨兵值结束的数字，在读取的同时对数字求和，并将其参数（一个 int 类型的变量）的值设置为这个和。对我们来说，函数 get_total 中没有什么新内容。显示 7.6 展示了 get_total 和 input_data 的函数定义。这些函数嵌入在一个简单的测试程序中。

## 测试 input_data

每个函数都应该在一个仅包含该未经测试函数的程序中进行测试。函数 input_data 包含对函数 get_total 的调用。因此，我们应该在一个专门的驱动程序中测试 get_total。一旦 get_total 经过完全测试，我们就可以在像显示 7.6 中那样的程序里使用它来测试函数 input_data。

在测试函数 input_data 时，我们应该包括针对工厂所有可能类型的产量数据的测试。我们应该包括一个没有产量数据的工厂（就像我们在显示 7.6 中为工厂 4 所做的那样）；我们应该包括一个只有一个产量数据的工厂的测试（就像我们在显示 7.6 中为工厂 3 所做的那样）；并且我们应该包括一个有多个产量数据的工厂的测试（就像我们在显示 7.6 中为工厂 1 和 2 所做的那样）。我们应该测试非零和零产量数据，这就是为什么我们在显示 7.6 中为工厂 2 的输入列表中包含了一个 0。

## scale 的算法设计

函数 scale 更改数组 production 中每个索引变量的值，以便显示要打印出的星号数量。由于每 1000 个生产单位应对应一个星号，每个索引变量的值必须除以 1000.0。然后，为了得到整数个星号，将此数四舍五入到最接近的整数。此方法可用于对任何大小的任意数组 a 中的值进行缩放，因此 scale 的函数声明（如显示 7.5 所示，此处重复）是用任意数组 a 和某个任意大小来表述的：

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

- for (int index = 0; index < size; index++)
  将 a[index] 的值除以 1000.0 并将结果四舍五入到最接近的整数；结果是 a[index] 的新值。

## scale 的编码

scale 的算法转换为如下给出的 C++ 代码，其中 round 是我们仍需定义的一个函数。函数 round 接受一个 double 类型的参数，并返回一个 int 类型的值，该值是最接近其参数的整数；也就是说，函数 round 将把其参数四舍五入到最接近的整数。

## 显示 7.6 测试函数 input_data（第 1 部分，共 3 部分）

```cpp
1 //Tests the function input_data.
2 #include <iostream>
3 const int NUMBER_OF_PLANTS = 4;
4
5 void input_data(int a[], int last_plant_number);
6 //Precondition: last_plant_number is the declared size of the array a.
7 //Postcondition: For plant_number = 1 through last_plant_number:
8 //a[plant_number-1] equals the total production for plant number plant_number.
9
10 void get_total(int& sum);
11 //Reads nonnegative integers from the keyboard and
12 //places their total in sum.
13
14 int main( )
15 {
16 using namespace std;
17 int production[NUMBER_OF_PLANTS];
18 char ans;
19
20 do
21 {
22 input_data(production, NUMBER_OF_PLANTS);
23 cout << endl
24 << "Total production for each"
25 << " of plants 1 through 4:\n";
26 for (int number = 1; number <= NUMBER_OF_PLANTS; number++)
27 cout << production[number - 1] << " ";
28 cout << endl
29 << "Test Again?(Type y or n and Return): ";
30 cin >> ans;
31 } while (ans != 'N' && ans != 'n' );
32 cout << endl;
33 return 0;
34 }
35 //Uses iostream:
36 void input_data(int a[], int last_plant_number)
37 {
38 using namespace std;
39 for (int plant_number = 1;
40 plant_number <= last_plant_number; plant_number++)
41 {
42 cout << endl
43 << "Enter production data for plant number "
```

## 显示 7.6 测试函数 input_data（第 2 部分，共 3 部分）

```cpp
<< plant_number << endl;
get_total(a[plant_number - 1]);
}
}

//Uses iostream:
void get_total(int& sum)
{
    using namespace std;
    cout << "Enter number of units produced by each department.\n"
         << "Append a negative number to the end of the list.\n";

    sum = 0;
    int next;
    cin >> next;
    while (next != 0)
    {
        sum = sum + next;
        cin >> next;
    }

    cout << "Total = " << sum << endl;
}
```

## 示例对话

输入工厂 1 的生产数据
输入每个部门生产的单位数。
在列表末尾追加一个负数。
1 2 3 -1
总计 = 6
输入工厂 2 的生产数据
输入每个部门生产的单位数。
在列表末尾追加一个负数。
0 2 3 -1
总计 = 5
输入工厂 3 的生产数据
输入每个部门生产的单位数。
在列表末尾追加一个负数。
2 -1
总计 = 2

## 显示 7.6 测试函数 input_data（第 3 部分，共 3 部分）

输入工厂 4 的生产数据
输入每个部门生产的单位数。
在列表末尾追加一个负数。
-1
总计 = 0
工厂 1 到 4 的总生产量为：
6 5 2 0
再测试一次？（输入 y 或 n 并回车）：n

```cpp
void scale(int a[], int size)
{
    for (int index = 0; index < size; index++)
        a[index] = round(a[index]/1000.0 );
}
```

请注意，我们除以的是 1000.0，而不是 1000（没有小数点）。如果我们除以 1000，则会执行整数除法。例如，2600/1000 会给出答案 2，但 2600/1000.0 会给出答案 2.6。诚然，四舍五入后我们希望最终答案是一个整数，但我们希望 2600 除以 1000 在四舍五入为整数时产生 3，而不是 2。

我们现在转向函数 round 的定义，该函数将其参数四舍五入到最接近的整数。例如，round(2.3) 返回 2，round(2.6) 返回 3。函数 round 的代码（以及 scale 的代码）在显示 7.7 中给出。函数 round 的代码可能需要稍作解释。

函数 round 使用带有头文件 cmath 的库中预定义的函数 floor。函数 floor 返回其参数下方的整数。例如，floor(2.1) 和 floor(2.9) 都返回 2。为了看出 round 工作正确，让我们看一些示例。考虑 round(2.4)。返回的值是

```cpp
floor(2.4 + 0.5)
```

即 floor(2.9)，结果为 2.0。事实上，对于任何大于或等于 2.0 且严格小于 2.5 的数，该数加 0.5 将小于 3.0，因此对该数加 0.5 后应用 floor 将返回 2.0。因此，round 应用于任何大于或等于 2.0 且严格小于 2.5 的数都将返回 2。（由于 round 的函数声明指定返回值类型为 int，计算出的 2.0 值将使用 static_cast<int> 类型转换为没有小数点的整数值 2。）

现在考虑大于或等于 2.5 的数，例如 2.6。调用 round(2.6) 返回的值是

```cpp
floor(2.6 + 0.5)
```

