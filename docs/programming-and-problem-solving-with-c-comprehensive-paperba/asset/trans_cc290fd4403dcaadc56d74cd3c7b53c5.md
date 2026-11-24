

- a. 队列中有多少个元素？
- b. 队列头部的值是多少？

- 3. 针对优先队列的以下操作：
  - push(1), push(7), push(3), push(2), push(5), pop(), push(10), pop()
  - a. 优先队列中有多少个元素？
  - b. 优先队列头部的值是多少？
  - c. 从优先队列中弹出的最后一个值是多少？
  - d. 值 4 将被插入到优先队列的哪个位置？

- 4. 针对双端队列的以下操作：
  - push_back(5), push_back(4), push_front(3), push_front(2), pop_back(), push_back(1), pop_front(), pop_front()
  - a. 双端队列中有多少个元素？
  - b. 双端队列头部的值是多少？
  - c. 双端队列尾部的值是多少？
  - d. 写出双端队列的当前内容，并指明头部和尾部。

- 5. a. 编写一个算法来对二叉树进行中序遍历。
  - b. 编写一个算法来对二叉树进行前序遍历。
  - c. 编写一个算法来对二叉树进行后序遍历。

- 6. a. 在二叉搜索树中，父节点的值与其两个子节点的值之间是什么关系？
  - b. 如果一个二叉搜索树包含 63 个节点，在其中搜索匹配值所需的最大时间是多少？
  - c. 一个包含 7 个节点的二叉搜索树中有多少个叶子节点？

- 7. a. 如果通过递增索引并使用哈希表中的下一个位置来解决哈希表冲突，可能会产生什么问题？
  - b. 在链式哈希表中，“链”指的是什么？

- 8. a. 迭代器和指针是一样的吗？请解释。
  - b. 容器删除操作后，迭代器会发生什么？
  - c. 使用哪个运算符来推进迭代器？
  - d. 使用哪个运算符会使迭代器向后移动？
  - e. 当 reverse_iterator 被递增时，它向哪个方向移动？

- 9. a. deque 实现了 vector 的哪个方面？
  - b. deque 实现了 list 的哪个方面？
  - c. 当调用 clear 操作时，deque 会发生什么？
  - d. 当调用 erase 操作时，deque 会发生什么？

- 10. a. stack 提供哪五个操作？
  - b. queue 提供哪六个操作？

- 11. a. vector 的 size 和 capacity 有什么区别？
  - b. vector 的 at() 运算符与 [] 运算符有何不同？
  - c. 什么时候会对 vector 使用 reserve 操作？

- 12. a. 对于 map 和 set，upper_bound 操作返回什么？
  - b. 与 set 相比，map 增加了哪种主要功能？
  - c. 列出 STL 算法库中的三个集合论运算。
  - d. 你想要一个数据结构来跟踪股东是否出席公司会议。你会选择 map 还是 set？请解释。

## 编程热身练习

- 1. 针对以下向量初始化：

```
int fill[] = {1,2,3,4,5,6,7,8,9,10};
vector<int> ex1(fill, fill+sizeof(fill)/sizeof(int));
```

以下每个代码片段输出什么？

- a. cout << ex1.size() << " " << ex1.front() << " " << ex1.back();
- b. cout << ex1[3] << " " << ex1[5] << " " << ex1[9];
- c. ex1.erase(ex1.begin()+4);
  cout << ex1[3] << " " << ex1[4] << " " << ex1[5];
- d. vector<int>::iterator i;
  ex1.erase(ex1.begin());
  for (i = ex1.begin(); i != ex1.end(); i++)
     cout << *i << endl;

- 2. 针对以下列表初始化：

```
int fill[] = {12,15,7,42,43,9,11,52,30,10};
list<int> ex2(fill, fill+sizeof(fill)/sizeof(int));
```

以下每个代码片段输出什么？

- a. cout << ex2.size() << " " << ex2.front() << " " << ex2.back();
- b. cout << *ex2.begin() << " " << *(--ex2.end()) << " " << *ex2.rbegin();
- c. ex2.insert(++ex2.begin(), 99);
  ex2.pop_back();
  cout << *ex2.begin();
- d. list<int>::iterator i = ex2.begin();
  while (i != ex2.end())
     if (*i == 0)
        i = ex2.erase(i);
     else
        ++i;
  for (i = ex2.begin(); i != ex2.end(); i++)
     cout << *i << endl;
- e. list<int>::iterator i;
  ex2.sort();
  for (i = ++ex2.begin(); i != ex2.end(); i++)
     cout << *i << endl;

- 3. 针对以下双端队列初始化：

```
int fill[] = {27,16,81,42,22,75,3,49,12,3,7,2,4};
deque<int> ex3(fill, fill+sizeof(fill)/sizeof(int));
```

以下每个代码片段输出什么？

- a. cout << ex3.size() << " " << ex3.front() << " " << ex3.back();
- b. cout << *ex3.begin() << " " << *(--ex3.end()) << " " << *(--ex3.rend());
- c. cout << ex3[2] << " " << ex3[6] << " " << ex3[8];
- d. ex3.erase(ex3.begin()+4);
  cout << ex3[3] << " " << ex3[4] << " " << ex3[5];
