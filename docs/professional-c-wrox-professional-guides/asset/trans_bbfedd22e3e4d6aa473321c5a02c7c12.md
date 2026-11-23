

- ws. 一个方便的操纵符，只需跳过流中当前位置的当前一系列空白字符。
- get_money. 从流中读取金额。
- get_time. 从流中读取格式化的时间。

输入具有区域感知能力。例如，请看以下代码，它为 cin 启用了系统区域设置。区域设置在第 14 章中讨论：

```cpp
cin.imbue(locale(""));
int i;
cin >> i;
```

如果系统区域设置为美国英语，您可以输入 1,000，它将被解析为 1000。另一方面，如果系统区域设置为荷兰语（比利时），则应输入 1.000 才能得到 1000 的值。

## 使用对象进行输入和输出

您可以使用 << 运算符输出 C++ 字符串，即使它不是基本类型。在 C++ 中，对象能够规定其输出和输入方式。这是通过重载 << 和 >> 运算符来理解新类型或类来实现的。

为什么要重载这些运算符？如果您熟悉 C 语言中的 printf() 函数，就会知道它在这方面不够灵活。printf() 了解几种数据类型，但实际上没有办法为它提供额外的知识。例如，请考虑以下简单的类：

![](img/54b594caaf7430c479dc1b5dd490a4e6_590_0.png)

```cpp
class Muffin
{
    public:
    string getDescription() const;
    void setDescription(const string& inDesc);
    int getSize() const;
    void setSize(int inSize);
    bool getHasChocolateChips() const;
    void setHasChocolateChips(bool inChips);

    protected:
    string mDesc;
    int mSize;
    bool mHasChocolateChips;
};
string Muffin::getDescription() const { return mDesc; }
void Muffin::setDescription(const string& inDesc) { mDesc = inDesc; }
int Muffin::getSize() const { return mSize; }
void Muffin::setSize(int inSize) { mSize = inSize; }
bool Muffin::getHasChocolateChips() const { return mHasChocolateChips; }
void Muffin::setHasChocolateChips(bool inChips) { mHasChocolateChips = inChips; }
```

若要使用 printf() 输出 Muffin 类的对象，最好能将其作为参数指定，或许可以使用 %m 作为占位符：

```cpp
printf("Muffin output: %m\n", myMuffin); // BUG! printf doesn't understand Muffin.
```

不幸的是，printf() 函数对 Muffin 类型一无所知，无法输出 Muffin 类型的对象。更糟糕的是，由于 printf() 函数的声明方式，这会导致运行时错误，而不是编译时错误（尽管好的编译器会给出警告）。

使用 printf() 所能做的最好办法是向 Muffin 类添加一个新的 output() 方法：

```cpp
class Muffin
{
    public:
    string getDescription() const;
    void setDescription(const string& inDesc);
    int getSize() const;
    void setSize(int inSize);
    bool getHasChocolateChips() const;
    void setHasChocolateChips(bool inChips);
    output();
private:
    string mDesc;
    int mSize;
    bool mHasChocolateChips;
};

// Other method implementations omitted for brevity
void Muffin::output()
{
    printf("%s, Size is %d, %s\n", getDescription().c_str(), getSize(),
           (getHasChocolateChips() ? "has chips" : "no chips"));
}
```

代码片段来自 Muffin/Muffin.cpp

然而，使用这种机制很麻烦。若要在另一行文本中间输出一个 Muffin，您需要将该行拆分为两次调用，中间插入一次对 Muffin::output() 的调用，如下所示：

```cpp
printf("The muffin is ");
myMuffin.output();
printf(" -- yummy!\n");
```

重载 << 运算符可以让您像输出字符串一样输出 Muffin —— 只需将其作为参数传递给 << 即可。第 18 章介绍了重载 << 和 >> 运算符的详细信息。

## 字符串流

