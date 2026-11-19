

```cpp
10     else
11     return value2;
12 }
13
14 int main()
15 {
16     cout << "Maximum between 1 and 3 is " << maxValue(1, 3) << endl;
17     cout << "Maximum between 1.5 and 0.3 is " << maxValue(1.5, 0.3) << endl;
18     cout << "Maximum between 'A' and 'N' is " << maxValue('A', 'N') << endl;
19     cout << "Maximum between \"ABC\" and \"ABC\" is "
20     << maxValue(string("ABC"), string("ABC")) << endl;
21     cout << "Maximum between \"NBC\" and \"ABC\" is "
22     << maxValue(string("NBC"), string("ABC")) << endl;
23
24     return 0;
25 }
```

1 和 3 之间的最大值是 3
1.5 和 0.3 之间的最大值是 1.5
'A' 和 'N' 之间的最大值是 N
NBC 和 ABC 之间的最大值是 NBC

- 12.1 对于列表 12.1 中的 `maxValue` 函数，您可以使用两个不同类型的参数调用它吗，例如 `maxValue(1, 1.5)`？
- 12.2 对于列表 12.1 中的 `maxValue` 函数，您可以使用两个字符串参数调用它吗，例如 `maxValue("ABC", "ABD")`？您可以使用两个圆参数调用它吗，例如 `maxValue(Circle(2), Circle(3))`？
- 12.3 `template<typename T>` 可以被 `template<class T>` 替换吗？
- 12.4 类型参数可以使用除关键字外的任何标识符命名吗？
- 12.5 类型参数可以是原始类型或对象类型吗？
- 12.6 以下代码有什么问题？

```cpp
#include <iostream>
#include <string>
using namespace std;
template<typename T>
T maxValue(T value1, T value2)
{
   int result;
   if (value1 > value2)
      result = value1;
   else
      result = value2;
   return result;
}

int main()
{
   cout << "Maximum between 1 and 3 is "
      << maxValue(1, 3) << endl;
   cout << "Maximum between 1.5 and 0.3 is "
      << maxValue(1.5, 0.3) << endl;
   cout << "Maximum between 'A' and 'N' is "
      << maxValue('A', 'N') << endl;
   cout << "Maximum between \"ABC,\" and \"ABD\" is "
   << maxValue("ABC", "ABD") << endl;

   return 0;
}
```

- 12.7 假设您按以下方式定义 maxValue 函数：

```cpp
template<typename T1, typename T2>
T1 maxValue(T1 value1, T2 value2)
{
if (value1 > value2)
return value1;
else
return value2;
}
```

调用 maxValue(1, 2.5)、maxValue(1.4, 2.5) 和 maxValue(1.5, 2) 的返回值分别是多少？

## 12.3 示例：泛型排序

本节定义一个泛型排序函数。

列表 7.11 SelectionSort.cpp 提供了一个对 double 值数组进行排序的函数。以下是该函数的副本：

```cpp
void selectionSort(double list[], int listSize)
{
for (int i = 0; i < listSize; i++)
{
// Find the minimum in the list[i..listSize-1]
double currentMin = list[i];
int currentMinIndex = i;

for (int j = i + 1; j < listSize; j++)
{
if (currentMin > list[j])
{
currentMin = list[j];
currentMinIndex = j;
}
}

// Swap list[i] with list[currentMinIndex] if necessary
if (currentMinIndex != i)
{
list[currentMinIndex] = list[i];
list[i] = currentMin;
}
}
}
```

很容易修改此函数，以编写用于排序 int 值、char 值、string 值等数组的新重载函数。您只需在两处（第 1 行和第 6 行）将单词 double 替换为 int、char 或 string 即可。

与其编写多个重载的排序函数，不如定义一个可用于任何类型的模板函数。列表 12.3 定义了一个对元素数组进行排序的泛型函数。

### 列表 12.3 GenericSort.cpp

```cpp
#include <iostream>
#include <string>
using namespace std;

template <typename T>
void sort(T list[], int listSize)
{
    for (int i = 0; i < listSize; i++)
    {
        // Find the minimum in the list[i..listSize-1]
        T currentMin = list[i];
        int currentMinIndex = i;

        for (int j = i + 1; j < listSize; j++)
        {
            if (currentMin > list[j])
            {
                currentMin = list[j];
                currentMinIndex = j;
            }
        }

        // Swap list[i] with list[currentMinIndex] if necessary;
        if (currentMinIndex != i)
        {
            list[currentMinIndex] = list[i];
            list[i] = currentMin;
        }
    }
}

template <typename T>
void printArray(const T list[], int listSize)
{
    for (int i = 0; i < listSize; i++)
    {
        cout << list[i] << " ";
    }
    cout << endl;
}

int main()
{
    int list1[] = {3, 5, 1, 0, 2, 8, 7};
    sort(list1, 7);
    printArray(list1, 7);

    double list2[] = {3.5, 0.5, 1.4, 0.4, 2.5, 1.8, 4.7};
    sort(list2, 7);
    printArray(list2, 7);

    string list3[] = {"Atlanta", "Denver", "Chicago", "Dallas"};
    sort(list3, 4);
    printArray(list3, 4);

    return 0;
}
```

