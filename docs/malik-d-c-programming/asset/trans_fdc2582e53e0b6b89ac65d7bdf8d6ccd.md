

## 练习

练习末尾括号中的数字指的是章节开头列出的学习目标。

- 1. 将以下语句标记为真或假。

  - a. 在 C++ 中，指针是保留字。(1)
  - b. 在 C++ 中，指针变量使用单词“指针”声明。(2)
  - c. 取地址运算符返回其操作数的地址和值。(3)
  - d. 如果 p 是指针变量，则 *p 指向 p 所指向的内存位置。(3)
  - e. 在 C++ 中，解引用运算符的优先级高于点运算符。(4)
  - f. 在程序执行期间创建的变量称为动态变量。(5)
  - g. 动态变量使用运算符 new 销毁。(5, 6)
  - h. 语句 `delete p;` 释放指针变量 p。(6)
  - i. 语句 `delete p;` 释放由 p 指向的动态变量。(6)
  - j. 如果 p 是指针变量，则语句 p = p * 2; 在 C++ 中是有效的。(7)
  - k. 给定声明：
    ```
    int list[10];
    int *p;
    ```
    语句：
    ```
    p = list;
    ```
    在 C++ 中是有效的。(8)
  - l. 给定声明：
    ```
    int *p;
    ```
    语句：
    ```
    p = new int[50];
    ```
    动态分配一个包含 50 个 int 类型分量的数组，p 包含数组的基地址。(8)
  - m. 如果指针 p 指向动态数组，则可以使用基于范围的 for 循环处理 p 的元素。(9)
  - n. 在 C++ 中，函数的返回类型可以是指针。(10)
  - o. 在浅拷贝中，两个或多个相同类型的指针指向同一内存。(11)
  - p. 虚函数的绑定发生在编译时。(13)

- 2. 给定以下声明：

  ```
  int num;
  int *ptr1;
  int *ptr2;
  double *ptr3;
  ```

  将以下语句标记为有效或无效。如果语句无效，请说明原因。(2, 3)

  - a. ptr1 = ptr2;
  - b. num = ptr1;
  - c. ptr3 = ptr1;
  - d. *ptr3 = *ptr2;
  - e. *ptr1 = *ptr2;
  - f. num = *ptr2;
  - g. ptr1 = &ptr2;
  - h. ptr1 = &num;
  - i. num = &ptr1;

- 3. a. * 如何用于创建指针？举一个例子来证明你的答案。(2)

  b. * 如何用于解引用指针？举一个例子来证明你的答案。(2)

- 4. 考虑以下语句：

  ```
  int* p, q;
  ```

  该语句可能导致哪种误解？(2)

- 5. 假设你有声明 int *numPtr。表达式 *numPtr 和 &numPtr 之间有什么区别？(3)

- 6. 以下 C++ 代码的输出是什么？(2, 3)

  ```
  int x;
  int y;
  int *p = &x;
  x = 65; y = 67;
  x = 38;
  y = *p;
  *p = 55;
  x = *y;
  cout << x << " " << y << endl;
  cout << *p << " " << *q << endl;
  ```

- 7. 给定以下语句：

  ```
  int num;
  int *numPtr;
  ```

  编写使用变量 numPtr 递增变量 num 值的 C++ 语句。(2, 3)

- 8. 以下 C++ 代码的输出是什么？(2, 3)

  ```
  string *str;
  string fName, lName;
  string &fName1 = *str;
  *str = "Miller";
  str = &lName;
  *str = "Tommy";
  cout << fName << " " << lName << endl;
  ```

- 9. 以下 C++ 代码的输出是什么？(2, 3)

  ```
  int num1;
  int num2 = 14;
  int *p = &num1;
  *p = 35;
  p = &num2;
  num1 = num2 * 3;
  p = &num1;
  num2 = 28;
  *p = 37;
  cout << *p << " " << num1 << " " << num2 << endl;
  ```

- 10. 以下 C++ 代码的输出是什么？(2, 3, 6)

  ```
  int *length;
  int *width;
  int *newInt;
  length = 5;
  width = length;
  length = new int;
  *length = 2 * (*width);
  cout << *length << " " << *width << " " << (*length) * (*width) << endl;
  ```

- 11. 以下 C++ 代码的输出是什么？(2, 3, 6)

  ```
  int *first = new int;
  int *second;
  *first = 26;
  second = first;
  *second = *second + 8;
  *second = new int;
  *second = *first - 7;
  cout << *first << " " << *second << endl;
  ```

- 12. 以下 C++ 代码的输出是什么？(2, 3, 6)

  ```
  int *p = new int;
  int *q = new int;
  *p = 32;
  *q = 20;
  cout << 2 * (*p) << " " << (*q - 5) << endl;
  q = p;
  *p = 10;
  cout << *p << " " << *q << endl;
  p = new int;
  *p = 12;
  *q = 62;
  cout << *p << " " << *q << endl;
  ```