字符串流提供了一种将流语义与字符串结合使用的方法。这样，您就可以拥有一个表示文本数据的内存流。例如，在 GUI 应用程序中，您可能希望使用流来构建文本数据，但不想将文本输出到控制台或文件，而是希望将结果显示在消息框或编辑控件等 GUI 元素中。另一个示例是，您可能希望将字符串流传递给不同的函数，同时保留当前读取位置，以便每个函数都可以处理字符串的下一部分。字符串流对于解析文本也很有用，因为流具有内置的标记化功能。

ostringstream 类用于将数据写入字符串，而 istringstream 类用于从字符串读取数据。它们都定义在 <sstream> 头文件中。由于 ostringstream 和 istringstream 继承了与 ostream 和 istream 相同的行为，使用它们时非常相似。

以下程序会向用户请求单词，并将它们以制表符分隔的形式输出到一个 ostringstream 中。在程序结束时，整个流将使用 str() 方法转换为字符串对象，并写入控制台。输入标记可以通过输入标记“done”或使用 Control+D（Unix）或 Control+Z（Windows）关闭输入流来结束：

![](img/54b594caaf7430c479dc1b5dd490a4e6_592_0.png)

```cpp
cout << "Enter tokens. Control+D (Unix) or Control+Z (Windows) to end: " << endl;
ostringstream outStream;
while (cin)
{
    cout << "Next Token: ";
    cin >> nextToken;
    if (nextToken == "done")
        break;
    outStream << nextToken << "\t";
}
cout << "The end result is: " << outStream.str();
```

代码片段来自 StringStream.cpp

从字符串流读取数据同样很熟悉。以下函数从字符串输入流创建并填充一个 Muffin 对象（参见前面的示例）。流数据采用固定格式，以便函数可以轻松地将其值转换为对 Muffin setter 的调用：

![](img/54b594caaf7430c479dc1b5dd490a4e6_592_1.png)

```cpp
Muffin createMuffin(istringstream& inStream)
{
    Muffin muffin;
    // Assume data is properly formatted:
    // Description size chips
    // string description;
    int size;
    bool hasChips;
    // Read all three values. Note that chips is represented
    // by the strings "true" and "false"
    inStream >> description >> size >> boolalpha >> hasChips;
    muffin.setSize(size);
    muffin.setDescription(description);
    muffin.setHasChocolateChips(hasChips);
    return muffin;
}
```

代码片段来自 Muffin\Muffin.cpp

## 文件流

文件非常适合流抽象，因为读写文件始终涉及数据之外的位置。在 C++ 中，ofstream 和 ifstream 类为文件提供输出和输入功能。它们定义在 <fstream> 头文件中。

在处理文件系统时，检测和处理错误情况尤其重要。您正在处理的文件可能位于刚刚离线的网络文件存储上，或者您可能正在尝试写入位于已满磁盘上的文件。也许您正在尝试打开当前用户没有权限访问的文件。可以使用前面描述的标准错误处理机制来检测错误条件。

输出文件流与其他输出流之间的唯一主要区别在于，文件流构造函数可以接受文件名和要以何种模式打开它。默认模式是写入，ios_base::out，它从文件开头开始写入，覆盖任何现有数据。您也可以通过将常量 ios_base::app 作为第二个参数指定给文件流构造函数，以追加模式打开输出文件流。下表列出了可用的不同常量：

| 常量 | 描述 |
| :--- | :--- |
| ios_base::app | 每次写入操作前打开并移至末尾。 |
| ios_base::ate | 打开后立即移至末尾。 |
| ios_base::binary | 以二进制模式（而非文本模式）执行输入和输出。 |
| ios_base::in | 以输入模式打开。 |
| ios_base::out | 以输出模式打开。 |
| ios_base::trunc | 打开并截断任何现有数据。 |

以下程序打开文件 test 并输出程序的参数。ifstream 和 ofstream 析构函数会自动关闭底层文件，因此无需显式调用 close()：

