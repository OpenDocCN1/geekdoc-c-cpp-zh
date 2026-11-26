

18:     fill_n(numsInVec.begin() + 3, 3, -9);
19:
20:     cout << "Contents of the vector are: " << endl;
21:     for(size_t index = 0; index < numsInVec.size(); ++ index)
22:     {
23:         cout << "Element [" << index << "] = ";
24:         cout << numsInVec[index] << endl;
25:     }
26:
27:     return 0;
28: }
```

### Output

Contents of the vector are:
Element [0] = 9
Element [1] = 9
Element [2] = 9
Element [3] = -9
Element [4] = -9
Element [5] = -9

### Analysis

清单 23.4 使用 fill() 和 fill_n() 函数将容器内容初始化为两组不同的值，如第 12 行和第 18 行所示。注意第 15 行中 resize() 函数的使用。你使用它来为总共六个元素创建空间。随后，三个新元素使用第 18 行中的 fill_n() 填充为值 -9。fill() 算法作用于完整范围，而 fill_n() 也可作用于部分范围。

### Tip

你可能已经注意到，清单 23.1、23.2 和 23.3 中的代码使用迭代器的常量版本；也就是说，cbegin() 和 cend() 用于定义容器中访问元素的边界。然而，清单 23.4 通过使用 begin() 和 end() 偏离了这一做法。这仅仅是因为算法 fill() 的目的是修改容器中的元素，而使用不允许更改其指向元素的常量迭代器无法实现这一点。

使用常量迭代器是一种良好实践，但当你需要修改其指向的元素时，可以偏离这一做法。

## 使用 std::generate() 将元素初始化为运行时生成的值

正如 fill() 和 fill_n() 函数用特定值填充集合一样，STL 算法（例如 generate() 和 generate_n()）用于使用一元函数返回的值来初始化集合。

你可以使用 generate() 使用生成器函数的返回值来填充一个范围：

```
generate(numsInVec.begin(), numsInVec.end(), // range
    rand); // generator function returns random values
