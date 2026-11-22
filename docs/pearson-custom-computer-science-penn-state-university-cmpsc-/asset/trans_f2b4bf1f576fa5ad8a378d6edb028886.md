

## 程序 15（续）

```
int main()
{
    int *numbers = nullptr; // To point to the numbers
    // Get an array of five random numbers.
    numbers = getRandomNumbers(5);
    // Display the numbers.
    for (int count = 0; count < 5; count++)
        cout << numbers[count] << endl;
    // Free the memory.
    delete [] numbers;
    numbers = 0;
    return 0;
}
//****************************************************************
// The getRandomNumbers function returns a pointer *
// to an array of random integers. The parameter *
// indicates the number of numbers requested. *
//****************************************************************
int *getRandomNumbers(int num)
{
    int *arr = nullptr; // Array to hold the numbers
    // Return a null pointer if num is zero or negative.
    if (num <= 0)
        return nullptr;
    // Dynamically allocate the array.
    arr = new int[num];
    // Seed the random number generator by passing
    // the return value of time(0) to srand.
    srand(time(0));
    // Populate the array with random numbers.
    for (int count = 0; count < num; count++)
        arr[count] = rand();
    // Return a pointer to the array.
    return arr;
}
```

### 程序输出

2712
9656
24493
12483
7633

## 聚光灯下：

假设你正在开发一个处理整数数组的程序，并且发现你经常需要复制数组。与其每次需要时都重写数组复制代码，不如编写一个函数，该函数接受数组及其大小作为参数，创建一个参数数组的副本作为新数组，并返回指向新数组的指针。该函数的工作方式如下：

- 接受数组及其大小作为参数。
- 动态分配一个与参数数组大小相同的新数组。
- 将参数数组的元素复制到新数组。
- 返回指向新数组的指针。

## 程序 16

```
// This program uses a function to duplicate
// an int array of any size.
#include <iostream>
using namespace std;

// Function prototype
int *duplicateArray(const int *, int);
void displayArray(const int[], int);

int main()
{
   // Define constants for the array sizes.
   const int SIZE1 = 5, SIZE2 = 7, SIZE3 = 10;

   // Define three arrays of different sizes.
   int array1[SIZE1] = { 100, 200, 300, 400, 500 };
   int array2[SIZE2] = { 10, 20, 30, 40, 50, 60, 70 };
   int array3[SIZE3] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

   // Define three pointers for the duplicate arrays.
   int *dup1 = nullptr, *dup2 = nullptr, *dup3 = nullptr;

   // Duplicate the arrays.
   dup1 = duplicateArray(array1, SIZE1);
   dup2 = duplicateArray(array2, SIZE2);
   dup3 = duplicateArray(array3, SIZE3);

   // Display the original arrays.
   cout << "Here are the original array contents:\n";
   displayArray(array1, SIZE1);
   displayArray(array2, SIZE2);
   displayArray(array3, SIZE3);

   // Display the new arrays.
   (program continues)
```

## 程序 16（续）

```
cout << "\nHere are the duplicate arrays: \n";
displayArray(dup1, SIZE1);
displayArray(dup2, SIZE2);
displayArray(dup3, SIZE3);

// Free the dynamically allocated memory and
// set the pointers to 0.
delete [] dup1;
delete [] dup2;
delete [] dup3;
dup1 = nullptr;
dup2 = nullptr;
dup3 = nullptr;

return 0;
}
```

```
//************************************************************
// The duplicateArray function accepts an int array *
// and an int that indicates the array's size. The *
// function creates a new array that is a duplicate *
// of the argument array and returns a pointer to *
// the new array. If an invalid size is passed the *
// function returns a null pointer. *
//************************************************************
```

```
int *duplicateArray(const int *arr, int size)
{
   int *newArray = nullptr;

   // Validate the size. If 0 or a negative
   // number was passed, return a null pointer.
   if (size <= 0)
      return nullptr;

   // Allocate a new array.
   newArray = new int[size];

   // Copy the array's contents to the
   // new array.
   for (int index = 0; index < size; index++)
      newArray[index] = arr[index];

   // Return a pointer to the new array.
   return newArray;
}
```

```
//************************************************************
// The displayArray function accepts an int array *
// and its size as arguments and displays the *
// contents of the array. *
//************************************************************
```

```
void displayArray(const int arr[], int size)
{
   for (int index = 0; index < size; index++)
      cout << arr[index] << " ";
   cout << endl;
}
```