- 13. 以下 C++ 代码的输出是什么？（假设小数以两位小数输出。）(2, 3, 6)

  ```
  double *test1 = new double;
  double *test2 = new double;
  double average;
  average = test1;
  *test1 = 45.00;
  *test2 = 90.00;
  test1 = test2;
  test2 = new double;
  *test2 = 86.00;
  average = (*test1) + (*test2)) / 2;
  cout << *test1 << " " << *test2 << " " << *average << endl;
  ```

- 14. 以下 C++ 代码有什么问题？(2, 3, 6)

  ```
  double *deposit;             //Line 1
  double *interest;            //Line 2
  double interest;             //Line 3
  deposit = new double;        //Line 4
  *deposit = 25000;            //Line 5
  interest = (*deposit) * (*intRate); //Line 6
  cout << interest << endl;    //Line 7
  ```

- 15. 以下 C++ 代码有什么问题？(2, 3, 6)

  ```
  double *firstPtr = new double;   //Line 1
  double *nextPtr = new double;    //Line 2
  *firstPtr = 62;                  //Line 3
  nextPtr = firstPtr;              //Line 4
  delete firstPtr;                 //Line 5
  delete nextPtr;                  //Line 6
  firstPtr = new double;           //Line 7
  *firstPtr = 28;                  //Line 8
  cout << *firstPtr << " " << *nextPtr << endl; //Line 9
  ```

- 16. 以下 C++ 代码的输出是什么？(2, 3, 6)

  ```
  int *p;
  int *q = new int;
  p = q;
  *q = 75;
  delete p;
  p = new int;
  *p = 62;
  q = new int;
  q = p;
  *q = 26;
  cout << *p << " " << *q << endl;
  ```

- 17. 以下代码执行后 list 中存储什么？(8)

  ```
  int list[7] = { 10, 8, 15, 14, 16, 24, 36 };
  int *ptr = list;
  *ptr = *ptr + 2;
  ptr = ptr + 2;
  *ptr = (*ptr) - *(ptr - 1);
  ptr++;
  *ptr = 2 * (*ptr) - 3;
  ```

- 18. 以下 C++ 代码的输出是什么？(8)

  ```
  int num;
  int *listPtr;
  int *temp;
  listPtr = new int[5];
  num = 8;
  temp = listPtr;
  for (int j = 0; j < 5; j++)
  {
     *listPtr = num;
     num = num + 2;
     listPtr++;
  }
  listPtr = temp;
  for (int k = 0; k < 5; k++)
  {
     *temp = *temp + 3;
     temp++;
  }
  for (int k = 0; k < 5; k++)
  {
     cout << *listPtr << " ";
     listPtr++;
  }
  cout << endl;
  ```

- 19. 假设 numPtr 是 int 类型的指针，gpaPtr 是 double 类型的指针。进一步假设 numPtr = 1050 且 gpaPtr = 2000。还假设 int 值分配的内存大小为 4 字节，double 值分配的内存大小为 8 字节。语句 numPtr = numPtr + 2; 和 gpaPtr = gpaPtr + 3; 执行后，numPtr 和 gpaPtr 的值是多少？(7)

- 20. 运算符 new 的作用是什么？(6)

- 21. 运算符 delete 的作用是什么？(6)

- 22. 以下 C++ 代码的输出是什么？(8)

  ```
  int *tempList;
  int num = 3;
  tempList = new int[7];
  templist[6] = 4;
  for (int j = 5; j >= 0; j--)
      templist[j] = templist[j + 1] + j * num;
  for (int k = 0; k < 7; j++)
      cout << templist[j] << " ";
  cout << endl;
  ```

- 23. 考虑以下语句：(8)

  ```
  int *num;
  ```

  - a. 编写 C++ 语句，动态创建一个包含 10 个 int 类型分量的数组，并使 num 包含数组的基地址。
  - b. 编写 C++ 代码，从标准输入设备向数组 num 输入数据。
  - c. 编写 C++ 语句，释放 num 指向的数组所占用的内存空间。

- 24. 考虑以下 C++ 代码：

  ```
  int *p;
  p = new int[10];
  for (int j = 0; j < 10; j++)
      p[j] = 2 * j - 2;
  ```

  编写释放 p 指向的数组所占用内存空间的 C++ 语句。(6, 8)

- 25. 解释为什么不能在动态数组上使用基于范围的 for 循环。(9)

- 26. 以下代码有什么问题？(9)

  ```
  double *p; //Line 1
  p = new double[5]; //Line 2
  for (int i = 0; i < 5; i++) //Line 3
      p[i] = pow(i, 2.0); //Line 4
  for (auto x: p) //Line 5
      cout << x << " "; //Line 6
  cout << endl; //Line 7
  ```

