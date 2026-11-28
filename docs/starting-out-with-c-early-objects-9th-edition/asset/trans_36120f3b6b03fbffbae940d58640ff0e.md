

C++ 库提供了若干数据类型和函数，可用于确定当前日历时间。按照惯例，许多计算机以自某个时间点以来经过的秒数来标记日历时间，这个时间点在计算机科学家中被称为 *纪元*。如果你想知道，纪元是 1970 年 1 月 1 日午夜。

C++ 数据类型 `time_t` 用于表示自纪元以来的秒数。库函数

```cpp
time_t time (time_t * epSecs);
```

将指向将保存表示当前时间的值的 `time_t` 对象的指针作为参数。程序 10-20 说明了此函数的用法。

## 程序 10-20

```cpp
// This program illustrates the use of the time function.
#include <iostream>
#include <ctime> // Needed to use the time functions and types
using namespace std;

int main()
{
   time_t epSeconds;
   time(&epSeconds);
   cout << "The number of seconds since the epoch is "
        << epSeconds << endl;
   return 0;
}
```

### 程序输出

The number of seconds since the epoch is 1247930628

有些冗余的是，存储在参数 epSecs 中的值也由 time 函数返回。这允许程序员为 time() 的参数传递 NULL，并改用返回值。以下程序与程序 10-20 等效。

## 程序 10-21

```cpp
// This program illustrates the use of the time function.
#include <iostream>
#include <ctime> // Needed to use the time functions and types
using namespace std;

int main()
{
   time_t epSeconds;
   epSeconds = time(NULL);
   cout << "Number of seconds since the epoch is "
        << epSeconds << endl;
   return 0;
}
```

### 程序输出

Number of seconds since the epoch is 1247930807

尽管 time() 很有用，但它无法解决所有与时间相关的问题。首先，冈萨雷斯教授更希望按以下形式陈述按时间顺序的时间：

2016 年 6 月 10 日，星期五，下午 4:29

而不是自纪元以来的那么多秒。其次，她希望程序考虑时区差异，并始终给出正确的本地时间。C++ 函数

```cpp
tm * localtime(const time_t *eps)
```

正是所需的：它接受一个 time_t 值，将其转换为 tm 类型的结构，并返回该结构的地址。tm 的成员是整数，其含义如下所示：

- int tm_min; // 小时后的分钟数 (0..59)
- int tm_hour; // 午夜后的小时数 (0..23)
- int tm_mday; // 月份中的日期 (1..31)
- int tm_mon; // 自一月以来的月份 (0..11)
- int tm_year; // 自 1900 年以来的年份
- int tm_wday; // 星期几 (星期日=0，星期一=1，.. 星期六=6)

以下是如何结合使用 time() 和 localtime() 来打印当前月份编号的示例：

```cpp
time_t epsSecs; // Seconds since epoch
tm *pCalendarTime = nullptr; // Pointer to calendar time
// Get seconds since epoch
epsSecs = time(NULL);
// Convert to local time
pCalendarTime = localtime(&epsSecs);
// Print number of current month
cout << pCalendarTime->tm_mon;
```

以下程序确定并打印其执行时间的星期几、月份和年份：

## 程序 10-22

```cpp
// This program prints "today's" date
#include <iostream>
#include <ctime>
#include <string>
using namespace std;
int main()
{
 time_t epSeconds; // Seconds since epoch
 tm *pCalendarTime = nullptr; // Pointer to calendar time
 // Array of weekday names
 string wDay[] = {"Sunday", "Monday", "Tuesday", "Wednesday",
 "Thursday", "Friday", "Saturday"};
 // Array of month names
 string month[] = {"January", "February", "March", "April",
 "May", "June", "July", "August", "September",
 "October", "November", "December"
};
```

## 程序 10-22（续）

```cpp
21 epSeconds = time(NULL); // Seconds since epoch
22 pCalendarTime = localtime(&epSeconds); // Convert to local time
23
24 // Print day of month and day of week
25 cout << "Today is " << wDay[pCalendarTime->tm_wday]
26 << " " << month[pCalendarTime->tm_mon]
27 << " " << pCalendarTime->tm_mday
28 << ". " << 1900 + pCalendarTime->tm_year << endl;
29
30 return 0;
31 }
```

### 程序输出

今天是 2016 年 9 月 23 日，星期五

## 复习问题与练习

### 填空题与简答题