### 程序输出

以下是原始数组内容：
100 200 300 400 500
10 20 30 40 50 60 70
1 2 3 4 5 6 7 8 9 10
以下是副本数组：
100 200 300 400 500
10 20 30 40 50 60 70
1 2 3 4 5 6 7 8 9 10

duplicateArray 函数出现在第 59 行至第 78 行。第 65 行至第 66 行的 if 语句验证 size 是否包含有效的数组大小。如果 size 小于或等于 0，函数会立即返回 nullptr 以指示传递了无效大小。
第 69 行分配一个新数组并将其地址赋给 newArray 指针。然后，第 73 行至第 74 行的循环将 arr 参数的元素复制到新数组。然后，第 77 行的 return 语句返回指向新数组的指针。

## 检查点

- 9. 假设 arr 是一个 int 数组，以下每个程序段将显示 "True" 还是 "False"？
  - A) if (arr < &arr[1])
     cout << "True";
     else
     cout << "False";
  - B) if (&arr[4] < &arr[1])
     cout << "True";
     else
     cout << "False";
  - C) if (arr == &arr[2])
     cout << "True";
     else
     cout << "False";
  - D) if (arr == &arr[0])
     cout << "True";
     else
     cout << "False";

- 10. 给出调用以下函数的正确示例：

```
void makeNegative(int *val)
{
   if (*val > 0)
      *val = -(*val);
}
```

- 11. 完成以下程序骨架。完成后，程序将提示用户输入一个长度（英寸），将该值转换为厘米并显示结果。你需要编写 convert 函数。（注意：1 英寸 = 2.54 厘米。不要修改 main 函数。）

```
#include <iostream>
#include <iomanip>
using namespace std;
// Write your function prototype here.
int main()
{
    double measurement;
    cout << "Enter a length in inches, and I will convert\n";
    cout << "it to centimeters: ";
    cin >> measurement;
    convert(measurement);
    cout << fixed << setprecision(4);
    cout << "Value in centimeters: " << measurement << endl;
    return 0;
}
// Write the function convert here.
```

- 12. 查看以下数组定义：

```
const int numbers[SIZE] = { 18, 17, 12, 14 };
```

假设我们想以以下方式将数组传递给 processArray 函数：

```
processArray(numbers, SIZE);
```

以下哪个函数头是 processArray 函数的正确定义？

- A) void processArray(const int *arr, int size)
- B) void processArray(int * const arr, int size)

- 13. 假设 ip 是一个指向 int 的指针。编写一条语句，动态分配一个整数变量并将其地址存储在 ip 中。编写一条语句，释放你在上面编写的语句中分配的内存。

- 14. 假设 ip 是一个指向 int 的指针。然后，编写一条语句，动态分配一个包含 500 个整数的数组并将其地址存储在 ip 中。编写一条语句，释放你刚才编写的语句中分配的内存。

- 15. 什么是空指针？

- 16. 给出一个正确返回指针的函数示例。

- 17. 给出一个错误返回指针的函数示例。

## 10 使用智能指针避免内存泄漏

**概念：** C++ 11 引入了智能指针，这类对象的工作方式类似于指针，但能够自动删除不再使用的动态分配内存。

在 C++ 11 中，你可以使用智能指针来动态分配内存，并在使用完毕后无需担心删除内存。当内存不再被使用时，智能指针会自动删除一块动态分配的内存。这有助于防止发生内存泄漏。

C++ 11 提供了三种智能指针：unique_ptr、shared_ptr 和 weak_ptr。要使用任何智能指针，必须使用以下指令 #include 内存头文件：

```
#include <memory>
```

在本教材中，我们介绍 unique_ptr。定义 unique_ptr 的语法与定义普通指针的语法略有不同。以下是一个示例：

```
unique_ptr<int> ptr( new int );
```

该语句定义了一个名为 ptr 的 unique_ptr，它指向一个动态分配的 int。关于该语句的一些细节如下：

- unique_ptr 后面紧跟的 <int> 表示法指示该指针可以指向一个 int。
- 指针的名称是 ptr。
- 括号内的表达式 new int 分配一块用于存储 int 的内存。该内存块的地址将被赋给 ptr 指针。

### 图 12

![](img/ea048bc65e8ee21d98a0fbb890f80641_536_0.png)

定义 unique_ptr 后，你可以像使用普通指针一样使用它。程序 17 演示了这一点。

