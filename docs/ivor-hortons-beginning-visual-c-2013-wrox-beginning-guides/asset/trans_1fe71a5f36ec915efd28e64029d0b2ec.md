

```cpp
std::istream_iterator<std::string> stream_end;    // End stream iterator
while (stream_begin != stream_end)    // Iterate over words in the stream
    words[*stream_begin++]++;    // Increment and store a word count
// Output the words and their counts
std::cout << "Here are the word counts for the text you entered: " << std::endl;
const int wordsPerLine {4};
int wordCount {};
std::cout << std::setiosflags(std::ios::left);    // Output left-justified
for (const auto& word : words)
{
    std::cout << std::setw(15) << word.first << " " << std::setw(5) << word.second;
    if (++wordCount % wordsPerLine == 0) std::cout << std::endl;
}
std::cout << std::endl;
}
```

这是该程序的一些输出示例：

```
Enter some text and press Enter followed by Ctrl+Z then Enter to end:
Peter Piper picked a peck of pickled pepper
A peck of pickled pepper Peter Piper picked
Where's Peter Piper picked a peck of pickled pepper
If Peter Piper picked a peck of pickled pepper Peter Piper picked
^Z
Here are the word counts for the text you entered:
A       1       If      1       Peter   4       Piper   4
Where's 1       a       2       of      4       peck    4
pepper  4       picked  4       the     1
```

## 工作原理

首先定义一个 map 容器来存储单词及其计数：

```
std::map<std::string, int> words;    // Map to store words and word counts
```

该容器以 string 类型的单词为键，存储 int 类型的单词计数。这样，当你使用流迭代器从输入流读取时，就可以轻松地累加每个单词的计数：

```
std::istream_iterator<std::string> stream_begin(std::cin); // Stream iterator
std::istream_iterator<std::string> stream_end;    // End stream iterator
```

begin 迭代器是标准输入流的流迭代器，end 是流结束迭代器。

你在循环中读取单词并累加计数：

```
while(stream_begin != stream_end)    // Iterate over words in the stream
    words[*stream_begin++]++;    // Increment and store a word count
```

这个简单的 while 循环完成了大量工作。循环控制表达式会遍历通过标准输入流输入的单词，直到达到流结束状态。流迭代器从 cin 读取由空白字符分隔的单词，就像 cin 的重载 >> 运算符一样。你使用 map 的下标运算符以单词为键存储计数；请记住，map 的下标运算符的参数是键。表达式 *begin 访问一个单词，而表达式 *stream_begin++ 在访问单词后递增迭代器。

第一次读取单词时，它不在 map 中，因此表达式 `words[*stream_begin++]` 会存储一个新条目，其计数具有默认值 `0`，并将 begin 迭代器递增到下一个单词，为下一次循环迭代做好准备。整个表达式 `words[*stream_begin++]++` 会递增条目的计数，无论它是新条目还是现有条目。因此，现有条目只会递增其计数，而新条目会被创建，然后其计数从 `0` 递增到 `1`。

最后，你在 for 循环中输出每个单词的计数：

```
for (const auto& word : words)
{
    std::cout << std::setw(15) << word.first << " " << std::setw(5) << word.second;
    if(++wordCount % wordsPerLine == 0) std::cout << std::endl;
}
```

## 使用插入迭代器

插入迭代器可以向序列容器 `vector<T>`、`deque<T>` 和 `list<T>` 添加新元素。`iterator` 头文件中定义了三个用于创建插入迭代器的模板：

- `back_insert_iterator<T>`— 在类型 `T` 的容器末尾插入元素。容器必须提供 `push_back()` 成员函数才能正常工作。
- `front_insert_iterator<T>`— 在类型 `T` 的容器开头插入元素。这取决于容器是否可用 `push_front()`，因此不适用于 `vector`。
- `insert_iterator<T>`— 从类型 `T` 容器中的指定位置开始插入元素。容器必须有一个 `insert()` 成员函数，其第一个参数接受迭代器，第二个参数是要插入的项。这也适用于有序/排序的关联容器，因为它们满足要求。

前两种插入迭代器类型的构造函数期望一个指定容器的单个参数。例如：

```
std::list<int> numbers;
std::front_insert_iterator<std::list<int>> iter {numbers};
```

在这里，你创建了一个可以在 `list<int>` 容器 `numbers` 开头插入数据的迭代器。

向容器插入值非常简单：

```
*iter = 99;          // Insert 99 at the front of the numbers container
```

你也可以对 `numbers` 容器使用 `front_insert()`，如下所示：

```
std::front_inserter(numbers) = 99;
```

这为 numbers 列表创建了一个前插迭代器，并用它在列表开头插入 `99`。`front_inserter()` 的参数是要应用迭代器的容器。

insert_iterator<T> 迭代器的构造函数需要两个参数：

```
std::vector<int> values;
std::insert_iterator<std::vector<int>> iter_anywhere {values, std::begin(values)};
```

第二个参数是指定数据插入位置的迭代器——在此示例中为序列的起始位置。你可以以与前一个迭代器完全相同的方式使用此迭代器。以下是使用此迭代器向 vector 插入一系列值的方法：

```
for (int i {}; i < 100; ++i)
    *iter_anywhere = i + 1;
```

此循环将整数 1 到 100 插入到 values 容器的开头。执行此操作后，前 100 个元素将是 1、2，依此类推，直到 100。

你也可以使用 inserter() 以逆序插入元素：

```
for (int i {}; i < 100; ++i)
    std::inserter(values, std::begin(values)) = i + 1;
```

inserter() 的第一个参数是容器，第二个参数是标识数据插入位置的迭代器。值将从 100 逆序到 1。

插入迭代器可以与 copy() 算法配合使用，这是一种特别有用的方法。以下是如何从 cin 读取值并将其传输到 list<T> 容器：

```
std::list<double> values;
std::cout << "Enter a series of values separated by spaces"
          << " followed by Ctrl+Z or a letter to end: " << std::endl;
std::istream_iterator<double> input {std::cin}, input_end;
std::copy(input, input_end, std::back_inserter(values));
```

首先创建一个存储 double 值的 list 容器。提示输入后，你为 double 值创建两个输入流迭代器。第一个迭代器指向 cin，第二个是由默认构造函数创建的流结束迭代器。你用两个参数指定 copy() 算法的输入；复制操作的目标是在 copy() 函数的第三个参数中创建的后插迭代器。后插迭代器将复制操作传输的数据添加到 list 容器 values 中。这非常强大。如果忽略提示，只需两条语句，你就可以从标准输入流读取任意数量的值并将其传输到 list 容器中。

## 使用输出流迭代器

与输入流迭代器模板相辅相成，ostream_iterator<T> 模板提供输出流迭代器，用于将类型 T 的对象写入输出流。输出流迭代器有两个构造函数。其中一个创建将数据传输到目标流的迭代器：

```
std::ostream_iterator<int> out {std::cout};
```

模板类型参数 int 指定要处理的数据类型，而构造函数参数 cout 指定将作为数据目标的流，因此 out 迭代器可以将 int 类型的值写入标准输出流。以下是使用此迭代器的示例：

```
int data[] {1, 2, 3, 4, 5, 6, 7, 8, 9};
std::copy(std::cbegin(data), std::cend(data), out);
```

