

- 27. ostream &operator<<(ostream &strm, Length obj);

- 29. 重载运算符提供了一种更直观的操作对象的方式，类似于操作原始数据类型的方式。

- 31. 成员

- 33. 宠物

- 35. 私有

- 37. 不可访问，私有，私有

- 39. 不可访问，受保护，公有

- 41. 最后

- 43. A) 类声明的第一行应为
  class Car : public Vehicle
  另外，类声明应以分号结尾。
  B) 类声明的第一行应为
  class Truck : public Vehicle

## 第 12 章

- 1. C字符串

- 3. 字符串字面量

- 5. 空终止符

- 7. ostringstream

- 9. 连接

- 11. strcpy

- 13. strcmp

- 15. atoi

- 17. atof

```
19. char lastChar(const char *str)
{
 //go to null terminator at end
 while (*str != 0)
 str++;
 //back up to last character
 str--;
 return *str;
}
```

- 21. h

- 23. 9

- 25. 大多数编译器将打印“不相等”。某些编译器只存储每个字符串字面量的一份副本；此类编译器将打印“相等”，因为所有“a”的副本都将存储在同一地址。

- 27. 磨损

- 29. A) 这可能是一个逻辑错误，因为不应使用 == 运算符比较 C 字符串。
  B) atoi 将字符串转换为整数，而不是将整数转换为字符串。
  C) 编译器不会在 string1 中分配足够的空间来容纳两个字符串。
  D) strcmp 比较 C 字符串，而不是字符。

## 第 13 章

- 1. 文件名

- 3. 关闭

- 5. ifstream, ofstream, fstream

- 7. ifstream

- 9. ofstream people("people.dat");

- 11. fstream places("places.dat");

- 13. pets.open("pets.dat", ios::in);
      fstream pets("pets.dat", ios::in);

- 15. 空或 0

- 17. cout

- 19. getline

- 21. put

- 23. 文本，ASCII 文本

- 25. 结构体

- 27. 读取

- 29. 顺序的

- 31. seekg

- 33. tellg

- 35. ios::beg

- 37. ios::cur

- 39. 以二进制模式打开文件，定位到末尾，然后调用 tellg 以确定最后一个字节的位置：
  ```
  ifstream inFile(fileName, ios::binary);
  inFile.seekg(0L, ios::end);
  long len = inFile.tellg();
  ```

- 41. 以二进制模式打开两个文件，第一个文件用于输入，第二个文件用于输出。定位到第一个文件的末尾，然后在第一个文件中不断向前回退，同时向第二个文件写入。
  ```
  fstream inFile(file1name, ios::in | ios::binary);
  fstream outFile(file2name, ios::out | ios::binary);
  char ch;
  // seek to end of source file
  // and then position just before that last
  // character
  inFile.seekg(0L, ios::end);
  inFile.seekg(-1, ios::cur);
  while (true)
  {
      // we are positioned before a character we need to read
      inFile.get(ch);
      outFile.put(ch);
      // back up two characters to skip the character just read
      // and go to the character before it.
      inFile.seekg(-2, ios::cur);
      if (inFile.fail())
          break;
  }
  ```

- 43. A) 文件应打开为
  fstream file("info.dat", ios::in | ios::out);
  或
  fstream file;
  file.open("info.dat", ios::in | ios::out);
  B) 不应与 ofstream 对象一起指定 ios::in。另外，if 语句应读为
  if (!File)
  C) 必须为 fstream 对象指定文件访问标志。
  D) 不应向以输入方式打开的文件写入。另外，<< 运算符不应用于二进制文件。
  E) while 语句应读为
  while(!dataFile.eof())
  F) 获取单个参数的输入流成员函数 get 需要一个单字符参数。有一个读取字符串的 get 版本，但应避免使用该函数。如果需要读取字符串，请使用全局 getline 函数。
  G) 获取单个参数的 get 成员函数不能用于读取字符串；它只能读取单个字符。
  H) 文件访问标志应为 ios::in。另外，put 成员函数不能用于写入字符串。
  I) 文件访问标志应为 ios::out。另外，最后一行应读为
  dataFile.write(&dt, sizeof(date));
  J) 不应使用 seekp 成员函数，因为文件是以输入方式打开的。

