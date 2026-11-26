

您是否要计算圆周长 (y/n)? n

### 分析

函数 `QueryAndCalculate()` 包含多个 return 语句：一个在第 17 行，一个在第 20 行。如果用户按 y 来计算圆周长，程序将使用 return 语句退出。对于所有其他值，它将继续计算圆周长，然后返回。

### 注意

在函数中使用多个 return 语句时需谨慎。从顶部开始并在底部返回的函数，比在中间多个点返回的函数更容易理解和遵循。

在清单 7.6 中，只需将 if 条件更改为测试 'y'（表示 yes），即可避免使用多个 return：

```
if (calcCircum == 'y')
cout << "Circumference: " << 2*Pi*radius << endl;
```

## 使用函数处理不同形式的数据

函数不限制您一次只传递一个值；您可以将一个值数组传递给函数。您可以创建两个同名、返回值相同但参数不同的函数。您可以编写一个函数，使其参数在函数调用中不被创建和销毁；相反，您使用引用，这些引用在函数退出后仍然有效，以便在函数调用中操作更多数据或参数。在本节中，您将学习将数组传递给函数、函数重载以及通过引用将参数传递给函数。

## 重载函数

同名、返回类型相同但参数或参数集不同的函数称为重载函数。重载函数在需要以不同参数集调用特定名称且产生特定类型输出的函数的应用中非常有用。假设您需要编写一个应用程序来计算圆的面积和圆柱的面积。计算圆面积的函数需要一个参数：半径。计算圆柱面积的另一个函数除了圆柱的半径外，还需要圆柱的高度。两个函数都需要返回相同类型的数据，即面积。C++ 允许您定义两个重载函数，都名为 Area，都返回 double，但一个只接受半径作为输入，另一个接受高度和半径作为输入参数。请参见清单 7.7。

### 输入

### 清单 7.7 使用重载函数计算圆或圆柱的面积

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: const double Pi = 3.14159265;
4: double Area(double radius); // for circle
5: double Area(double radius, double height); // for cylinder
6:
7: int main()
8: {
9:     cout << "Enter z for Cylinder, c for Circle: ";
10:     char userSelection = 'z';
11:     cin >> userSelection;
12:
13:     cout << "Enter radius: ";
14:     double radius = 0;
15:     cin >> radius;
16:
17:     if (userSelection == 'z')
18:     {
19:         cout << "Enter height: ";
20:         double height = 0;
21:         cin >> height;
22:
23:         // Invoke overloaded variant of Area for cylinder
24:         cout << "Area of cylinder is: " << Area (radius, height) << endl;
25:     }
26:     else
27:         cout << "Area of cylinder is: " << Area (radius) << endl;
28:     return 0;
29: }
30: // for circle
31: double Area(double radius)
32: {
33:     return Pi * radius * radius;
34: }
35: // overloaded for cylinder
36: double Area(double radius, double height)
41: {
42:// reuse the area of circle
43: return 2 * Area (radius) + 2 * Pi * radius * height;
44: }
```

### 输出

第一次运行：

Enter z for Cylinder, c for Circle: z
Enter radius: 2
Enter height: 5
Area of cylinder is: 87.9646

下一次运行：

Enter z for Cylinder, c for Circle: c
Enter radius: 1
Area of cylinder is: 3.14159

### 分析

第 5 行和第 6 行声明了 Area() 重载形式的原型：第一个重载变体接受单个参数：圆的半径。下一个接受两个参数：圆柱的半径和高度。该函数被称为重载，因为存在两个同名的原型 Area()，返回类型相同（double），但参数集不同。重载函数的定义在第 34 行至第 44 行，其中两个函数分别根据半径确定圆的面积，以及根据半径和高度确定圆柱的面积。有趣的是，由于圆柱的面积由其包含的两个圆的面积（一个在顶部，另一个在底部）加上侧面积组成，因此圆柱的重载版本可以复用圆的 Area()，如第 43 行所示。

## 将值数组传递给函数

显示整数的函数可以表示如下：

```
void DisplayInteger(int Number);
```

可以显示整数数组的函数使用略有不同的格式：

```
void DisplayIntegers(int[] numbers, int Length);
```

第一个参数告诉函数输入的数据是一个数组，第二个参数提供数组的长度，这样您可以使用数组而不会越过其边界。请参见清单 7.8。

### 输入

### 清单 7.8 将数组作为参数的函数

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: void DisplayArray(int numbers[], int length)
4: {
5:     for (int index = 0; index < length; ++index)
6:         cout << numbers[index] << " ";
7:
8:     cout << endl;
9: }
10:
11: void DisplayArray(char characters[], int length)
12: {
13:     for (int index = 0; index < length; ++index)
14:         cout << characters[index] << " ";
15:
16:     cout << endl;
17: }
18:
19: int main()
20: {
21:     int myNums[4] = {24, 58, -1, 245};
22:     DisplayArray(myNums, 4);
23:
24:     char myStatement[7] = {'H', 'e', 'l', 'l', 'o', '!', '\0'};
25:     DisplayArray(myStatement, 7);
26:
27:     return 0;
28: }
```

### 输出

24 58 -1 245
H e l l o !

### 分析

这里有两个名为 `DisplayArray()` 的重载函数：一个显示整数数组中元素的内容，另一个显示字符数组的内容。在第 22 行和第 25 行，这两个函数分别使用整数数组和字符数组作为输入进行调用。请注意，在第 24 行声明和初始化字符数组时，您有意包含了空字符——作为一种最佳实践和良好习惯——尽管在本应用程序中，该数组未在 cout 语句或类似语句（如 cout << characters）中用作字符串。

## 通过引用传递参数

请再看一下清单 7.1 中根据半径计算圆面积的函数：

```cpp
// Function definitions (implementations)
double Area(double radius)
{
    return Pi * radius * radius;
}
```

在这里，参数 radius 包含一个值，在 main() 中调用函数时该值被复制到其中：

```cpp
// Call function "Area"
cout << "Area is: " << Area(radius) << endl;
```

这意味着 main() 中的变量 radius 不受函数调用的影响，因为 Area() 在 radius 中持有的值的副本上工作。存在某些情况，您可能需要函数对变量进行操作，该变量修改的值在函数外部也可用，例如在调用函数中。在这种情况下，您声明一个按引用获取参数的参数。Area() 的一种形式，它计算并将面积作为按引用的参数返回，如下所示：

```cpp
// output parameter 'result' by reference
void Area(double radius, double& result)
{
    result = Pi * radius * radius;
}
```

请注意，这种形式的 Area() 接受两个参数。不要错过第二个参数 result 旁边的 & 符号。此符号向编译器指示第二个参数不应复制到函数中；相反，它是所传递变量的引用。返回类型已更改为 void，因为该函数不再将计算的面积作为返回值提供；相反，它将面积作为按引用的输出参数提供。通过引用返回值在清单 7.9 中得到演示，该清单计算圆的面积。

### 输入

### 清单 7.9 将圆的面积作为引用参数而非返回值获取

```cpp
0: #include <iostream>
1: using namespace std;
2:

