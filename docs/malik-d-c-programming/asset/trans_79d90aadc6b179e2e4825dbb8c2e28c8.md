
```
case 2:
    if (!stack.isEmptyStack())
    {
        cout << stack.top() << " ";
        stack.pop();
    }
    else if (!queue.isEmptyQueue())
    {
        cout << queue.front() << " ";
        queue.deleteQueue();
    }
    else
        cout << "Stack and queue are empty." << endl;
        break;
    } //end switch

cin >> num;
} //end while

cout << endl;
cout << "Stack: ";
while (!stack.isEmptyStack())
{
    cout << stack.top() << " ";
    stack.pop();
}
cout << endl;
cout << "Queue: ";
while (!queue.isEmptyQueue())
{
    cout << queue.front() << " ";
    queue.deleteQueue();
}
cout << endl;
```

20. 以下函数的作用是什么？（3, 9）

```cpp
void mystery(queueType<int>& q)
{
    stackType<int> s;

    while (!q.isEmptyQueue())
    {
        s.push(q.front());
        q.deleteQueue();
    }

    while (!s.isEmptyStack())
    {
        q.addQueue(2 * s.top());
        s.pop();
    }
}
```

- 21. 假设 queue 是 queueType 对象，实现 queue 的数组大小为 100。另外，假设 queueFront 的值为 50，queueRear 的值为 99。（9）
  - a. 向 queue 中添加一个元素后，queueFront 和 queueRear 的值是多少？
  - b. 从 queue 中移除一个元素后，queueFront 和 queueRear 的值是多少？

- 22. 假设 queue 是 queueType 对象，实现 queue 的数组大小为 100。另外，假设 queueFront 的值为 99，queueRear 的值为 25。（9）
  - a. 向 queue 中添加一个元素后，queueFront 和 queueRear 的值是多少？
  - b. 从 queue 中移除一个元素后，queueFront 和 queueRear 的值是多少？

- 23. 假设 queue 是 queueType 对象，实现 queue 的数组大小为 100。另外，假设 queueFront 的值为 25，queueRear 的值为 75。（9）
  - a. 向 queue 中添加一个元素后，queueFront 和 queueRear 的值是多少？
  - b. 从 queue 中移除一个元素后，queueFront 和 queueRear 的值是多少？

- 24. 假设 queue 是 queueType 对象，实现 queue 的数组大小为 100。另外，假设 queueFront 的值为 99，queueRear 的值为 25。（9）
  - a. 向 queue 中添加一个元素后，queueFront 和 queueRear 的值是多少？
  - b. 从 queue 中移除一个元素后，queueFront 和 queueRear 的值是多少？

- 25. 假设 queue 按本章所述的带特殊保留槽的数组实现。另外，假设实现 queue 的数组大小为 100。如果 queueFront 的值为 50，则第一个队列元素的位置是多少？（9）

- 26. 假设 queue 按本章所述的带特殊保留槽的数组实现。假设实现 queue 的数组大小为 100。另外，假设 queueFront 的值为 74，queueRear 的值为 99。（9）
  - a. 向 queue 中添加一个元素后，queueFront 和 queueRear 的值是多少？
  - b. 从 queue 中移除一个元素后，queueFront 和 queueRear 的值是多少？另外，被移除的队列元素的位置是多少？

- 27. 考虑以下语句：

  ```cpp
  linkedQueueType<int> queue;
  linkedStackType<int> stack;
  long int num;
  int digit1, digit2;
  ```

  如果输入为 83729651020706，请显示以下代码段输出的内容：（4, 10）

  ```cpp
  cin >> num;
  num = abs(num);
  while (num > 0)
  {
      stack.push(num % 10);
      num = num / 10;
  }
  while (!stack.isEmptyStack())
  {
      queue.addQueue(stack.top());
      stack.pop();
  }
  if (!queue.isEmptyQueue())
  {
      digit1 = queue.front();
      queue.deleteQueue();
  }
  while (!queue.isEmptyQueue())
  {
      digit2 = queue.front();
      queue.deleteQueue();
      cout << digit1 - digit2 << " ";
      digit1 = digit2;
  }
  cout << endl;
  ```

- 28. 练习 27 中的程序段有什么作用？（4, 10）

- 29. 编写一个函数模板 reverseStack，它以栈对象作为参数，并使用队列对象来反转栈中的元素。（3, 4, 9, 10）

