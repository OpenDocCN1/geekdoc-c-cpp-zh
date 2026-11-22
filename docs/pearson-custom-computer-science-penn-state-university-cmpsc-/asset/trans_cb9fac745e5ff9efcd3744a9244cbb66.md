

## 整个程序

程序 19 显示了整个程序的源代码。

## 程序 19

```cpp
// This program shows the donations made to the United Cause
// by the employees of CK Graphics, Inc. It displays
// the donations in order from lowest to highest.
// and in the original order they were received.
#include <iostream>
using namespace std;

// Function prototypes
void arrSelectSort(int *[], int);
void showArray(const int [], int);
void showArrPtr(int *[], int);

int main()
{
   const int NUM_DONATIONS = 15; // Number of donations

   // An array containing the donation amounts.
   int donations[NUM_DONATIONS] = { 5, 100, 5, 25, 10,
                                    5, 25, 5, 5, 100,
                                    10, 15, 10, 5, 10 };

   // An array of pointers to int.
   int *arrPtr[NUM_DONATIONS] = { nullptr, nullptr, nullptr, nullptr, nullptr,
                                  nullptr, nullptr, nullptr, nullptr, nullptr,
                                  nullptr, nullptr, nullptr, nullptr, nullptr };

   // Each element of arrPtr is a pointer to int. Make each
   // element point to an element in the donations array.
   for (int count = 0; count < NUM_DONATIONS; count++)
      arrPtr[count] = donations[count];

   // Sort the elements of the array of pointers.
   arrSelectSort(arrPtr, NUM_DONATIONS);

   // Display the donations using the array of pointers. This
   // will display them in sorted order.
   cout << "The donations, sorted in ascending order are: \n";
   showArrPtr(arrPtr, NUM_DONATIONS);

   // Display the donations in their original order.
   cout << "The donations, in their original order are: \n";
   showArray(donations, NUM_DONATIONS);
   return 0;
}
```

## 程序 19（续）

```cpp
//******************************************************************
// Definition of function arrSelectSort.
// This function performs an ascending order selection sort on *
// arr, which is an array of pointers. Each element of array *
// points to an element of a second array. After the sort, *
// arr will point to the elements of the second array in *
// ascending order. *
//******************************************************************

void arrSelectSort(int *arr[], int size)
{
   int startScan, minIndex;
   int *minElem;

   for (startScan = 0; startScan < (size - 1); startScan++)
   {
      minIndex = startScan;
      minElem = arr[startScan];
      for (index = startScan + 1; index < size; index++)
      {
         if (*(arr[index]) < *minElem)
         {
            minElem = arr[index];
            minIndex = index;
         }
      }
      arr[minIndex] = arr[startScan];
      arr[startScan] = minElem;
   }
}

//******************************************************************
// Definition of function showArray.
// This function displays the contents of arr. size is the *
// number of elements. *
//******************************************************************

void showArray(const int arr[], int size)
{
   for (int count = 0; count < size; count++)
      cout << arr[count] << " ";
   cout << endl;
}

//******************************************************************
// Definition of function showArrPtr.
// This function displays the contents of the array pointed to *
// by arr. size is the number of elements. *
//******************************************************************
```

```cpp
void showArrPtr(int *arr[], int size)
{
    for (int count = 0; count < size; count++)
        cout << *(arr[count]) << " ";
    cout << endl;
}
```

## 程序输出

按升序排列的捐款为：
5 5 5 5 5 10 10 10 10 15 25 25 100
按原始顺序的捐款为：
5 100 5 25 10 5 25 5 5 100 10 15 10 5 10

## 复习问题与练习

### 简答题

- 1. 间接运算符的作用是什么？
- 2. 查看以下代码。

  ```cpp
  int x = 7;
  int *ptr = &x;
  ```

  如果将表达式 *ptr 发送到 cout，将显示什么？如果将表达式 ptr 发送到 cout，会发生什么？
- 3. 到目前为止，你已经学习了 * 运算符的三种不同用途。它们是什么？
- 4. 指针上允许哪些数学运算？
- 5. 假设 ptr 是指向 int 的指针，当向 ptr 加 4 时会发生什么？
- 6. 查看以下数组定义。

  ```cpp
  int numbers[] = { 2, 4, 6, 8, 10 };
  ```

  以下语句将显示什么？

  ```cpp
  cout << *(numbers + 3) << endl;
  ```
