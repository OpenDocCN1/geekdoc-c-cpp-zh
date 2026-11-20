

- h. 单链表可以向两个方向遍历。(2, 4, 5)
- i. 在链表中，节点总是插入在开头或结尾，因为链表不是随机访问数据结构。(4, 5, 8, 9)
- j. 不应使用链表的头指针来遍历链表。(2, 4, 7)
- k. 迭代器上最常见的两个操作是 `++` 和 `*`（解引用运算符）。(6)
- l. 类 linkedListType 的函数 initializeList 通过仅将指针 first 和 last 设置为 nullptr 来初始化列表。(7)
- m. 类 unorderedLinkedList 的函数 search 顺序搜索链表，而类 orderedLinkedList 的函数 search 使用二分查找算法搜索列表，因为 orderedLinkedList 对象中的数据是已排序的。(8, 9)
- n. 双链表可以向两个方向遍历。(10)

- 2. 描述单链表节点的两个典型组成部分。(1)
- 3. 非空单链表最后一个节点的链域中存储什么？(2)
- 4. 假设 first 是指向链表的指针。first 中存储什么？(2)
- 5. 假设要删除链表的第四个节点，且 p 指向第四个节点。为什么需要指向链表第三个节点的指针？(3)

考虑图 16-50 所示的链表。假设节点采用通常的 info-link 形式。使用此列表回答练习 6 至 14。如有必要，声明其他变量。(假设 list、current、temp、trail 和 last 是 nodeType 类型的指针。)

![](img/aa84ba351d82a9d82a66bc1df372151c_1203_0.png)

图 16-50 练习 6 至 14 的链表

- 6. 以下每条 C++ 语句的输出（如果有）是什么？(3, 4)
  - a. `cout << current->info;`
  - b. `current = current->link;
     cout << current->info;`
  - c. `cout << temp->link->link->info;`
  - d. `trail->link = nullptr;
     cout << trail->info;`
  - e. `cout << last->link->info;`

- 7. 以下每个关系表达式的值是多少？(3, 4)
  - a. current->link == temp
  - b. temp->link->link->info == 50
  - c. trail->link->link == 0
  - d. last->link == nullptr
  - e. list == current

- 8. 以下每条 C++ 语句的影响（如果有）是什么？(3, 4)
  - a. trail->link = nullptr;
     delete last;
  - b. temp->link = trail;
  - c. list->info = 19;
  - d. current = current->link;
     current->link = temp->link;

- 9. 编写 C++ 语句以完成以下操作：(3, 4)
  - a. 将第二个节点的 info 设置为 52。
  - b. 使 current 指向 info 为 10 的节点。
  - c. 使 trail 指向 temp 之前的节点。
  - d. 使 temp 指向空链表。
  - e. 将 trail 之前的节点的值设置为 36。
  - f. 编写一个 while 循环，使 current 指向 info 为 10 的节点。

- 10. 将以下每条语句标记为有效或无效。如果语句无效，请说明原因。(3, 4)
  - a. current = list;
  - b. temp->link->link = nullptr;
  - c. trail->link = 0;
  - d. *temp = last;
  - e. list = 75;
  - f. temp->link->info = 75;
  - g. current->info = trail->link;
  - h. *list = *last;
  - i. current = last;
  - j. cout << trail->link->link->info;

- 11. 编写 C++ 语句以完成以下操作：(3, 4)
  - a. 编写 C++ 代码，使 current 遍历整个列表。
  - b. 创建 info 为 68 的节点，并将其插入 trail 和 last 之间。
  - c. 删除列表的最后一个节点，并释放该节点占用的内存。删除节点后，使 last 指向列表的最后一个节点，且最后一个节点的链接必须为 nullptr。
  - d. 删除 info 为 10 的节点。同时，释放该节点占用的内存。

- 12. 以下 C++ 代码的输出是什么？(3, 4)

```
while (current != nullptr)
cout << current->info << " ";
current = current->link;
cout << endl;
```

```
while (current != last)
current = current->link;
cout << current->info << " ";
cout << endl;
```

- 13. 如果以下 C++ 代码有效，请显示输出。如果无效，请说明原因。(3, 4)

```
temp = current; //Line 1
current = current->link; //Line 2
current->link = last; //Line 3
trail = current->link; //Line 4
trail = trail->link; //Line 5
cout << current->info << " " //Line 6
<< trail->info << endl;
```

