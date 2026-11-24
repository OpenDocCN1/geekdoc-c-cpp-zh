

也就是说，第一个元素的索引为 0，第二个元素的索引为 1，依此类推。我们通过用元素的索引下标向量的名称来引用一个元素，因此这里 v[0] 的值为 5，v[1] 的值为 7，依此类推。向量的索引总是从 0 开始并每次增加 1。这应该很熟悉：标准库向量只是 C++ 标准库对一个古老而众所周知的想法的版本。我绘制向量是为了强调它"知道自己的大小"；也就是说，向量不仅存储其元素，还存储其大小。

我们可以这样创建这样的向量：

```
vector<int> v(6); // vector of 6 ints
v[0] = 5;
v[1] = 7;
v[2] = 9;
v[3] = 4;
v[4] = 6;
v[5] = 8;
```

可以看出，创建向量时需要指定元素类型和初始元素个数。元素类型跟在向量后面的尖括号（<>）中，这里是 <int>，而初始元素个数跟在名称后面的括号中，这里是 (6)。下面是另一个示例：

```
vector<string> philosopher(4); // vector of 4 strings
philosopher[0] = "Kant";
philosopher[1] = "Plato";
philosopher[2] = "Hume";
philosopher[3] = "Kierkegaard";
```

当然，向量只接受其声明的元素类型：

```
philosopher[2] = 99; // error: trying to assign an int to a string
v[2] = "Hume"; // error: trying to assign a string to an int
```

当我们定义给定大小的向量时，其元素会根据元素类型被赋予默认值。例如：

```
vector<int> v(6); // vector of 6 ints initialized to 0
vector<string> philosopher(4); // vector of 4 strings initialized to ""
```

如果你不喜欢默认值，可以指定另一个值。例如：

```
vector<double> vd(1000, -1.2); // vector of 1000 doubles initialized to -1.2
```

请注意，你不能简单地引用向量中不存在的元素：

```
vd[20000] = 4.7; // run-time error
```

我们将在下一章讨论运行时错误和下标。

### 4.6.1 增大向量

通常，我们从空向量开始，在读取或计算想要存入其中的数据时将其增大到所需大小。这里的关键操作是 push_back()，它向向量添加一个新元素。新元素成为向量的最后一个元素。例如：

```
vector<double> v; // start off empty; that is, v has no elements
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_147_0.png)

```
v.push_back(2.7); // add an element with the value 2.7 at end ("the back") of v // v now has one element and v[0]==2.7
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_147_1.png)

```
v.push_back(5.6); // add an element with the value 5.6 at end of v // v now has two elements and v[1]==5.6
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_147_2.png)

```
v.push_back(7.9); // add an element with the value 7.9 at end of v // v now has three elements and v[2]==7.9
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_147_3.png)

请注意 push_back() 调用的语法。这称为成员函数调用；push_back() 是向量的成员函数，必须使用这种点表示法来调用：

```
member-function-call:
object_name . member-function-name ( argument-list )
```

向量的大小可以通过调用向量的另一个成员函数 size() 来获得。最初，v.size() 为 0，在第三次调用 push_back() 后，v.size() 变为 3。大小使遍历向量的所有元素变得容易。例如：

```
for (int i = 0; i < v.size(); ++i)
    cout << "v[" << i << "]==" << v[i] << '\n';
```

给定上面的 v 定义和 push_back() 调用，这个 for 循环将打印

```
v[0]==2.7
v[1]==5.6
v[2]==7.9
```

如果你以前编程过，你会注意到 **向量** 与 C 及其他语言中的数组类似。但是，你无需预先指定 **向量** 的大小（长度），并且可以添加任意数量的元素。随着学习的深入，你会发现 C++ 标准 **向量** 还有其他有用的属性。

### 4.6.2 数值示例

让我们看一个更现实的示例。通常，我们有一系列值想要读入程序，以便对它们做些什么。“做些什么”可能是绘制值的图表、计算平均值和中位数、找到最大元素、对它们进行排序、将它们与其他数据结合等。我们可能对数据执行的计算范围没有限制，但首先需要将数据放入计算机内存中。下面是将未知（可能是大量）数据读入计算机的基本技术。作为具体示例，我们选择读取表示温度的浮点数：

