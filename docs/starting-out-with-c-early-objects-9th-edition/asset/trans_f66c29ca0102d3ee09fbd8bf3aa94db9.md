

## 9.4 对对象数组进行排序

### 程序 9-5（续）

```cpp
void showArray(const int array[], int size)
{
   for (int count = 0; count < size; count++)
      cout << array[count] << " ";
   cout << endl;
}
```

### 程序输出

```
The unsorted values are
5 7 2 8 9 1
The sorted values are
1 2 5 7 8 9
```

### 检查点

- 9.5 判断题：任何排序都可以修改为按升序或降序排列。
- 9.6 在冒泡排序中，需要修改哪一行代码才能使其按降序而非升序排序？修改后的行应如何编写？
- 9.7 冒泡排序一趟之后，哪个值是有序的？
- 9.8 选择排序一趟之后，哪个值是有序的？
- 9.9 哪种排序通常需要交换的数据值更少，冒泡排序还是选择排序？

**概念：** 排序算法也可用于对对象或结构体数组中的元素进行排序。

程序 9-4 和 9-5 说明了如何使用冒泡排序和选择排序对整数数组进行排序。这些排序同样可以用于对任何其他数据类型的数组元素进行排序。程序 9-6 使用冒泡排序对 Inventory 对象进行排序，使用的是本章前面介绍的 Inventory 类。在对对象或结构体进行排序时，必须决定按哪个数据项进行排序。例如，我们可以按 itemCode、description 或 price 对 Inventory 对象进行排序。要判断两个元素是否顺序错误并应交换，我们只比较正在排序的数据成员中的值。*仅*比较这些值。但是，如果发现两个数组元素顺序错误，我们会交换*整个*两个元素。程序 9-6 对此进行了说明。

### 程序 9-6

```cpp
// This program uses bubble sort to sort an array of objects.
// It places Inventory objects in ascending order by their itemCode.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// Inventory class declaration
class Inventory
{
   private:
      string itemCode;
      string description;
      double price;

   public:
      Inventory() // Default constructor
      { itemCode = "XXX"; description = " "; price = 0.0; }

      Inventory(string c, string d, double p) // 3 argument constructor
      { itemCode = c;
        description = d;
        price = p;
      }

   // Add methods setCode, setDescription, and setPrice here.

   // Get functions to retrieve member variable values
   string getCode() const
   { string code = itemCode;
     return code;
   }

   string getDescription() const
   { string d = description;
     return d;
   }

   double getPrice() const
   { return price;
   }
}; // End Inventory class declaration

// Program that uses the Inventory class

// Function prototype
void displayInventory(const Inventory[], int);
void bubbleSort(Inventory[], int);
(program continues)
```

### 程序 9-6（续）

```cpp
/********************************************************************
 * main
 ********************************************************************/
int main()
{
 const int SIZE = 6;

 // Create and initialize the array of Inventory objects
 Inventory silverware[SIZE] = { Inventory("S15", "soup spoon", 2.35),
 Inventory("S12", "teaspoon", 2.19),
 Inventory("F15", "dinner fork", 3.19),
 Inventory("F09", "salad fork", 2.25),
 Inventory("K33", "knife", 2.35),
 Inventory("K41", "steak knife", 4.15) };

 // Display the inventory
 cout << "Here is the original data\n";
 displayInventory(silverware, SIZE);

 // Sort the objects by their itemCode
 bubbleSort(silverware, SIZE);

 // Display the inventory again
 cout << "\nHere is the sorted data\n";
 displayInventory(silverware, SIZE);

 return 0;
} // End main

/********************************************************************
 * displayInventory
 * This function displays the entire array.
 ********************************************************************/
void displayInventory(const Inventory object[], int size)
{
 for (int index = 0; index < size; index++)
 {
 cout << setw(5) << left << object[index].getCode()
 << setw(13) << left << object[index].getDescription()
 << "$" << right << object[index].getPrice() << endl;
 }
} // End displayInventory

/********************************************************************
 * bubbleSort
 * This function performs a bubble sort on Inventory
 * objects, arranging them in ascending itemCode order.
 ********************************************************************/
void bubbleSort(Inventory array[], int size)
{
 Inventory temp; // Holds an Inventory object
 bool swap;
```

### 程序 9-6（续）

```cpp
   do
   {
       swap = false;
       for (int count = 0; count < (size - 1); count++)
       {
           if (array[count].getCode() > array[count + 1].getCode())
           {
               temp = array[count];
               array[count] = array[count + 1];
               array[count + 1] = temp;
               swap = true;
           }
       } while (swap);
   } // End bubbleSort
```

### 程序输出

```
Here is the original data
S15 soup spoon $2.35
S12 teaspoon $2.19
F15 dinner fork $3.19
F09 salad fork $2.25
K33 knife $2.35
K41 steak knife $4.15

Here is the sorted data
F09 salad fork $2.25
F15 dinner fork $3.19
K33 knife $2.35
K41 steak knife $4.15
S12 teaspoon $2.19
S15 soup spoon $2.35
```

让我们仔细看看 bubbleSort 函数。第 107 行包含比较两个数组元素中存储的对象的代码。请注意，只比较对象的 itemCode 值，并且这些值是通过每个对象的 getCode 方法检索的。接下来看第 109 至 111 行。请注意，当两个对象顺序错误时，会交换整个对象，并且可以用一条语句移动整个对象。不需要逐个移动每个成员变量。最后，请注意在第 100 行中，temp 被定义为 Inventory 对象。因为它将在每次交换时用于暂时保存一个数组元素，而在此情况下数组元素是 Inventory 对象，所以 temp 也必须定义为 Inventory 对象。

## 9.5 对向量进行排序和搜索

**概念：** 本章学习的排序和搜索算法既可应用于 STL 向量，也可应用于数组。

在上一章中，你学习了标准模板库（STL）的一部分 vector 类。一旦正确定义了 STL 向量并用值填充它，就可以使用本章介绍的算法对向量进行排序和搜索。只需在必要时将向量语法替换为数组语法即可。

程序 9-7 修改了程序 9-4，以使用 STL 向量而不是数组。

### 程序 9-7

```cpp
// This program uses the bubble sort algorithm to sort
// a vector of integers in ascending order.
#include <iostream>
#include <vector> // Needed to use vectors
using namespace std;

// Function prototypes
void displayVector(vector<int>);
void sortVector(vector<int> &);

int main()
{
   const int SIZE = 6;

   // Create a vector to hold a set of unsorted integers
   vector<int> values(SIZE);

   // Prompt the user to enter the values to be stored.
   cout << "Please enter " << SIZE << " integers separated by spaces.\n";

   for (int i = 0; i < SIZE; i++)
      cin >> values[i];

   // Display the values
   cout << "\nThe unsorted values entered are:\n";
   displayVector(values);

   // Sort the values
   sortVector(values);

   // Display them again
   cout << "The sorted values are:\n";
   displayVector(values);
   return 0;
}

/********************************************************************
 *                     sortVector                     *
 * This function performs an ascending-order bubble sort on *
 * numbers, a vector of integers.                                *
*********************************************************************/
void sortVector(vector<int> &numbers)
{   int temp;
    bool swap;
```

