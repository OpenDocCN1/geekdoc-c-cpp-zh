

while 循环条件使用逗号运算符来分隔两个表达式，一个是从 cin 读取整数到 value 中，另一个是测试读取的值是否非零。你在第 2 章中看到，由逗号分隔的一系列表达式的值是最右侧表达式的值，因此只要表达式 != 0 为真且读取的值非零，while 循环就会继续。在循环内，你使用 push_front() 函数将值存储在队列中。

下一个循环列出你存储在队列中的值：

```
std::cout << std::endl << "The values you entered are: " << std::endl;
for(const auto& n : data)
std::cout << n << " ";
std::cout << std::endl;
```

这使用基于范围的 for 循环来输出值。你也可以使用迭代器将其写为 while 循环：

```
auto iter = cbegin(data);
while(iter != cend(data))
std::cout << *iter++ << " ";
std::cout << *iter << std::endl;
```

这里，在所指向的值写入 cout 之后递增迭代器。这仅用于说明——并不是基于范围的 for 的一个好替代方案！

下一个循环以逆序输出值：

```
for(auto riter = crbegin(data) ; riter != crend(data) ;++riter)
std::cout << *riter << " ";
```

这使用反向迭代器，因此循环从最后一个元素开始，并在 riter 等于 crend() 返回的迭代器时结束。crbegin() 函数返回指向最后一个元素的迭代器，crend() 函数返回指向第一个元素前一个位置的迭代器。对于向量和双端队列，你得到随机访问迭代器。auto 关键字自动选择类型；它将是 deque<int>::reverse_iterator。

接下来，你将元素按降序排序并输出它们：

```
std::sort(begin(data), end(data), std::greater<>()); // Sort the elements
for(const auto& n : data)
std::cout << n << " ";
std::cout << std::endl;
```

默认情况下，sort<>() 使用 less<T>() 函数对象作为比较器按升序排序。当你将 greater<>() 对象作为可选第三个参数提供时，整数元素将按降序排序。参数将被转发给比较器，因为省略模板参数会选择函数对象的透明版本。

你可以像这样将队列元素按降序排序：

```
std::sort(rbegin(data), rend(data)); // Sort into descending sequence
```

sort() 算法的默认操作是按升序排序由迭代器参数传递给它的序列。在这里，你将反向迭代器传递给函数，因此它以逆序看到元素并按升序对逆序序列进行排序。结果是，在正常的正向顺序下看到时，元素最终呈降序排列。

main() 中的最后一个操作是输出元素的总和：

```
std::cout << std::endl << "The sum of the elements in the queue is: " << std::accumulate(cbegin(data), end(data), 0) << std::endl;
```

你可以使用常规循环来做这件事，但这里你使用了之前示例中看到的 numeric 头文件中的 accumulate() 算法。这里适用默认的加法操作。

## 使用列表容器

list 头文件中的 list<T> 容器模板实现了一个双向链表。它相对于向量或双端队列的最大优势是，你可以在常数时间内在序列中的任何位置插入或删除元素。主要缺点是，列表无法直接通过位置访问元素。当你想要这样做时，需要从已知位置（通常是第一个或最后一个）遍历列表中的元素。列表容器的构造函数范围与向量或双端队列相似。此语句创建一个空列表：

```
std::list<std::string> names;
```

你也可以创建带有指定数量默认元素的列表：

```
std::list<std::string> sayings(20); // A list of 20 empty strings
```

以下是创建包含指定数量相同元素的列表的方法：

```
std::list<double> values(50, 2.71828);
```

这将创建一个包含 50 个等于 2.71828 的 double 类型值的列表。

你还可以使用由两个迭代器指定的序列中的值来构造一个已初始化的列表：

```
std::list<double> samples(++cbegin(values), --cend(values));
```

这将从 values 列表的内容创建一个列表，省略第一个和最后一个元素。列表的 begin() 和 end() 函数返回的迭代器是双向迭代器，因此你不像使用支持随机访问迭代器的向量或 deque 容器那样具有相同的灵活性。你只能使用递增或递减运算符来更改双向迭代器的值。

与其他序列容器一样，你可以通过调用其 size() 成员来获取列表中的元素数量。你也可以通过调用其 resize() 函数来更改元素数量。如果 resize() 的参数小于元素数量，将从末尾删除元素；如果参数更大，将使用存储元素类型的默认构造函数添加元素。

### 向列表添加元素

你通过调用 push_front() 或 push_back() 将元素添加到列表的开头或结尾，就像对双端队列所做的那样。要向列表内部添加元素，你使用 insert() 函数，它有三个版本。使用第一个版本，你可以在迭代器指定的位置插入新元素：

```
std::list<int> data(20, 1); // List of 20 elements value 1 data.insert(++begin(data), 77); // Insert 77 as the second element
```

insert() 的第一个参数是指定插入位置的迭代器，第二个参数是要插入的元素。递增由 begin() 返回的双向迭代器会使其指向第二个元素。执行此操作后，列表内容将为：

```
1 77 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

你可以看到列表现在包含 21 个元素，并且从插入点开始的元素只是向右移位。

你可以在给定位置插入相同元素的多个副本：

```
auto iter = begin(data);
std::advance(iter, 9); // Increment iterator by 9
data.insert(iter, 3, 88); // Insert 3 copies of 88 starting at the 10th
```

iter 的类型将是 list<int>::iterator。insert() 函数的第一个参数是指定插入位置的迭代器，第二个是要插入的元素数量，第三个是要重复插入的元素。要到达第十个元素，你通过调用 advance() 模板函数来递增迭代器。advance() 函数按第二个参数指定的量递增第一个参数指定的迭代器。使用 advance() 函数是必要的，因为你不能简单地向双向迭代器加 9。因此，此片段从第十个元素开始向列表中插入三个 88 的副本。现在列表内容将为：

```
1 77 1 1 1 1 1 1 88 88 88 1 1 1 1 1 1 1 1 1 1 1 1
```

现在列表包含 24 个元素。

以下是向列表中插入一系列元素的方法：

```
std::vector<int> numbers(10, 5); // Vector of 10 elements with value 5
data.insert(--(end(data)), cbegin(numbers), cend(numbers));
```

insert() 的第一个参数是指向倒数第二个元素位置的迭代器。要插入的序列由 insert() 函数的第二个和第三个参数指定，因此这将向量中的所有元素插入列表，从倒数第二个元素位置开始。执行此操作后，列表内容将为：

```
1 77 1 1 1 1 1 1 88 88 88 1 1 1 1 1 1 1 1 1 1 1 5 5 5 5 5 5 5 5 5 5 1
```

将 numbers 中的 10 个元素插入倒数第二个元素位置会将列表中的最后两个元素向右移位。列表现在包含 34 个元素。

有三个函数可以在列表中原地构造元素：emplace() 在迭代器指定的位置构造元素；emplace_front() 在开头构造元素；emplace_back() 在结尾构造元素。以下是它们的使用示例：

```
std::list<std::string> strings;
strings.emplace_back("first");
strings.emplace_back("first");
strings.insert(second, "second");
strings.emplace_back(std::move(second));
strings.emplace_front("third");
strings.emplace(++begin(strings), "fourth");
```

第四行代码使用 std::move() 函数将 s 的右值引用传递给 emplace_back() 函数。执行此操作后，s 将为空，因为

