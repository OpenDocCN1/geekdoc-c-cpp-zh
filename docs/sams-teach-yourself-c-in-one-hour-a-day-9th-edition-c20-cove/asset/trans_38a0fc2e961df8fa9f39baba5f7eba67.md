

```cpp
14:         return((element % Divisor) == 0);
15:     }
16: };
```

### 输出

这段代码片段不产生任何输出

### 分析

在此示例中，`operator()` 返回 `bool` 并可用作一元谓词。该结构具有构造函数，并在第 8 行用除数进行初始化。存储在对象中的此值随后用于确定发送进行比较的元素是否能被它整除，如 `operator()` 的实现所示，使用数学运算模运算（`%`），该运算在第 14 行返回除法运算的余数。谓词将该余数与零进行比较，以确定该数字是否为倍数。

清单 21.4 使用清单 21.3 中的谓词来确定集合中的数字是否为用户输入的除数的倍数。

### 输入

### 清单 21.4 使用一元谓词 IsMultiple 与 std::find_if() 在向量中查找是用户提供的除数的倍数的元素

```cpp
0: #include <algorithm>
1: #include <vector>
2: #include <iostream>
3: using namespace std;
4: // insert code from Listing 21.3 here
5:
6: int main()
7: {
8:     vector<int> numsInVec{ 25, 26, 27, 28, 29, 30, 31 };
9:     cout << "The vector contains: 25, 26, 27, 28, 29, 30, 31" << endl;
10:
11:     cout << "Enter divisor (> 0): ";
12:     int divisor = 2;
13:     cin >> divisor;
14:
15:     // Find the first element that is a multiple of divisor
16:     auto element = find_if(numsInVec.begin(),
17:                            numsInVec.end(),
18:                            IsMultiple<int>(divisor));
19:
20:     if (element != numsInVec.end())
21:     {
22: cout << "First element in vector divisible by " << divisor;
23: cout << ": " << *element << endl;
24: }
25:
26: return 0;
27: }
```

### 输出

向量包含：25, 26, 27, 28, 29, 30, 31
输入除数 (> 0)：4
向量中能被 4 整除的第一个元素：28

### 分析

此示例从一个示例容器开始，该容器是整数向量。一元谓词在 find_if() 中使用，如第 16 行所示。函数对象 isMultiple() 初始化为用户提供的除数值，并存储在变量 Divisor 中。find_if() 通过在指定范围内的每个元素上调用一元谓词 isMultiple::operator()() 来工作。当 operator() 对某个元素返回 true 时（当该元素被 4 除且不产生余数时发生这种情况），find_if() 返回指向该元素的迭代器。find_if() 操作的结果与方法 end() 返回的容器末尾进行比较，以验证是否找到了元素，如第 20 行所示，然后使用迭代器显示该值，如第 23 行所示。

### 提示

要了解使用 Lambda 表达式如何使清单 21.4 中所示的程序更加紧凑，请查看第 22 课中的清单 22.3。

一元谓词在许多 STL 算法中都有应用，例如 std::partition()，它可以使用谓词对范围进行分区，以及 stable_partition()，它做同样的事情，同时保持分区元素的相对顺序；查找函数，例如 std::find_if()，以及有助于擦除元素的函数，例如 std::remove_if()，它擦除范围中满足谓词的元素。

## 二元函数

类型为 f(x, y) 的函数在根据所提供的输入返回值时特别有用。此类二元函数可用于涉及两个操作符的各种算术活动，例如加法、乘法、减法和其他操作。返回输入参数乘积的示例二元函数可以编写如下：

```cpp
template <typename elementType>
class Multiply
{
public:
    elementType operator()(const elementType& elem1,
                           const elementType& elem2)
    {
        return (elem1 * elem2);
    }
};
```

值得关注的实现再次是 `operator()`，它接受两个参数，将它们相乘，并返回结果。此类二元函数用于 `std::transform()` 等算法，您可以在其中使用 `operator()` 来乘以两个容器的内容。清单 2.15 演示了在 `std::transform()` 中使用二元函数。

