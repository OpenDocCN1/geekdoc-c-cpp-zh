

## Chapter 14

- 1. 间接递归。需要跟踪的函数调用更多。
- 3. 当问题用递归更容易解决，且递归调用不会重复求解相同子问题时。
- 5. 直接

- 7. A) 55
- B) ********
   **********
   *********
   ********
   *******
   ******
   *****
   ****
   ***
   **
   *
- C) 伊芙和艾达

## Chapter 15

- 1. 抽象类
- 3. 抽象
- 5. 编译
- 7. 多态
- 9. 继承
- 11. 继承
- 13. 是
- 15. 是

```
17. pAnimal = new Dog; pDog = static_cast<Dog *>(pAnimal);
```

19. 纯虚函数不能有函数体，且函数 myFun 没有返回类型。

## Chapter 16

- 1. 抛出点
- 3. 捕获
- 5. 模板前缀
- 7. vector、list 或任何序列容器
- 9. 迭代器

11. 此解决方案使用递归执行反转。需要包含 STL 算法头文件以允许使用 swap。

```
template<class T>
void reverse(T arr[ ], int size)
{ if (size >= 2)
  { swap(arr[0], arr[size-1]);
    reverse(arr+1, size-2);
  }
}
```

13. 数组中存储的字符串将被反转。

- 15. A) try 块必须出现在 catch 块之前。
- B) cout 语句不应出现在 try 和 catch 块之间。
- C) return 语句应为 return number * number;
- D) 类型参数 T 未被使用。
- E) 类型参数 T2 未被使用。
- F) 声明应为 SimpleVector<int> array(25);
- G) 语句应为 cout << valueSet[2] << endl;

## Chapter 17

- 1. 头指针
- 3. NULL 或 0
- 5. 插入
- 7. 循环的

```
void printFirst(ListNode *ptr)
{
  if (!ptr) { cout << "Error"; exit(1);}
  cout << ptr->value;
}
```

```
double lastValue(ListNode *ptr)
{
  if (!ptr) { cout << "Error"; exit(1);}
  if (ptr->next == NULL)
    return ptr->value;
  else
    return lastValue(ptr->next);
}
```

```
ListNode *ListConcat(ListNode *list1, ListNode *list2)
{
  if (list1 == NULL)
    return list2;
  // Concatenate list2 to end of list1
  ListNode *ptr = list1;
  while (ptr->next != NULL)
    ptr = ptr->next;
  ptr->next = list2;
  return list1;
}
```

- 15. 56.4

- 17. A) printList 函数的返回类型应为 void。另外，使用头指针遍历列表会破坏列表：应改用初始化为 head 的辅助指针。
- B) 最终指针 p 变为 NULL，此时尝试访问 p->next 会导致错误。将 while 循环中的测试 p->next 替换为 p。另外，该函数未声明返回类型为 void。
- C) 该函数应声明返回类型为 void。另外，该函数在尝试移动到列表下一节点时，错误地使用 p++ 代替 p = p->next。
- D) 将 nodeptr->next = NULL; 替换为 delete nodeptr;

## Chapter 18

- 1. 后进先出

- 3. 静态栈在创建时一次性分配所有存储空间。动态栈在添加每个元素时分配该元素的存储空间。通常，静态栈使用基于数组的实现，而动态栈使用链表。

- 5. 它采用现有容器，并在其之上实现新接口，以将其适应不同的用途。

- 7. 先进先出

- 9. 队列的前端

- 11. 列表和双端队列

![](img/34e6087a6b084e502c9233c5b61bc3ee_1230_0.png)

- 15. 假设循环数组缓冲区：

| 10 |   | 9 | 12 |
|---|---|---|---|
| 队尾 |   | 队头 | |

- 17. 使用两个栈，一个主栈和一个辅助栈。主栈将存储当前入队的所有项目。
- 入队新项目时，将其压入主栈。
- 出队项目时，不断从主栈弹出项目并压入辅助栈，直到主栈为空，然后弹出并存储辅助栈顶元素到某个变量 X 中。现在继续从辅助栈弹出项目并将其压回主栈，直到辅助栈为空。返回存储的项目 X。
- 检查队列是否为空，查看主栈是否为空。

## Chapter 19

- 1. 根节点

- 3. 叶子节点