- 1. 内存中的每个字节都被分配一个唯一的 ______。
- 2. 可以使用 ______ 运算符来确定变量的地址。
- 3. ______ 变量设计用于保存地址。
- 4. 可以使用 ______ 运算符来操作指针所指向的变量。
- 5. 数组名可以用作 ______，反之亦然。
- 6. 在程序运行期间创建变量称为 ______。
- 7. ______ 运算符用于动态分配内存。
- 8. 如果 new 运算符无法分配请求的内存量，它会抛出 ______。
- 9. 包含地址 0 的指针称为 ______ 指针。
- 10. 当程序使用完一块动态分配的内存后，应使用 ______ 运算符将其释放。
- 11. 应仅使用 delete 运算符来释放使用 ______ 运算符动态获取的内存。
- 12. 间接运算符有什么作用？
- 13. 查看以下代码。
  
  ```cpp
  int x = 7;
  int *ptr = &x;
  ```
  
  如果将表达式 *ptr 发送到 cout，将显示什么？如果将表达式 ptr 发送到 cout，会发生什么？
- 14. 说出 C++ 运算符 * 的两种不同用途。
- 15. 哪些算术运算可以应用于指针？
- 16. 假设 ptr 是指向 int 的指针，向其加 4 时会发生什么？

- 17. 查看以下数组定义。
  
  ```cpp
  int numbers [] = {2, 4, 6, 8, 10};
  ```
  
  以下语句将显示什么？
  
  ```cpp
  cout << *(numbers + 3) << endl;
  ```

- 18. new 运算符的用途是什么？
- 19. 当程序使用 new 运算符分配一块内存，但请求的内存量不可用时会发生什么？使用较旧编译器编写的程序如何处理这种情况？
- 20. 在什么情况下可以从函数中成功返回指针？
- 21. delete 运算符的用途是什么？
- 22. 指向常量的指针和常量指针有什么区别？
- 23. 显示定义变量 ptr 的 C++ 代码，该变量是指向常量 int 的指针。
- 24. 显示定义变量 ptr 的 C++ 代码，该变量是指向 int 的常量指针。
- 25. 智能指针与常规指针有何不同？
- 26. 使用智能指针的程序需要包含的头文件名称是什么？
- 27. 当管理对象的 unique_ptr 被赋值为 nullptr 时会发生什么？
- 28. unique_ptr 类的 get() 方法有什么作用？
- 29. 允许多个指针拥有同一对象的智能指针类的名称是什么？
- 30. 列出三种在原始指针上允许但在 unique_ptr 对象上不允许的不同操作。
- 31. 为什么程序员在创建共享指针时应优先使用 make_shared 函数？
- 32. 如果程序中有以下声明，可能会出现什么问题？
  
  ```cpp
  shared_ptr<double> [] > sDPtr;
  ```

## C++ 语言元素

- 33. 考虑函数
  
  ```cpp
  void change(int *p)
  {
      *p = 20;
  }
  ```
  
  显示如何调用 change 函数，使其将整数变量
  
  ```cpp
  int i;
  ```
  
  设置为 20。

- 34. 考虑函数
  
  ```cpp
  void modify(int & x)
  {
    x = 10;
  }
  ```
  
  显示如何调用 modify 函数，使其将整数
  
  ```cpp
  int i;
  ```
  
  设置为 10。

## 算法工作台

- 35. 编写一个原型为
  
  ```cpp
  void exchange(int *p, int *q);
  ```
  
  的函数，该函数接受两个指向整数变量的指针并交换这些变量中的值。

- 36. 编写一个函数
  
  ```cpp
  void switchEnds(int *array, int size);
  ```
  
  该函数接收数组开头的地址和数组的大小。该函数交换数组第一个和最后一个条目中的值。

## 预测输出

- 37. 给定变量初始化
  
  ```cpp
  int a[5] = {0, 10, 20, 30, 40};
  int k = 3;
  int *p = a + 1;
  ```
  
  确定以下每条语句的输出：
  
  - A) cout << a[k];
  - B) cout << *(a + k);
  - C) cout << *a;
  - D) cout << a[*a];
  - E) cout << a[*a + 2];
  - F) cout << *p;
  - G) cout << p[0];
  - H) cout << p[1];

## 查找错误

- 38. 以下每个声明和程序段都有错误。尽可能找出多个错误。
  
  - A) int ptr*;
  - B) int x, *ptr;
     &x = ptr;
  - C) int x, *ptr;
     *ptr = &x;

