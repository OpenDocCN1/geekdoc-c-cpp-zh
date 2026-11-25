

### 4.5.3 错误报告

让我们考虑一个略有不同的问题：一旦你检查了一组参数并发现了一个错误，你应该怎么做？有时你可以返回一个“错误值”。例如：

```
char ask_user(string question)
// ask user for a yes-or-no answer;
// return 'b' to indicate a bad answer (i.e., not yes or no)
{
    cout << question << "? (yes or no)";
    string answer;
    cin >> answer;
    if (answer=="y" || answer=="yes")
        return 'y';
    if (answer=="n" || answer=="no")
        return 'n';
    return 'b'; // 'b' for "bad answer"
}
```

```
int area(int length, int width)
// calculate area of a rectangle;
// return -1 to indicate a bad argument
{
    if (length<=0 || width<=0)
        return -1;
    return length*width;
}
```

这样一来，我们可以让被调用函数进行详细检查，同时让每个调用者按需处理错误。这种方法看起来似乎可行，但它有几个问题，使得在许多情况下无法使用：

- 现在被调用函数和所有调用者都必须进行测试。调用者只需做一个简单的测试，但仍然必须编写该测试，并决定如果测试失败该怎么办。
- 调用者可能忘记测试。这可能导致程序后续出现不可预测的行为。
- 许多函数没有“额外”的返回值可用于指示错误。例如，一个从输入读取整数的函数（如 cin 的 operator>>）显然可以返回任何 int 值，因此没有 int 值可用于指示失败。

上面的第二种情况——调用者忘记测试——很容易导致意外。例如：

```
int f(int x, int y, int z)
{
    int area1 = area(x,y);
    if (area1<0)
        error("non-positive area");
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = double(area1)/area3;
    // ...
}
```

你看到错误了吗？这种错误很难找到，因为没有明显的“错误代码”可供检查：错误在于缺少测试。

> 试试这个
> 用各种值测试这个程序。打印出 area1、area2、area3 和 ratio 的值。插入更多测试，直到捕获所有错误。你怎么知道你捕获了所有错误？这不是一个陷阱问题。在这个特定示例中，你可以给出一个有效的论证来证明已捕获所有错误。

还有另一种解决该问题的方法：使用异常。

## 4.6 异常

像大多数现代编程语言一样，C++ 提供了一种帮助处理错误的机制：异常。其基本思想是将错误的检测（应在被调用函数中完成）与错误的处理（应在调用函数中完成）分开，同时确保检测到的错误不能被忽略；也就是说，异常提供了一种机制，使我们能够结合迄今所探讨的各种错误处理方法的优点。没有什么能让错误处理变得容易，但异常使其更容易。

基本思想是，如果一个函数发现了它无法处理的错误，并且不能指望其直接调用者来处理，它就不会正常返回；相反，它会抛出一个指示出了什么问题的异常。任何直接或间接的调用者都可以捕获异常，也就是说，指定如果被调用代码使用了 throw 时该怎么做。一个函数通过使用 try-block（如下一小节所述）来表达对异常的兴趣，并在 try-block 的 catch 部分中列出它想要处理的异常类型。如果没有调用者捕获异常，程序将终止。

我们将在稍后（§18.3、§18.4、§18.5）再次讨论异常，以了解如何以更高级的方式使用它们。目前，只需使用它们来报告无法在本地处理的错误。也就是说，对被视为“异常”的错误使用异常。这并不意味着函数无法处理的每个问题。例如，当我们尝试打开一个文件时，文件不可用或无法以我们请求的方式使用并不算异常。因此，尝试打开文件的函数必须准备好处理此类错误；参见 §9.3。

### 4.6.1 错误的参数

下面是使用异常的 area() 版本：

```cpp
class Bad_area { }; // a type specifically for reporting errors from area()

int area(int length, int width)
// calculate area of a rectangle;
// throw a Bad_area exception in case of a bad argument
{
    if (length<=0 || width<=0)
        throw Bad_area{};
    return length*width;
}
```

也就是说，如果参数没问题，我们像往常一样返回面积；如果有问题，我们使用 throw 退出 area()，希望某个 catch 能提供适当的响应。Bad_area 是我们定义的一种新类型，其唯一目的是从 area() 中抛出某个唯一的东西，以便某个 catch 能将其识别为 area() 抛出的那种异常。用户定义的类型（类和枚举）将在第 9 章讨论。符号 Bad_area{} 的意思是“创建一个类型为 Bad_area 的对象，使用默认值”，因此 throw Bad_area{} 的意思是“创建一个类型为 Bad_area 的对象并抛出它。”

