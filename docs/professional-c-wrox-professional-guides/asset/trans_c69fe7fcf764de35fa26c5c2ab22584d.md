

```
map<int, int> m;
for (unsigned int i = 0; i < ITERATIONS; ++i) {
    int rnd = gen();
    // Search map for a key = rnd. If found, add 1 to the value associated
    // with that key. If not found, add the key to the map with value 1.
    ++(m[rnd]);
}
// Write to a CSV file
ofstream of("res.csv");
for (unsigned int i = DIST_START; i <= DIST_END; ++i) {
    of << i << ", ";
    auto res = m.find(i);
    of << (res != m.end() ? res->second : 0) << endl;
}
```

Code snippet from Random\uniform_int_distribution.cpp

生成的数据随后可用于生成图形表示。前面的均匀梅森旋转算法的图表如图 16-1 所示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_620_0.png)

图 16-1

水平轴表示生成随机数的范围。图表清楚地显示，1 到 99 之间的所有数字都被随机选择了大约 10,000 次，且生成的随机数在整个范围内分布均匀。

该示例可以修改为按照正态分布而非均匀分布生成随机数。只需要两处小改动。首先，分布的创建修改如下：

```
normal_distribution<double> dist(50, 10);
```

因为正态分布使用 double 而非整数，你还需要修改 gen() 的调用：

```
int rnd = static_cast<int>(gen());
```

图 16-2 显示了按照正态分布生成的随机数的图形表示。

![](img/54b594caaf7430c479dc1b5dd490a4e6_621_0.png)

图 16-2

图表清楚地显示，生成的大多数随机数将围绕范围的中心。在此示例中，值 50 将被随机选择大约 40,000 次，而像 20 或 80 这样的值将只被随机选择大约 500 次。

## 元组

std::pair 类在第 12 章中介绍，可以存储两个值，每个值都有特定类型。每个值的类型应在编译时已知。以下是一个简短示例：

```
pair<int, string> p1(16, "Hello World");
pair<bool, float> p2(true, 0.1234);
cout << "p1 = (" << p1.first << ", " << p1.second << ")" << endl;
cout << "p2 = (" << p2.first << ", " << p2.second << ")" << endl;
```

输出如下：

```
p1 = (16, Hello World)
p2 = (1, 0.123)
```

C++11 引入了定义在 <tuple> 头文件中的 std::tuple 类。元组是 pair 的推广，允许你存储任意数量的值，每个值都有其特定类型。与 pair 类似，元组具有固定大小和固定值类型，在编译时确定。

可以使用元组构造函数创建元组，指定模板类型并指定实际值。例如，以下代码创建一个元组，其中第一个元素是整数，第二个元素是字符串，最后一个元素是布尔值：

```
typedef tuple<int, string, bool> MyTuple;
MyTuple t1(16, "Test", true);
```

Code snippet from Tuple\Tuple.cpp

std::get<i>() 用于从元组中获取第 i 个元素，其中 i 是基于 0 的索引；也就是说，<0> 是元组的第一个元素，<1> 是元组的第二个元素，以此类推。返回的值将具有元组中该索引的正确类型：

```
cout << "t1 = (" << get<0>(t1) << ", " << get<1>(t1)
<< ", " << get<2>(t1) << ")" << endl;
// Outputs: t1 = (16, Test, 1)
```

Code snippet from Tuple\Tuple.cpp

你可以通过使用来自 <typeinfo> 头文件的 typeid() 来检查 get<i>() 是否返回正确类型。以下代码的输出应表明 get<1>(t1) 返回的值确实是 std::string：

```
cout << "Type of get<1>(t1) = " << typeid(get<1>(t1)).name() << endl;
// Outputs: Type of get<1>(t1) = class std::basic_string<char,
// struct std::char_traits<char>, class std::allocator<char> >
```

Code snippet from Tuple\Tuple.cpp

> typeid() 返回的确切字符串取决于编译器。前面的输出来自 Visual C++ 2010。

元组的大小可以使用 std::tuple_size 模板进行查询。请注意，tuple_size 要求你指定元组的类型（在此例中为 MyTuple），而不是像 t1 这样的实际元组实例：

```
cout << "Tuple Size = " << tuple_size<MyTuple>::value << endl;
// Outputs: Tuple Size = 3
```