- e. ex3.insert(ex3.begin(), 99);
  ex3.pop_back();
  cout << *ex3.begin();
- f. deque<int>::iterator i = ex3.begin();
  while (i != ex3.end())
     if (*i % 2 == 1)
        ex3.erase(i);
     else
        ++i;
  for (i = ex3.begin(); i != ex3.end(); i++)
     cout << *i << endl;

- 4. 针对以下列表初始化：

```
int fill[] = {1,2,3,4,5};
list<int> ex4(fill, fill+sizeof(fill)/sizeof(int));
```

以下语句有什么问题？

```
cout << *ex4.rend() << endl;
```

- 5. 针对以下栈操作：

```
stack<char> ex5;
ex5.push('r'); ex5.push('a'); ex5.push('h'); ex5.push('c');
while(!ex5.empty())
{
    cout << ex5.front(); ex5.pop();
}
```

输出什么？

- 6. 针对以下队列操作：

```
queue<string> ex6;
ex6.push("Co"); ex6.push("nt"); ex6.push("ai"); ex6.push("ner");
while(!ex6.empty())
{
    cout << ex6.top(); ex6.pop();
}
```

输出什么？

- 7. 针对以下优先队列操作：

```
priority_queue<float> ex7;
ex7.push(1.8); ex7.push(5.2); ex7.push(3.4); ex7.push(6.7);
while(!ex7.empty())
{
    cout << ex7.top() << " "; ex7.pop();
}
```

输出什么？

- 8. a. 编写一个 int 值向量的声明，初始化为 1 到 10 的数字。你需要在初始化过程中定义一个数组。
  - b. 编写一个空的 int 值双端队列的声明。
  - c. 编写语句，将部分 (a) 中声明的向量内容两次复制到部分 (b) 中声明的双端队列。第一次，元素按顺序推入双端队列的尾部；第二次，它们应被推入头部，以便在双端队列中呈逆序。之后，对双端队列应用的 front 和 back 的值都应为 10，且双端队列的大小应为 20。
  - d. 假设已执行部分 (c) 中的操作，编写语句以输出双端队列的大小、其第一个和最后一个元素，以及位置 9 和 10 的值。
  - e. 假设已执行部分 (c) 中的操作，编写一个循环，在每次迭代中从双端队列的两端各弹出一个元素，并将这些值以两列形式输出。当双端队列为空时，循环终止。

- 9. a. 编写三个可容纳 int 值的 set 容器的声明。将第一个 set 初始化为包含 1 到 9 范围内的奇数。将第二个 set 初始化为包含 2 到 10 的偶数。
  - b. 鉴于部分 (a) 中的声明，编写语句将它们的差集存储在第三个 set 中，然后输出第三个 set 的内容。将第一个 set 或第二个 set 作为第一个参数传递给差集算法是否重要？也就是说，如果在调用中交换它们的位置，输出是否会不同？
  - c. 鉴于部分 (a) 中的声明，编写语句将前两个 set 的交集存储在第三个 set 中，然后输出其内容。
  - d. 鉴于部分 (a) 中的声明，编写语句将前两个 set 的并集存储在第三个 set 中，然后输出其内容。

- 10. a. 编写一个 map 的声明，该 map 将 long int 类型的值与 string 类型的值关联。long int 将是键（索引），string 将是其关联数据。你可以将这个数据结构想象为存储社会安全号码（SSN）和姓名。
  - b. 编写一个简单的驱动程序，输入十个 SSN 及其对应的姓名，并将它们存储在部分 (a) 中声明的 map 中。然后它应该允许用户输入一个 SSN，之后输出匹配的姓名。确保你处理不在 map 中的 SSN 的情况。
  - c. 鉴于部分 (b) 中 map 的使用，解释为什么它比按 SSN 索引的数组是更好的数据结构选择。

- 11. a. 你会使用哪个 STL 算法来搜索列表？
  - b. 如果要将字符串转换为大写，哪个 STL 算法能使这项任务更容易？
  - c. 你想要将列表的元素重新排列为随机顺序。哪个 STL 算法可以为你处理这项任务？
  - d. 你想要搜索一个 int 值的双端队列，将每个出现的 21 替换为 18。哪个 STL 算法是一个好的选择？

## 编程问题

- 1. 编写一个程序，允许用户求值后缀表达式。后缀表达式是一种算术表达式，其中运算符出现在表达式之后。例如，使用中缀表示法，我们会用 4 + 5 来加 4 和 5。在后缀表示法中，我们会将运算符安排在末尾：4 5 +。后缀表达式可以变得任意复杂，例如 3 4 5 + - 2 *。这个表达式用中缀表示法表示如下：(4 + 5) - 3 * 2。正如你所见，后缀形式不需要括号，因为运算顺序已被明确。事实证明，当与栈数据结构结合时，求值后缀表达式非常容易。我们读