```cpp
void test(int x, int y, int z)
{
    int area1 = area(x,y);
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = area1/area3;
}

int main()
{
    try {
        test(-1,2,4);
    }
    catch (Bad_area) {
        cout << "Oops! bad arguments to area()\n";
    }
}
```

首先要注意的是，这处理了所有对 area() 的调用，包括 main() 中的调用以及通过 framed_area() 的两次调用。其次，要注意的是错误的处理与错误的检测被清晰地分开了：main() 不知道哪个函数执行了 throw Bad_area()，而 area() 也不知道哪个函数（如果有的话）关心捕获它抛出的 Bad_area 异常。这种分离在使用许多库编写的大型程序中尤其重要。在这样的程序中，没有人可以“通过在需要的地方放置一些代码来处理错误”，因为没有人愿意同时修改应用程序和所有库中的代码。

### 4.6.2 超出范围的错误

大多数现实世界的代码都处理数据集合；也就是说，它使用各种表格、列表等数据元素来完成工作。在 C++ 的语境下，我们通常将“数据集合”称为容器。最常见且最有用的标准库容器是我们在 §3.6 中介绍的 vector。vector 保存若干元素，我们可以通过调用 vector 的 size() 成员函数来确定该数量。一般表示法 [low:high) 表示从 low 到 high–1 的索引，即包括 low 但不包括 high。

![](img/6af7720f6819df1efc73b9c641320024_107_0.png)

如果我们尝试使用一个索引（下标）不在有效范围 [0:v.size()) 内的元素会怎样？在回答这个问题之前，我们应该提出另一个问题：

你为什么要这么做？

毕竟，你知道 v 的下标应该在范围 [0,v.size()) 内，所以只要确保总是如此就行！碰巧的是，说起来容易，做起来有时却很难。考虑这段看似合理的代码：

```cpp
vector<int> v;
for (int i; cin>>i;)        // i a vector of ints
    v.push_back(i);         // get values
for (int i = 0; i<v.size(); ++i)    // print values
    cout << "v[" << i << "] == " << v[i] << "\n";
```

你看到错误了吗？请在继续阅读前先试着找出来。这并不是一种罕见的错误。我们自己也犯过这样的错误——尤其是深夜疲惫的时候。当你疲惫或匆忙时，错误总是更常见。我们使用 0 和 size() 来尝试确保在执行 v[i] 时 i 始终在范围内。

![](img/6af7720f6819df1efc73b9c641320024_108_0.png)

不幸的是，我们犯了一个错误。看那个 for 循环：终止条件是 i<=v.size()，而不是正确的 i<v.size()。这有不幸的后果：如果我们读入五个整数，我们会尝试写出六个。我们尝试读取 v[5]，这超出了 vector 的末尾一个位置。这种错误非常常见且“著名”，以至于有几个名称：它是离一错误的一个例子，是范围错误，因为索引（下标）不在 vector 要求的范围内，也是边界错误，因为索引不在 vector 的限制（边界）之内。

为什么我们没有使用范围 for 语句来表达那个循环？使用范围 for 时，我们不会搞错循环的结束。然而，对于这个循环，我们不仅想要每个元素的值，还想要索引（下标）。范围 for 不会在不付出额外努力的情况下提供这些。

下面是一个更简单的版本，它产生与循环相同的范围错误：

```cpp
vector<int> v(5);
int x = v[5];
```

然而，我们怀疑你是否会认为这很现实且值得认真关注。

那么，当我们犯这种范围错误时，实际会发生什么呢？vector 的下标操作知道 vector 的大小，因此可以进行检查（我们使用的 vector 确实如此；参见 §3.6 和 §18.3）。如果该检查失败，下标操作会抛出类型为 out_of_range 的异常。因此，如果上面的离一错误代码是一个捕获异常的程序的一部分，我们至少会得到一个不错的错误消息：

```cpp
int main()
{
try {
    vector<int> v;        // a vector of ints
    for (int x; cin>>x; )
        v.push_back(x);   // set values
    for (int i = 0; i<=v.size(); ++i) // print values
        cout << "v[" << i << "] == " << v[i] << "\n";
}
```