```
// read some temperatures into a vector
int main()
{
    vector<double> temps;        // temperatures
    double temp;
    while (cin >> temp)            // read
        temps.push_back(temp);   // put into vector
    // ... do something ...
}
```

那么，这里发生了什么？首先，我们声明一个 **向量** 来保存数据，并声明一个变量，用于读取输入中每个数字：

```
vector<double> temps;        // temperatures
double temp;
```

这里提到了我们期望的输入类型。我们读取并存储 double 类型的值。

接下来是实际的读取循环：

```
while (cin >> temp)        // read
    temps.push_back(temp);    // put into vector
```

cin >> temp 读取一个 double，并将该 double 压入向量（放在末尾）。我们之前见过这些单独的操作。这里新的地方在于，我们将输入操作 cin >> temp 用作 while 循环的条件。基本上，如果正确读取了值，cin >> temp 为 true，否则为 false，因此 while 循环会读取我们给它的所有 double，直到我们给它其他内容为止。例如，如果你输入

- 1.2 3.4 5.6 7.8 9.0 |

那么 temps 将得到五个元素 1.2、3.4、5.6、7.8、9.0（按此顺序，例如，temps[0]==1.2）。我们使用字符 "|" 来终止输入——任何不是 double 的内容都可以。在 §10.6 中，我们讨论如何终止输入以及如何处理输入错误。

一旦将数据放入向量，我们就可以轻松地操作它。例如，让我们计算平均温度和中位数：

```
// compute mean and median temperatures
int main()
{
    vector<double> temps;    // temperatures
    double temp;
    while (cin >> temp)    // read
        temps.push_back(temp);    // put into vector

    // compute mean temperature:
    double sum = 0;
    for (int i = 0; i < temps.size(); ++i) sum += temps[i];
    cout << "Average temperature: " << sum / temps.size() << endl;

    // compute median temperature:
    sort(temps.begin(), temps.end());    // sort temps
    cout << "Median temperature: " << temps[temps.size() / 2] << endl;
}
```

注意 += 运算符多么方便。

要计算中位数（即一半值较低、另一半值较高的值），我们需要对元素进行排序。为此，我们使用标准库 sort 算法 sort()：

```
// compute median temperature:
sort(temps.begin(), temps.end()); // sort "from the beginning to the end"
cout << "Median temperature: " << temps[temps.size() / 2] << endl;
```

标准库 sort() 接受两个参数：要排序的元素序列的开头和结尾。我们将在稍后（第 20 章）详细解释标准库算法，但幸运的是，向量 "知道"其开头和结尾在哪里，因此我们不需要担心细节：temps.begin() 和 temps.end() 就足够了。请注意，begin() 和 end() 是向量的成员函数，就像 size() 一样，因此我们对向量使用点运算符来调用它们。一旦温度被排序，找到中位数就很容易：我们只需选择中间元素，即索引为 temps.size()/2 的元素。如果你想吹毛求疵（如果你想，那你就开始像程序员一样思考了），你可能会注意到我们找到的值可能不符合我们上面给出的中位数定义。本章末尾的练习 2 旨在解决这个小问题。

### 4.6.3 文本示例

我们介绍温度示例并非因为我们特别关注温度。许多人——例如气象学家、农学家和海洋学家——对温度数据及其基础上的值（如平均值和中位数）非常感兴趣。然而，我们并不感兴趣。从程序员的角度来看，这个示例有趣的地方在于其通用性：向量及其简单操作可以应用于大量场景。可以公平地说，无论你对什么感兴趣，如果需要分析数据，你都会使用向量（或类似的数据结构；参见第 21 章）。作为示例，让我们构建一个简单的字典：

```
// simple dictionary: list of sorted words
int main()
{
    vector<string> words;
    string temp;
    while (cin >> temp) // read whitespace-separated words
        words.push_back(temp); // put into vector
```

