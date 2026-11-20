

## 试一试：使用列表

在本示例中，你将从键盘读取句子并将其存储在列表中。

```cpp
// Ex10_05.cpp
// Working with a list
#include <iostream>
#include <list>
#include <string>
using std::cin;
using std::cout;
using std::endl;
using std::list;
using std::string;

int main()
{
  list<string> text;
  list<string>::iterator iter; // Stores an iterator

  // Read the data
  cout << "Enter a few lines of text. Just press Enter to end."
       << endl;
  string sentence;
  while(getline(cin, sentence, '\n'), !sentence.empty())
    text.push_front(sentence);

  // Output the data using an iterator
  cout << endl << "Here is the text you entered: " << endl;
  for(iter = text.begin(); iter != text.end(); iter++)
    cout << *iter << endl;

  // Sort the data in ascending sequence
  cout << endl << "In ascending sequence the sentences you entered are: " << endl;
  text.sort();
  for(iter = text.begin(); iter != text.end(); iter++)
    cout << *iter << endl;

  return 0;
}
```

以下是该程序的输出示例：

```
Enter a few lines of text. Just press Enter to end:
This sentence contains three errors.
This sentence is false.
People who live in glass houses might as well answer the door.
If all else fails, read the instructions.
Home is where the mortgage is.

Here is the text you entered:
Home is where the mortgage is.
If all else fails, read the instructions.
People who live in glass houses might as well answer the door.
This sentence is false.
This sentence contains three errors.
```

```
In ascending sequence the sentences you entered are:
Home is where the mortgage is.
If all else fails, read the instructions.
People who live in glass houses might as well answer the door.
This sentence contains three errors.
This sentence is false.
```

## 工作原理

首先，你创建一个用于存储字符串的列表容器，接着创建一个迭代器变量，用于输出列表的内容：

```cpp
list<string> text;
list<string>::iterator iter;      // Stores an iterator
```

然后，你从标准输入流 cin 读取任意数量的文本输入：

```cpp
string sentence;
while(getline(cin, sentence, '\n'), !sentence.empty())
    text.push_front(sentence);
```

这与前一个示例使用相同的输入惯用法。while 循环条件中的第二个表达式决定循环何时结束，即当对 sentence 调用 empty() 返回 true 时。你使用 push_front() 函数将每个输入添加到列表中，但也可以同样使用 push_back()。唯一的区别是列表中元素的顺序将被颠倒。

```cpp
for(iter = text.begin(); iter != text.end(); iter++)
    cout << *iter << endl;
```

这与你对 vector 使用的机制完全相同，但请记住：列表不支持对元素进行随机访问，因此迭代器是双向迭代器，而不是随机访问迭代器。

最后，你对列表的内容进行排序并输出：

```cpp
text.sort();
for(iter = text.begin(); iter != text.end(); iter++)
    cout << *iter << endl;
```

这使用 list<string> 对象的 sort() 成员来对内容进行排序。因为 list<T> 容器不提供随机访问迭代器，所以你不能使用在 algorithm 头文件中定义的 sort() 函数。这就是为什么 list<T> 模板定义了其自己的 sort() 函数成员的原因。

## 列表的其他操作

clear() 函数删除列表中的所有元素。erase() 函数允许你删除由单个迭代器指定的单个元素，或按通常方式由一对迭代器指定的一系列元素——序列中的第一个元素和最后一个元素之后的一个位置。

```cpp
int data[] = {10, 22, 4, 56, 89, 77, 13, 9};
list<int> numbers(data, data+8);

numbers.erase(++numbers.begin()); // Remove the second element

// Remove all except the first and the last two
numbers.erase(++numbers.begin(), --(--numbers.end()));
```

最初，列表将包含 data 数组中的所有值。第一个 erase() 操作删除第二个元素，因此列表将包含：

```
10 4 56 89 77 13 9
```

对于第二个 erase() 操作，第一个参数是由 begin() 返回并加 1 的迭代器，因此它指向第二个元素。第二个参数是由 end() 返回并减 2 的迭代器，因此它指向倒数第二个元素。当然，这是序列末尾之后的一个位置，因此该迭代器指向的元素不包含在要删除的集合中，此操作后列表的内容将是：

```
10 13 9
```

remove() 函数删除列表中与特定值匹配的元素。与前面片段中定义的 numbers 列表一样，你可以使用以下语句删除所有等于 22 的元素：

```cpp
numbers.remove(22);
```

assign() 函数删除列表中的所有元素，并将单个对象复制到列表中指定次数，或复制由两个迭代器指定的一系列对象。以下是一个示例：

```cpp
int data[] = {10, 22, 4, 56, 89, 77, 13, 9};
list<int> numbers(data, data+8);

numbers.assign(10, 99); // Replace contents by 10 copies of 99

// Remove all except the first and the last two
numbers.assign(data+1, data+4); // Replace contents by 22 4 56
```

assign() 函数有这里所示的两个重载版本。第一个版本的参数是替换元素的数量和替换元素的值。第二个版本的参数是两个迭代器或两个指针，以你已经见过的方式指定一个序列。

unique() 函数将消除列表中相邻的重复元素，因此如果你先对内容进行排序，应用该函数可确保所有元素都是唯一的。以下是一个示例：

```cpp
int data[] = { 10, 22, 4, 10, 89, 22, 89, 10};
list<int> numbers(data, data+8); // 10 22 4 10 89 22 89 10
numbers.sort(); // 4 10 10 10 22 22 89 89
numbers.unique(); // 4 10 22 89
```

每个操作的结果均显示在注释中。

splice() 函数允许你删除一个列表的全部或部分，并将其插入到另一个列表中。

显然，两个列表都必须存储相同类型的元素。以下是使用 splice() 函数的最简单方法：

```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(++numbers.begin(), values); // 1 5 6 7 8 2 3
```

splice() 函数的第一个参数是指定元素应插入位置的迭代器，第二个参数是作为要插入元素来源的列表。此操作将从 values 列表中删除所有元素，并将它们插入到 numbers 列表中第二个元素的紧前位置。

以下是 splice() 函数的另一个版本，它从源列表的给定位置删除元素，并将其插入到目标列表的给定位置：

```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(numbers.begin(), values, --values.end()); // 8 1 2 3
```

在这个版本中，splice() 函数的前两个参数与前一个版本的函数相同。第三个参数是一个迭代器，指定要从源列表中选择的第一个元素的位置；从该位置到末尾的所有元素都将从源中删除并插入到目标列表中。执行此代码片段后，values 将包含 5 6 7。

splice() 的第三个版本需要四个参数，并从源列表中选择一系列元素：

```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(++numbers.begin(), values, ++values.begin(), --values.end());
// 1 6 7 2 3
```

此版本 splice() 的前三个参数与前一个版本相同，最后一个参数是要从源 values 中删除的最后一个元素之后的一个位置。执行此操作后，values 将包含

