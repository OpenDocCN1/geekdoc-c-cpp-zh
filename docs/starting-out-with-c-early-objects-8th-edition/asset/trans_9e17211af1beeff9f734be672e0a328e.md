

防止在指针上意外再次调用 delete 时发生错误。delete 运算符在用于空指针时设计为无效。

## 10.10 侧重软件工程：从函数返回指针

概念：函数可以返回指针，但你必须确保指针引用的项目仍然存在。

函数为对象动态分配存储空间、用数据填充对象并返回其地址通常很有用。考虑一个函数，对于给定的正整数 n，它返回前 n 个整数平方的序列。例如，如果将值 4 传递给该函数，它将返回一个数组，其元素为 1、4、9 和 16。

调用时，该函数分配给定大小的数组，将数组元素设置为所需值，并返回数组基址。

```
int *squares(int n)
{
    // Allocate an array of size n
    int *sqarray = new int[n];

    // Fill the array with squares
    for (int k = 0; k < n; k++)
        sqarray[k] = (k+1) * (k+1);

    // Return base address of allocated array
    return sqarray;
}
```

程序 10-15 显示了另一个示例。该程序包含一个函数，该函数返回指向随机数数组的指针。该函数接受一个整数 size，动态分配给定大小的数组，然后用随机值填充数组。该函数使用系统时钟为随机数生成器播种。请注意，包含随机数的数组仅在 main 函数使用完它后才被删除。

### 程序 10-15

```
1 // This program demonstrates a function that returns
2 // a pointer.
3 #include <iostream>
4 #include <cstdlib>   // For rand and srand
5 #include <ctime>   // For the time function
6 using namespace std;
7
8 // Function prototype
9 int *getRandomNumbers(int);
10
```

### 程序 10-15（续）

```
int main()
{
    int *numbers; // To point to the numbers

    // Get an array of five random numbers
    numbers = getRandomNumbers(5);

    // Display the numbers
    for (int count = 0; count < 5; count++)
        cout << numbers[count] << endl;

    // Free the memory
    delete [] numbers;
    numbers = 0;
    return 0;
}

******************************************************************
// The getRandomNumbers function returns a pointer *
// to an array of random integers. The parameter *
// indicates the number of numbers requested. *
******************************************************************
int *getRandomNumbers(int size)
{
    int *array; // Array to hold the numbers

    // Return null if size is zero or negative
    if (size <= 0)
        return NULL;

    // Dynamically allocate the array
    array = new int[size];

    // Seed the random number generator by passing
    // the return value of time(0) to srand
    srand( time(0) );

    // Populate the array with random numbers
    for (int count = 0; count < size; count++)
        array[count] = rand();

    // Return a pointer to the array
    return array;
}
```

### 程序输出，示例输入以粗体显示

```
2712
9656
24493
12483
7633
```

函数可以安全地返回指向尚未删除的动态分配存储的指针。相比之下，函数不应返回指向局部变量的指针，因为此类变量的存储在返回时会自动释放。考虑以下函数，它返回局部数组的地址：

```
int *errSquares(int n)
{
    // Assume n is less than 100, use local array
    int array[100];

    // Fill the array with squares
    for (int k = 0; k < n; k++)
        array[k] = (k+1) * (k+1);

    // Return base address of local array
    return array;
}
```

诸如

```
int * arr = errSquares(5);
```

的调用将返回已释放的数组的地址。尝试访问此类数组的元素，如

```
cout << arr[0];
```

将导致引用不存在的存储并引起错误。

> 注意：静态局部变量的存储在返回时不会被释放，因此返回指向此类变量的指针的函数不会触发我们在此讨论的那种错误。然而，此类函数可能会引起其他类型的错误，其讨论超出了本书的范围。

## 检查点

10.9 假设 array 是 int 数组，以下哪些程序段将显示“True”，哪些将显示“False”？

- A) if (array < &array[1])
    cout << "True";
    else
    cout << "False";
  
- B) if (&array[4] < &array[1])
    cout << "True";
    else
    cout << "False";
  
- C) if (array != &array[2])
    cout << "True";
    else
    cout << "False";
  
- D) if (array != &array[0])
    cout << "True";
    else
    cout << "False";

10.10 给出调用以下函数的正确示例，以对变量 int num = 7 取负；

```
void makeNegative(int *val)
{
    if (*val > 0)
        *val = -(*val);
}
```

10.11 完成以下程序骨架。完成后，程序应提示用户输入长度（英寸），将该值转换为厘米，并显示结果。你需要编写函数 convert。（注：1 英寸 = 2.54 厘米。不要修改函数 main。）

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
    convert(&measurement);
    cout << setprecision(4);
    cout << fixed << showpoint;
    cout << "Value in centimeters: " << measurement << endl;
    return 0;
}
//
// Write the function convert here.
//
```

10.12 查看以下数组定义：

```
const int numbers[SIZE] = { 18, 17, 12, 14 };
```

假设我们想以以下方式将数组传递给函数 processArray：

```
processArray(numbers, SIZE);
```

以下哪个函数头是 processArray 函数的正确头？

- A) void processArray(const int *array, int size)
- B) void processArray(int * const array, int size)

10.13 假设 ip 是指向 int 的指针。编写一条语句，动态分配一个整数变量并将其地址存储在 ip 中，然后编写一条语句释放你刚才编写的语句所分配的内存。

10.14 假设 ip 是指向 int 的指针。编写一条语句，动态分配一个包含 500 个整数的数组并将其地址存储在 ip 中，然后编写一条语句释放你刚才编写的语句所分配的内存。

10.15 什么是空指针？
10.16 给出一个正确返回指针的函数示例。
10.17 给出一个错误返回指针的函数示例。

## 10.11 指向类对象和结构的指针

概念：指针和动态内存分配可用于类对象和结构。

声明指向类的指针与声明任何其他指针类型相同。例如，如果 Rectangle 定义为

```
class Rectangle
{
    int width, height;
};
```

你可以通过编写以下内容声明指向 Rectangle 的指针并创建 Rectangle 对象：

```
Rectangle *pRect; // Pointer to Rectangle
Rectangle rect; // Rectangle object
```

你可以按如下方式将 rect 的地址赋给 pRect：

```
pRect = &rect;
```

现在假设你想通过指针 pRect 访问 Rectangle 对象的成员。因为 *pRect 只是访问 rect 的另一种方式，你可能会认为表达式

```
*pRect.width
```

将访问 rect.width，但事实并非如此。原因是点选择器的优先级高于 * 运算符，因此 *pRect.width 等同于 *(pRect.width)。最后这个表达式是一个类型错误。要正确使用，必须使用括号强制先应用间接运算符 *，如下所示：

```
(*pRect).width
```

以下语句将正确地将矩形的尺寸设置为 10 和 20。

```
(*pRect).width = 10;
(*pRect).height = 20;
```

通过指针访问类对象成员时，括号、间接运算符和点选择器的组合使用可能会导致难以阅读的表达式。为了解决这个问题，C++ 提供了结构指针运算符 ->，用于通过指针访问类对象的成员。它由一个连字符 – 和一个大于号 > 紧挨着写成，看起来像一个箭头。使用此运算符，你可以通过以下语句设置矩形的尺寸：

```
pRect->width = 10;
pRect->height = 20;
```

