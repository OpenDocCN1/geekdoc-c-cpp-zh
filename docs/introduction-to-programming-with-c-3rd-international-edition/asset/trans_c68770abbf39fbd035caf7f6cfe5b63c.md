

11.40 使用检查点 11.34 中的 Person 类来演示为什么需要深拷贝。提供一个自定义构造函数，对 children 数组执行深拷贝。

## KEY TERMS

| 地址运算符 (&) 432 | 自由存储区 451 |
| :--- | :--- |
| 箭头运算符 (->) 454 | 堆 451 |
| 常量指针 438 | 间接运算符 434 |
| 拷贝构造函数 462 | 内存泄漏 452 |
| 悬空指针 452 | new 运算符 449 |
| 深拷贝 463 | 指针 442 |
| delete 运算符 452 | 基于指针的字符串 442 |
| 解引用运算符 (*) 434 | 浅拷贝 463 |
| 析构函数 456 | this 关键字 455 |

## CHAPTER SUMMARY

- 1. 指针是存储其他变量内存地址的变量。
- 2. 声明

  int* pCount;

  将 pCount 声明为可以指向 int 变量的指针。
- 3. 当 & 符号放在变量前面时，称为地址运算符。它是一个一元运算符，返回变量的地址。
- 4. 指针变量使用 int 或 double 等类型声明。必须将其赋为同类型变量的地址。
- 5. 与局部变量类似，如果不初始化局部指针，它会被赋予一个任意值。
- 6. 指针可以初始化为 NULL（与 0 相同），这是指针的一个特殊值，用于指示指针不指向任何对象。
- 7. 放在指针前面的 * 号称为间接运算符或解引用运算符（解引用意味着间接引用）。
- 8. 当对指针进行解引用时，会检索指针中存储的地址处的值。
- 9. const 关键字可用于声明常量指针和常量数据。
- 10. 数组名实际上是一个指向数组起始地址的常量指针。
- 11. 可以使用指针或通过索引访问数组元素。
- 12. 可以向指针加上或减去一个整数。指针会增加或减少该整数乘以指针所指向元素的大小。
- 13. 指针参数可以按值传递或按引用传递。
- 14. 可以从函数返回指针。但不应从函数返回局部变量的地址，因为局部变量在函数返回后会被销毁。
- 15. new 运算符可用于在堆上分配持久内存。
- 16. 当不再需要内存时，应使用 delete 运算符释放使用 new 运算符创建的内存。
- 17. 可以使用指针引用对象并访问对象数据字段和调用函数。
- 18. 可以使用 new 运算符在堆上动态创建对象。
- 19. this 关键字可用作指向调用对象的指针。
- 20. 析构函数与构造函数相反。
- 21. 构造函数用于创建对象，析构函数在对象销毁时自动调用。
- 22. 如果未显式定义析构函数，每个类都有一个默认析构函数。
- 23. 默认析构函数不执行任何操作。
- 24. 如果未显式定义拷贝构造函数，每个类都有一个默认拷贝构造函数。
- 25. 默认拷贝构造函数只是将一个对象中的每个数据字段复制到另一个对象的对应字段中。

## Quiz

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 上在线回答本章的测验。

## PROGRAMMING EXERCISES

Sections 11.2–11.11

- 11.1 (分析输入) 编写一个程序，先读取一个整数作为数组大小，然后将数字读入数组，统计偶数和奇数的个数并显示它们。

- **11.2 (打印辅音字母) 编写一个程序，先读取一个整数作为数组大小，然后将字符读入数组，并显示辅音字母（即，只有当字符是辅音字母时才显示它。（提示：如果字符不是元音字母，则读取字符并将其存储到数组中。如果字符是元音字母，则丢弃它。输入后，数组中仅包含辅音字母。））**

- **11.3 (对数组排序)** 在编程练习 7.14 中，你使用冒泡排序对数组进行了排序。冒泡排序函数会反复比较数组中相邻的连续元素对，如果它们是降序排列，则交换它们。使用以下标题修改程序：

```
void bubbleSort(int* const array, int size)
```

该函数返回一个包含排序后元素的数组。

- **11.4 (偶数位置的和)** 编写两个重载函数，返回数组中偶数位置处值的和，使用以下标题：

```
int sumOfEven(const int* array, int size);
```

```
double sumOfEven(const double* array, int size);
```

编写一个测试程序，读取五个整数或 double 值，调用此函数，并显示偶数位置处值的和。

- **11.5 (查找最大元素)** 使用指针编写一个函数，查找整数数组中的最大元素。使用 {6, 7, 9, 10, 15, 3, 99, -21} 测试该函数。

- **11.6 (字符串中每个数字的出现次数)** 编写一个函数，使用以下标题统计字符串中每个数字的出现次数：

```
int* count(const string& s)
```

该函数统计数字在字符串中出现的次数。返回值是一个包含十个元素的数组，每个元素存储一个数字的计数。例如，执行 `int* counts = count("12203AB3")` 后，counts[0] 是 1，counts[1] 是 1，counts[2] 是 2，counts[3] 是 2。

编写一个 main 函数来显示 "SSN is 343 32 4545 and ID is 434 34 4323" 的计数。

将函数重新设计为通过参数传递 counts 数组，如下所示：

```
void count(const string& s, int counts[], int size)
```

其中 size 是 counts 数组的大小。在此示例中，它是 10。

- **11.7 (商业：ATM 机)** 使用在编程练习 9.3 中创建的 Account 类来模拟 ATM 机。在一个数组中创建 10 个账户，id 为 0、1、..., 9，初始余额为 $100。系统提示用户输入 id。如果输入的 id 不正确，要求用户输入正确的 id。一旦 id 被接受，将显示主菜单，如示例运行所示。您可以输入选择 1 以查看当前余额，2 以取款，3 以存款，4 以退出主菜单。退出后，系统将再次提示输入 id。因此，系统一旦启动，将不会停止。

```
Enter an id: 4 [Enter]
Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 1 [Enter]
The balance is 100.0

Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 2 [Enter]
Enter an amount to withdraw: 3 [Enter]

Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 1 [Enter]
The balance is 97.0

Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 3 [Enter]
Enter an amount to deposit: 10 [Enter]

Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 1 [Enter]
The balance is 107.0

Main menu
1: check balance
2: withdraw
3: deposit
4: exit
Enter a choice: 4 [Enter]
Enter an id:
```

### *11.8 (几何：Circle2D 类)

定义 Circle2D 类，该类包含：

- 名为 x 和 y 的两个 double 数据字段，用于指定圆的中心，带有常量 get 函数。
- 一个 double 数据字段 radius，带有常量 get 函数。
- 一个无参构造函数，创建一个默认圆，(x, y) 为 (0, 0)，半径为 1。
- 一个构造函数，使用指定的 x、y 和半径创建一个圆。
- 一个常量函数 getArea()，返回圆的面积。
- 一个常量函数 getPerimeter()，返回圆的周长。
- 一个常量函数 contains(double x, double y)，如果指定的点 (x, y) 在此圆内，则返回 true。参见图 11.8a。
- 一个常量函数 contains(const Circle2D& circle)，如果指定的圆在此圆内，则返回 true。参见图 11.8b。
- 一个常量函数 overlaps(const Circle2D& circle)，如果指定的圆与此圆重叠，则返回 true。参见图 11.8c。