Code snippet from Tuple\Tuple.cpp

创建元组的另一种方法是使用 std::make_tuple() 实用函数。此函数只需要实际值，并将在编译时自动推断类型。由于类型自动推断，你不能使用 & 来指定引用。如果你想使用 make_tuple() 生成包含引用或常量引用的元组，则需要分别使用 ref() 或 cref()，如以下示例所示。ref() 和 cref() 辅助函数定义在 <functional> 头文件中。例如，以下 make_tuple() 调用将生成类型为 tuple<int, double, string, const string> 的元组：

```
double d = 3.14;
string str1 = "Test";
auto t2 = make_tuple(16, ref(d), ref(str1), cref(str1));
```

Code snippet from Tuple\Tuple.cpp

要测试 t2 元组中的 double 引用，以下三行代码首先将 double 变量的值写入控制台。然后它使用 get<1>(t2)，这实际上将返回一个引用，因为第二个元组元素使用了 ref()。第二行更改被引用变量的值，最后一行显示通过元组中存储的引用，d 的值确实已更改：

```
cout << "d * 2 = " << d << endl;
get<1>(t2) *= 2;
cout << "d * 2 = " << d << endl;
// Outputs: d = 3.14
//
// Outputs: d = 6.28
```

Code snippet from Tuple\Tuple.cpp

以下代码块演示了类似的内容，但使用字符串。它尝试更改元组第三个元素所引用变量的值，这完全可行，因为使用了 ref()，结果为字符串。然而，尝试更改第四个元素所引用的变量将失败，因为那是一个 const string：

```
cout << "str = " << str1 << endl;
get<2>(t2) = "Hello";
// get<3>(t2) = "Hello"; // ERROR: would be an error because of cref
cout << "str = " << str1 << endl;
// Outputs: str = Test
```

Code snippet from Tuple\Tuple.cpp

元组还可以包含其他容器。以下行创建一个元组，其中第一个元素是字符串，第二个元素是整数向量：

```
tuple<string, vector<int>> t1("Test", {1, 2, 3, 4});
```

标准定义了 std::tie() 实用函数，它生成一个引用元组。以下示例首先创建一个由整数、字符串和布尔值组成的元组。然后它创建三个变量：一个整数、一个字符串和一个布尔值，并将这些变量的值写入控制台。`tie(i, str, b)` 调用将创建一个包含对 `i` 的引用、对 `str` 的引用和对 `b` 的引用的 `tuple`。赋值运算符用于将 `tuple t1` 赋给 `tie()` 的结果。由于 `tie()` 的结果是引用的 `tuple`，赋值实际上更改了三个独立变量中的值，如赋值后输出的值所示：

```
tuple<int, string, bool> t1(16, "Test", true);
int i = 0;
string str;
bool b = false;
cout << "Before: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
tie(i, str, b) = t1;
cout << "After: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_0.png)

Code snippet from Tuple/tuple_tie.cpp

结果如下：

```
Before: i = 0, str = "", b = 0
After: i = 16, str = "Test", b = 1
```

你可以使用 `std::tuple_cat()` 将两个元组连接为一个元组。在以下示例中，`t3` 的类型将是 `tuple<int, string, bool, double, string>`：

```
tuple<int, string, bool> t1(16, "Test", true);
tuple<double, string> t2(3.14, "string 2");
auto t3 = tuple_cat(t1, t2);
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_1.png)

Code snippet from Tuple/tuple_cat.cpp

元组还支持以下比较运算符：`==`、`!=`、`<`、`>`、`<=` 和 `>=`。为了使比较运算符工作，`tuple` 中定义的元素类型也应支持它们。例如：

```
tuple<int, string> t1(123, "def");
tuple<int, string> t2(123, "abc");
if (t1 < t2)
    cout << "t1 < t2" << endl;
else
    cout << "t1 >= t2" << endl;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_624_2.png)

Code snippet from Tuple/tuple_comparison.cpp

输出应如下所示：

```
t1 >= t2
```

不幸的是，遍历元组的值并不简单。你不能编写一个简单的循环并调用类似 `get<i>(mytuple)` 的东西，因为 `i` 的值必须在编译时已知