0 1 2 3 5 7 8
0.4 0.5 1.4 1.8 2.5 3.5 4.7
亚特兰大 芝加哥 达拉斯 丹佛

本程序定义了两个模板函数。模板函数 sort（第 5–30 行）使用类型参数 T 来指定数组的元素类型。该函数与 selectionSort 函数相同，只是将参数 double 替换为泛型类型 T。

模板函数 printArray（第 32–40 行）使用类型参数 T 来指定数组的元素类型。该函数将数组中的所有元素显示到控制台。

main 函数调用 sort 函数对 int、double 和 string 值的数组进行排序（第 45、49、53 行），并调用 printArray 函数显示这些数组（第 46、50、54 行）。

> 提示
> 定义泛型函数时，最好先从非泛型函数开始，对其进行调试和测试，然后再将其转换为泛型函数。

- 12.8 假设您按以下方式定义 swap 函数：

```cpp
template<typename T>
void swap(T& var1, T& var2)
{
   T temp = var1;
   var1 = var2;
   var2 = temp;
}
```

以下代码有什么问题？

```cpp
int main()
{
   int v1 = 1;
   int v2 = 2;
   swap(v1, v2);
   double d1 = 1;
   double d2 = 2;
   swap(d1, d2);
   swap(v1, d2);
   swap(1, 2);
   return 0;
}
```

## 12.4 类模板

您可以为类定义泛型类型。

在前面的章节中，您为函数定义了带有类型参数的模板函数。您也可以为类定义带有类型参数的模板类。类型参数可以在类中出现常规类型的任何地方使用。

请回顾在第 10.9 节“案例研究：StackOfInteger 类”中定义的 StackOfIntegers 类，可用于创建 int 值的栈。以下是该类及其 UML 类图的副本，如图 12.1a 所示。

![](img/a3e51f581794c1a71fc8822a36605679_487_0.png)

图 12.1 Stack<T> 是 Stack 类的泛型版本。

```cpp
#ifndef STACK_H
#define STACK_H

class StackOfIntegers
{
public:
    StackOfIntegers();
    bool empty() const;
    int peek() const; // int type
    void push(int value); // int type
    int pop(); // int type
    int getSize() const; // int type

private:
    int elements[100];
    int size; // int type
};

StackOfIntegers::StackOfIntegers()
{
    size = 0;
}

bool StackOfIntegers::empty() const
{
    return size == 0;
}

int StackOfIntegers::peek() const
{
    return elements[size - 1];
}

void StackOfIntegers::push(int value)
{
    elements[size++] = value;
}

int StackOfIntegers::pop()
{
    return elements[--size];
}

int StackOfIntegers::getSize() const
{
    return size;
}

#endif
```

通过将前面代码中高亮的 `int` 替换为 `double`、`char` 或 `string`，您可以轻松修改此类以定义 `StackOfDouble`、`StackOfChar` 和 `StackOfString` 等类，用于表示 `double`、`char` 和 `string` 值的栈。但是，与其为这些类编写几乎相同的代码，不如定义一个可用于任何类型元素的模板类。图 12.1b 显示了新泛型 `Stack` 类的 UML 类图。列表 12.4 定义了一个用于存储泛型类型元素的泛型栈类。

### 列表 12.4 GenericStack.h

模板前缀

```cpp
#ifndef STACK_H
#define STACK_H

template<typename T>
class Stack
{
public:
  Stack();
  bool empty() const;
  T peek() const;
  void push(T value);
  T pop();
  int getSize() const;

private:
  T elements[100];
  int size;
};

template<typename T>
Stack<T>::Stack()
{
  size = 0;
}

template<typename T>
bool Stack<T>::empty() const
{
  return size == 0;
}

template<typename T>
T Stack<T>::peek() const
{
  return elements[size - 1];
}

template<typename T>
void Stack<T>::push(T value)
{
  elements[size++] = value;
}
```

类型参数

类型参数

函数模板

函数模板

函数模板