```

generate_n() 与 generate() 类似，区别在于你提供要赋值的元素数量，而不是范围的结束边界：

```
generate_n(numsInList.begin(), 5, rand);
```

因此，你可以使用这两个算法将容器内容初始化为文件内容（例如）或随机值，如清单 23.5 所示。

### Input

### 清单 23.5 使用 generate() 和 generate_n() 将集合初始化为随机值

```
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: #include <ctime>
5:
6: int main()
7: {
8:     using namespace std;
9:     srand(static_cast<int>(time(NULL))); // seed random generator
10:
11:     vector<int> numsInVec(5);
12:     generate(numsInVec.begin(), numsInVec.end(), // range
13:         rand); // generator function
14:
15:     cout << "Elements in the vector are: ";
16:     for(size_t index = 0; index < numsInVec.size(); ++ index)
17:         cout << numsInVec[index] << " ";
18:     cout << endl;
19:
20:     list<int> numsInList(5);
21:     generate_n(numsInList.begin(), 3, rand);
22:
23: cout << "Elements in the list are: ";
24: for(auto element = numsInList.begin();
25:     element != numsInList.end();
26:     ++ element)
27:     cout << *element << ' ';
28:
29: return 0;
30: }
```

### Output

Elements in the vector are: 41 18467 6334 26500 19169
Elements in the list are: 15724 11478 29358 0 0

### Analysis

第 9 行中使用以当前时间作为种子的随机数生成器意味着应用程序每次运行的输出可能都不同。清单 23.5 在第 12 行使用 generate() 来填充向量中的所有元素，并在第 21 行使用 generate_n() 来用生成器函数 rand() 提供的随机值填充列表中的前三个元素。请注意，generate() 函数接受一个范围作为输入，然后对范围中的每个元素调用指定的函数对象 rand()。相比之下，generate_n() 仅接受起始位置。然后它调用指定的函数对象 rand()，调用次数由 count 参数指定，以覆盖那么多元素的内容。容器中超出指定偏移量的元素保持不变。

## 使用 for_each() 处理范围中的元素

for_each() 算法将指定的一元函数对象应用于所提供范围中的每个元素。for_each() 的用法是

```
fnObjType retValue = for_each(start_of_range,
end_of_range,
unaryFunctionObject);
```

这个一元函数对象也可以是接受一个参数的 Lambda 表达式。

返回值表示 for_each() 返回用于处理所提供范围中每个元素的函数对象（或仿函数）。此规范的含义是，使用结构体或类作为函数对象有助于存储状态信息，你可以在 for_each() 完成后查询这些信息。清单 23.6 演示了这一点，它使用函数对象来显示范围中的元素，并使用它来计算显示的元素数量。

### Input

### 清单 23.6 使用 for_each() 显示序列内容

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <string>
4: using namespace std;
5:
6: template <typename elementType>
7: struct DisplayElementKeepcount
8: {
9:   int count;
10:   DisplayElementKeepcount() : count(0) {}
11:
12:   void operator()(const elementType& element)
13:   {
14:     ++ count;
15:     cout << element << ' ';
16:   }
17: };
18:
19: int main()
20: {
21:   vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
22:
23:   cout << "Elements in vector are: " << endl;
24:   DisplayElementKeepcount<int> functor =
25:     for_each(numsInVec.cbegin(), // Start of range
26:              numsInVec.cend(),   // End of range
27:              DisplayElementKeepcount<int>()); // functor
28:   cout << endl;
29:
30:   // Use the state stored in the return value of for_each!
31:   cout << "" << functor.count << " elements displayed" << endl;
32:
33:   string str("for_each and strings!");
34:   cout << "Sample string: " << str << endl;
35:
36:   cout << "Characters displayed using lambda: " << endl;
37:   int numElements = 0;
38:   for_each(str.cbegin(),
39:            str.cend(),
40:            [&numElements](auto c) { cout << c << ' '; ++numElements; }
41:   );
42:   cout << endl;
43:   cout << "" << numElements << " characters displayed" << endl;
44:
45: return 0;
46: }
```

### Output

Elements in vector are:
2017 0 -1 42 10101 25
6 elements displayed
Sample string: for_each and strings!
Characters displayed using lambda:
for__each__and__strings!
21 characters displayed

### Analysis

本示例演示了在第 25 行和第 38 行调用 `for_each()` 的实用性，以及由 `for_each()` 返回的函数对象仿函数，它被编程为在成员变量 `count` 中保存其被调用的次数。

代码包含两个示例范围：一个包含在整数向量 `numsInVec` 中，另一个是 `std::string` 对象 `str`。第一次调用 `for_each()` 使用 `DisplayElementKeepCount` 作为一元谓词，第二次使用 Lambda 表达式。`for_each()` 对所提供范围中的每个元素调用 `operator()`，后者在屏幕上打印元素并递增内部计数器。当 `for_each()` 完成时，会返回函数对象，成员 `count` 决定该对象被使用的次数。在算法返回的对象中存储信息（或状态）的功能在实际编程场景中可能很有用。第 38 行中的 `for_each()` 对 `std::string` 做的事情与第 25 行中的前一个对应项完全相同，只是使用 Lambda 表达式而不是函数对象。请注意，第 38 行中用于类型 `char` 的 Lambda 等价物足够通用，你可以按当前形式在第 25 行中用于类型 `int`（对周围代码进行小幅修改）。

## 使用 std::transform() 对范围执行转换

`std::for_each()` 和 `std::transform()` 相似之处在于它们都会为源范围中的每个元素调用一个函数对象。然而，`std::transform()` 有两个版本。第一个版本接受一元函数，常用于使用 `toupper()` 或 `tolower()` 函数将字符串转换为大写或小写：

```
string str("THIS is A TEST string!");
transform(str.begin(), // start source range
str.end(), // end source range
strLowerCaseCopy.begin(), // start destination range
::tolower); // unary function
```

第二个版本接受二元函数，允许 `transform()` 处理从两个不同范围中取出的一对元素：