## 第 14 章

- 1. 间接递归。需要跟踪的函数调用更多。

- 3. 当问题用递归更容易解决，且递归调用不会重复求解相同子问题时。

- 5. 直接的

- 7. A) 55
   B) ********
      ********
      ********
      ********
      ********
      *******
      ******
      *****
      ****
      ***
      **
      *
   C) evE dna madA

## 第 15 章

- 1. 抽象类

- 3. 抽象的

- 5. 编译

- 7. 多态性

- 9. 继承

- 11. 继承

- 13. 最终。

- 15. 是

- 17. 是

- 19. pAnimal = new Dog; pDog = static_cast<Dog *>(pAnimal);

- 21. 纯虚函数不能有函数体，且函数 myFun 没有返回类型。

## 第 16 章

- 1. 抛出点

- 3. 捕获

- 5. 模板前缀

- 7. vector、list 或任何序列容器

- 9. 迭代器

- 11. 此解决方案使用递归来执行反转。它需要包含 STL 算法头文件以允许使用 swap。
  template<class T>
  void reverse(T arr[ ], int size)

```
{ if (size >= 2)
    {
    swap(arr[0], arr[size-1]);
    reverse(arr+1, size-2);
    }
}
```

- 13. 数组中存储的字符串将被反转。

- 15. A) try 块必须出现在 catch 块之前。
  B) cout 语句不应出现在 try 和 catch 块之间。
  C) return 语句应读为 return number * number;
  D) 类型参数 T 未使用。
  E) 类型参数 T2 未使用。
  F) 声明应读为 SimpleVector<int> array(25);
  G) 语句应读为 cout << valueSet[2] << endl;

## 第 17 章

- 1. 头指针

- 3. NULL 或 0

- 5. 插入

- 7. 循环的

```
9. void printFirst(ListNode *ptr)
{
    if (!ptr) { cout << "Error"; exit(1); }
    cout << ptr->value;
}
```

```
11. double lastValue(ListNode *ptr)
{
    if (!ptr) { cout << "Error"; exit(1); }
    if (ptr->next == NULL)
        return ptr->value;
    else
        return lastValue(ptr->next);
}
```

```
13. ListNode *ListConcat(ListNode *list1, ListNode *list2)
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

- 17. A) printList 函数的返回类型应为 void。另外，使用头指针遍历列表会销毁列表：应改用初始化为 head 的辅助指针。
  B) 最终指针 p 将变为 NULL，此时尝试访问 p->next 会导致错误。将 while 循环中的测试 p->next 替换为 p。另外，该函数未声明返回类型为 void。
  C) 该函数应声明返回类型为 void。另外，该函数在尝试移动到列表下一个节点时，错误地使用 p++ 代替 p = p->next。
  D) 将 nodeptr->next = NULL; 替换为 delete nodeptr;

## 第 18 章

- 1. 后进先出

- 3. 静态栈在创建时一次性分配所有存储空间。动态栈在添加每个元素时为其分配存储空间。通常，静态栈使用基于数组的实现，而动态栈使用链表。

- 5. 它采用现有容器，并在其之上实现新接口，以将其适应不同的用途。

- 7. 先进先出

- 9. 队列的前端

- 11. 列表和双端队列

- 13.

| | 栈顶 |
|---|---|
| |
| 19 |
| 8 | 栈底 |

- 15. 假设使用循环数组缓冲区：

| 10 | | 9 | 12 |
|---|---|---|---|
| 队尾 | | 队首 | |

- 17. 使用两个栈，一个主栈和一个辅助栈。主栈将存储当前入队的所有项目。
  * 要入队新项目，将其推入主栈。
  * 要出队一个项目，不断从主栈弹出项目并将其推入辅助栈，直到主栈为空，然后弹出并存储辅助栈的顶部元素到某个变量 X 中。现在不断从辅助栈弹出项目并将其推回主栈，直到辅助栈为空。返回存储的项目 X。
  * 要检查队列是否为空，查看主栈是否为空。

## 第 19 章

- 1. 根节点

- 3. 叶子节点