- 14. 如果以下 C++ 代码有效，请显示输出。如果无效，请说明原因。(3, 4)

```
current = temp->link;
trail = list;
temp = list->link;
trail = temp;
temp->link = current->link;
current = trail->link->link;
cout << trail->info << " " << current->info << endl;
```

- 15. 显示以下 C++ 代码生成的结果。假设节点采用通常的 info-link 形式，且 info 的类型为 int。(list、trail 和 current 是 nodeType 类型的指针)。(3, 4)

```
list = new nodeType;
list->info = 28;
trail = new nodeType;
trail->info = 33;
trail->link = list;
list->link = nullptr;
current = new nodeType;
current->info = 62;
trail->link = current;
current->link = list;
list = trail;
current = list->link->link;
trail = current->link;
```

```
cout << list->info << " " << current->info << " " << current->link->info << " " << trail->info << endl;
```

- 16. 显示以下 C++ 代码生成的结果。假设节点采用通常的 info-link 形式，且 info 的类型为 int。(list、trail 和 current 是 nodeType 类型的指针)。(3, 4)

```
current = new nodeType;
current->info = 72;
current->link = nullptr;
trail = current;
current = new nodeType;
current->info = 46;
current->link = trail;
list = current;
current = new nodeType;
current->info = 52;
list->link = current;
current->link = trail;
trail = current;
current = new nodeType;
current->info = 91;
current->link = trail->link;
trail->link = current;
current = list;
while (current != nullptr)
{
    cout << current->info << " ";
    current = current->link;
}
cout << endl;
```

- 17. 假设链表节点采用通常的 info-link 形式，且 info 的类型为 int。按照 (a) 至 (d) 部分所述，将以下数据插入到最初的链表中：72、43、8、12。假设 head 是 nodeType 类型的指针。创建列表后，head 应指向列表的第一个节点。根据需要声明其他变量。编写 C++ 代码来创建链表。创建链表后，编写代码打印列表。你的代码输出是什么？(3, 4)
  - a. 将 72 插入空链表。
  - b. 在 72 之前插入 43。
  - c. 在列表末尾插入 8。
  - d. 在 43 之后插入 12。

- 18. 假设链表节点采用通常的 info-link 形式，且 info 的类型为 int。(list 和 ptr 是 nodeType 类型的指针。) 以下代码创建一个链表：

```
ptr = new nodeType;
ptr->info = 16;
list = new nodeType;
list->info = 25;
list->link = ptr;
ptr = new nodeType;
ptr->info = 12;
ptr->link = nullptr;
list->link->link = ptr;
```

使用此代码创建的链表回答以下问题。(这些问题相互独立。) 如有需要，声明其他指针。(3, 4)
  - a. 哪个指针指向链表的第一个节点？
  - b. 确定链表节点的顺序。
  - c. 编写 C++ 代码，在 info 为 16 的节点之后创建并插入一个 info 为 45 的节点。
  - d. 编写 C++ 代码，在 info 为 25 的节点之前创建并插入一个 info 为 58 的节点。这是否需要更改指向链表第一个节点的指针的值？
  - e. 编写 C++ 代码，删除 info 为 25 的节点。这是否需要更改指向链表第一个节点的指针的值？

- 19.
  - a. 类 linkedListType 的函数 begin 起什么作用？(5, 6)
  - b. 类 linkedListType 的函数 end 起什么作用？(5, 6)

- 20. 类 unorderedLinkedList 的函数 insertFirst 与类 orderedLinkedList 的函数 insertFirst 有何不同？(7, 8)

- 21. 考虑以下 C++ 语句。(类 unorderedLinkedList 如本章所定义。)(6, 8)

```
unorderedLinkedList<int> list;
list.insertFirst(26);
list.insertLast(36);
list.insertLast(15);
list.insertFirst(72);
list.insertLast(48);
list.insertLast(45);
list.insertFirst(88);
list.deleteNode(66);
list.insertFirst(82);
list.deleteNode(15);
list.deleteNode(82);
linkedListIterator<int> it;
for (it = list.begin(); it != list.end(); ++it)
    cout << *it << " ";
cout << endl;
```

此程序片段的输出是什么？

- 22. 假设输入为：

45 35 12 83 40 23 11 98 64 120 16 -999