- 5. 中序、前序和后序

```
7. struct TreeNode
{
    int value;
    TreeNode *left, *middle, *right;
};
```

- 9. 前序遍历三叉树时，先访问根节点，然后遍历左子树、中子树和右子树。

  ```
  preorder(ternarytree)
  If (ternarytree != NULL)
      visit the root
      preorder left subtree of ternarytree
      preorder middle subtree of ternarytree
      preorder right subtree of ternarytree
  End If
  End preorder
  ```

- 11. 我们必须决定是在左子树遍历后立即访问根节点，还是在中子树遍历后立即访问根节点。

```
13. int largest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a right child Do
    Set p to the right child of the node at p
End While
return value in the node at p
End largest
```

```
15. int smallest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a left child Do
    Set p to the left child of the node at p
End While
return value in the node at p
End smallest
```

- 17. 3 7 9 10 12 14 18 20 22 24 30

- 19. 3 10 9 7 14 20 18 30 24 22 12

## INDEX

### 符号和数字

- #（预处理器指令符号），11，28，30。另见 预处理器指令
- %=（复合赋值运算符），105
- %（取模运算符），62–63，86
- &&（逻辑 AND 运算符），187–189
- &（地址运算符），638，646
- &（引用变量），369
- *=（复合赋值运算符），105
- *（间接运算符），15，639
- *（乘法运算符），62，86
- *（指针变量），639
- ++（自增运算符），252–257
- +=（复合赋值运算符），105
- +（加法运算符），62，86
- +（连接运算符），124
- ( )（圆括号），30，87
- ::（作用域解析运算符），417
- ;（分号），15，30
- <<（流插入运算符），32，290–292
- <=（小于等于运算符），156–157
- <（小于运算符），156–157
- <>（尖括号），30，449
- ==（等于运算符），156–157，166
- =（赋值运算符），15，39，60，156，166，247
- { }（花括号），29，30
- --（自减运算符），252–257
- /（正斜杠），35
- /（除法运算符），62，63，86
- //（单行注释），28，30，66
- /* * /（多行注释），66
- \（反斜杠），34–35
- \（反斜杠转义序列），35
- \'（单引号转义序列），35
- \"（双引号转义序列），35
- -（取反运算符），61，86
- -（减法运算符），62，86
- ->（结构指针运算符），670–677
- -=（复合赋值运算符），105
- . '（字符常量符号），52，54
- . "（字符串常量符号），30，39，40，54
- >（大于运算符），156–157
- >=（大于等于运算符），156–157
- >>（流提取运算符），78–80，120，122–123，293
- !（非运算符），187，191–193
- !=（不等于运算符），156–157
- ? :（条件运算符），207–210
- ~（析构函数），429
- | |（逻辑 OR 运算符），187，189–191
- 一维数组。另见 一维数组
- 二维数组。另见 二维数组

### A

- \a（警报转义序列），35
- abs 函数，131
- 抽象基类，944–947
- 抽象数据类型（ADT），407–408
- 抽象函数，944
- 抽象，407–408
- 访问器，416
- 访问规范
  - 基类，765–768
  - 成员，767
  - private，768
  - protected，768
  - public，768
- 访问说明符，413
- 累加器，272–273
  - 使用它求和，523
- Ackermann 函数，910
- 实际参数，335
- 实际形参，335
- 加法运算符（+），62，86
- 地址
  - 数组，537–538，655
  - 定义，5
  - 指针，646，650–651
  - 打印格式，638
  - 变量，638
- 地址运算符（&），638，646
- ADT。另见 抽象数据类型（ADT）
- Advanced Software Enterprises 案例研究，827–828
- 聚合
  - 定义，752
  - has-a 关系，752，757
  - 通过指针，754–755
- 算法
  - 分析，619–627
  - 渐近复杂度，625–627
  - 平均情况复杂度，625
  - 复杂度，621–622
  - 计算问题，620–621
  - 定义，8
  - 效率，619
  - 运行时间，627
  - 搜索，595–601
  - 排序，605–613
  - 最坏情况复杂度，623–625
- ALU（算术逻辑单元），4
- 美国信息交换标准代码。
  - 另见 ASCII
- 和号（&）
  - 地址运算符，638，646
  - 引用变量，369