- 30. 编写一个函数模板 reverseQueue，它以队列对象作为参数，并使用栈对象来反转队列中的元素。（3, 4, 9, 10）

- 31. 向类 queueType（队列的数组实现）添加操作 queueCount，该操作返回队列中的元素个数。编写实现此操作的函数模板定义。（9）

- 32. 绘制类 linkedStackType 的 UML 类图。（4）

- 33. 绘制类 queueADT 的 UML 类图。（8）

- 34. 绘制类 queueType 的 UML 类图。（9）

- 35. 绘制类 linkedQueueType 的 UML 类图。（10）

## 编程练习

- 1. 如果两个相同类型的栈具有相同数量的元素，并且对应位置的元素相同，则它们相同。为类 stackType 重载关系运算符 ==，如果两个相同类型的栈相同则返回 true；否则返回 false。另外，编写重载此运算符的函数模板定义。

- 2. 对类 linkedStackType 重复编程练习 1。

- 3. a. 向类 stackType 添加以下操作：

  ```
  void reverseStack(stackType<Type> &otherStack);
  ```

  该操作将栈中的元素按逆序复制到另一个栈上。

  考虑以下语句：

  ```
  stackType<int> stack1;
  stackType<int> stack2;
  ```

  语句：

  ```
  stack1.reverseStack(stack2);
  ```

  将 stack1 中的元素按逆序复制到 stack2 上。也就是说，stack1 的栈顶元素是 stack2 的栈底元素，以此类推。stack2 的旧内容被销毁，stack1 保持不变。

- b. 编写实现操作 reverseStack 的函数模板定义。

- 4. 对类 linkedStackType 重复编程练习 3a 和 3b。

- 5. 编写一个程序，以算术表达式作为输入。该程序输出表达式是否包含匹配的分组符号。例如，算术表达式 (25 + (3 - 6) * 8) 和 7 + 8 * 2 包含匹配的分组符号。然而，表达式 5 + {(13 + 7) / 8 - 2 * 9 不包含匹配的分组符号。

- 6. 编写一个使用栈的程序，按降序打印正整数的质因数。

- 7. 第 15 章的编程示例“将数字从二进制转换为十进制”使用递归将二进制数转换为等效的十进制数。编写一个使用栈的程序，将二进制数转换为等效的十进制数。

- 8. 第 15 章的编程示例“将数字从十进制转换为二进制”包含一个使用递归将十进制数转换为等效二进制数的程序。编写一个使用栈的程序，将十进制数转换为等效的二进制数。

- 9. 编写一个程序，读取由正整数或正小数组成的字符串，并将数字转换为数值格式。如果字符串由小数组成，则程序必须使用栈将小数转换为数值格式。

### 10. (中缀转后缀) 编写一个将中缀表达式转换为等效后缀表达式的程序。

将中缀表达式转换为等效后缀表达式的规则如下：

假设 `infix` 表示中缀表达式，`pfx` 表示后缀表达式。将 `infix` 转换为 `pfx` 的规则如下：

- a. 将 `pfx` 初始化为空表达式，并初始化栈。
- b. 从 `infix` 中获取下一个符号 `sym`。
  - b.1. 如果 `sym` 是操作数，则将 `sym` 追加到 `pfx`。
  - b.2. 如果 `sym` 是 `(`，则将 `sym` 压入栈。
  - b.3. 如果 `sym` 是 `)`，则从栈中弹出并追加所有符号，直到最近的左括号。弹出并丢弃左括号。
  - b.4. 如果 `sym` 是运算符：
    - b.4.1. 弹出并追加栈中所有位于最近左括号之上且优先级大于或等于 `sym` 的运算符到 `pfx`。
    - b.4.2. 将 `sym` 压入栈。
- c. 处理完 `infix` 后，栈中可能还留有一些运算符。弹出并追加栈中的所有内容到 `pfx`。

在此程序中，您将考虑以下（二元）算术运算符：+、-、* 和 /。您可以假设将要处理的表达式没有错误。

设计一个存储中缀和后缀字符串的类。该类必须包含以下操作：

- getInfix：存储中缀表达式。
- showInfix：输出中缀表达式。
- showPostfix：输出后缀表达式。

您可能需要的其他操作有：

- convertToPostfix：将中缀表达式转换为后缀表达式。生成的后缀表达式存储在 `pfx` 中。