- 7. new 运算符的用途是什么？
- 8. 当程序使用 new 运算符分配一块内存，但请求的内存量不可用时会发生什么？使用旧编译器编写的程序如何处理这种情况？
- 9. delete 运算符的用途是什么？
- 10. 在什么情况下可以从函数中成功返回指针？
- 11. 指向常量的指针和常量指针有什么区别？
- 12. 将指针参数声明为常量指针有哪两个优势？

### 填空题

- 13. 内存中的每个字节都被分配一个唯一的 __________。
- 14. __________ 运算符可用于确定变量的地址。
- 15. ______ 变量设计用于保存地址。
- 16. ______ 运算符可用于操作指针所指向的变量。
- 17. 数组名可用作 ______，反之亦然。
- 18. 在程序运行期间创建变量称为 ______。
- 19. ______ 运算符用于动态分配内存。
- 20. 在旧编译器下，如果 new 运算符无法分配请求的内存量，它将返回 ______。
- 21. 包含地址 0 的指针称为 ______ 指针。
- 22. 当程序使用完一块动态分配的内存后，应使用 ______ 运算符释放它。
- 23. 你只应将与 ______ 一起先前使用过的指针与 delete 配合使用。

### 算法工作台

- 24. 查看以下代码。

  ```cpp
  double value = 29.7;
  double *ptr = &value;
  ```

  编写一个使用 ptr 变量显示 value 变量内容的 cout 语句。
- 25. 查看以下数组定义。

  ```cpp
  int set[10];
  ```

  编写一条使用指针表示法将值 99 存储在 set[7] 中的语句；
- 26. 编写代码，动态分配一个包含 20 个整数的数组，然后使用循环允许用户为数组的每个元素输入值。
- 27. 假设 tempNumbers 是指向动态分配数组的指针。编写代码释放数组使用的内存。
- 28. 查看以下函数定义。

  ```cpp
  void getNumber(int &n)
  {
      cout << "Enter a number: ";
      cin >> n;
  }
  ```

  在这个函数中，参数 n 是引用变量。重写该函数，使 n 成为指针。
- 29. 编写 ptr 的定义，它是指向常量 int 的指针。
- 30. 编写 ptr 的定义，它是指向 int 的常量指针。

### 判断题

- 31. T F 内存中的每个字节都被分配一个唯一地址。
- 32. T F * 运算符用于获取变量的地址。
- 33. T F 指针变量设计用于保存地址。
- 34. T F & 符号称为间接运算符。
- 35. T F * 运算符解引用指针。
- 36. T F 当间接运算符与指针变量一起使用时，你实际上是在操作指针所指向的值。
- 37. T F 数组名不能使用间接运算符进行解引用。
- 38. T F 当向指针添加一个值时，你实际上是在添加该数乘以指针引用的数据类型大小。
- 39. T F 将数组的地址赋给指针时不需要地址运算符。
- 40. T F 你可以更改数组名所指向的地址。
- 41. T F 任何数学运算（包括乘法和除法）都可以在指针上执行。
- 42. T F 指针可以使用关系运算符进行比较。
- 43. T F 当用作函数参数时，引用变量比指针更容易使用。
- 44. T F new 运算符动态分配内存。
- 45. T F 未初始化的指针变量称为空指针。
- 46. T F 地址 0 通常被认为不可用。
- 47. T F 在将指针与 delete 运算符一起使用时，不需要该指针之前已与 new 运算符一起使用。

### 查找错误

以下每个定义和程序段都有错误。尽可能找出尽多的错误。

- 48. int ptr* = nullptr;
- 49. int x, *ptr = nullptr;
    6x = ptr;
- 50. int x, *ptr = nullptr;
    *ptr = 4x;
- 51. int x, *ptr = nullptr;
    ptr = 4x;
    ptr = 100; // 将 100 存储在 x 中
    cout << x << endl;
- 52. int numbers[] = {10, 20, 30, 40, 50};
    cout << "数组中的第三个元素是 ";
    cout << numbers + 3 << endl;
- 53. int values[20], *iptr = nullptr;
    iptr = values;
    iptr == 2;
- 54. float level;
    int ptr = &level;
- 55. int *iptr, ivalue;
    int ivalue;