### 输入

### 清单 2.15 使用二元函数乘以两个范围

```cpp
0: #include <vector>
1: #include <iostream>
2: #include <algorithm>
3:
4: template <typename elementType>
5: class Multiply
6: {
7:   public:
8:     elementType operator()(const elementType& elem1,
9:                            const elementType& elem2)
10:   {
11:     return (elem1 * elem2);
12:   }
13: };
14:
15: int main()
16: {
17:   using namespace std;
18:
19:   vector<int> multiplicands{ 0, 1, 2, 3, 4 };
20:   vector<int> multipliers{ 100, 101, 102, 103, 104 };
21:
22:   // A third container that holds the result of multiplication
23:   vector<int> vecResult;
24:
25:   // Make space for the result of the multiplication
26:   vecResult.resize(multipliers.size());
27:   transform(multiplicands.begin(), // range of multiplicands
multiplicands.end(), // end of range
multipliers.begin(), // multiplier values
vecResult.begin(), // holds result
Multiply<int>()); // multiplies

cout << "The contents of the first vector are: " << endl;
for(size_t index = 0; index < multiplicands.size(); ++index)
cout << multiplicands[index] << ' ';
cout << endl;

cout << "The contents of the second vector are: " << endl;
for(size_t index = 0; index < multipliers.size(); ++index)
cout << multipliers[index] << ' ';
cout << endl;

cout << "The result of the multiplication is: " << endl;
for(size_t index = 0; index < vecResult.size(); ++index)
cout << vecResult[index] << ' ';

return 0;
}
```

### 输出

第一个向量的内容为：
0 1 2 3 4
第二个向量的内容为：
100 101 102 103 104
乘法结果为：
0 101 204 309 416

### 分析

第 4 至 13 行包含类 Multiply。此示例使用算法 std::transform() 来乘以两个范围的内容，并将结果存储在第三个范围中。在此示例中，相关范围存储在 std::vector 中，分别为 multiplicands、multipliers 和 vecResult。您在第 27 至 31 行使用 std::transform() 将 multiplicands 中的每个元素与 multipliers 中的相应元素相乘，并将乘法结果存储在 vecResult 中。乘法本身由二元函数 Multiply::operator() 完成，该函数为构成源范围和目标范围的向量中的每个元素调用。operator() 的返回值存储在 vecResult 中。

此示例演示了二元函数在对 STL 容器中的元素执行算术操作方面的应用。下一个示例也使用 std::transform()，但它使用此算法使用函数 tolower() 将字符串转换为小写。

## 二元谓词

接受两个参数并返回 `bool` 的函数是二元谓词。此类函数在 `std::sort()` 等 STL 函数中有应用。清单 21.6 演示了使用二元谓词，该谓词在将两个字符串都转换为小写后对它们进行比较。例如，此类谓词可用于对包含 `string` 类型元素的向量执行不区分大小写的排序。

### 输入

### 清单 21.6 使用二元谓词进行不区分大小写的字符串排序

```cpp
0: #include <algorithm>
1: #include <string>
2: using namespace std;
3:
4: class CompareStringNoCase
5: {
6: public:
7:   bool operator()(const string& str1, const string& str2) const
8:   {
9:     string str1LowerCase;
10:
11:     // Assign space
12:     str1LowerCase.resize(str1.size());
13:
14:     // Convert every character to the lower case
15:     transform(str1.begin(), str1.end(), str1LowerCase.begin(),
16:               ::tolower);
17:
18:     string str2LowerCase;
19:     str2LowerCase.resize(str2.size());
20:     transform(str2.begin(), str2.end(), str2LowerCase.begin(),
21:               ::tolower);
22:
23:     return (str1LowerCase < str2LowerCase);
24:   }
25: };
```

### 输出

这段代码片段不产生任何输出

### 分析

在 `operator()` 中实现的二元谓词首先通过使用算法 `std::transform()` 将输入字符串转换为小写，如第 15 行和第 20 行所示，之前

