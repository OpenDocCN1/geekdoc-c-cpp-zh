


// // this program accidentally resets values beyond an array's boundary.
// // What happens depends on how your computer memory is
// // laid out. It may overwrite other memory variables. It may crash your computer.
// // function main() begins program execution
int main( void )
{
   int a[ 3 ]; // Define A as a 3-element int array
   int b[ 3 ]; // Define B as a 3-element int array

   // holding the values 1, 1, 1
   int i; // counter
   int count; // store the number of times a value occurs

   // Here is what is stored in array A
   for ( i = 0; i < 3; i++ ) {
      a[ i ] = 1; // set each element of 3-element array A to 1
   } // end for

   // Attempt to store seven numbers in the 3-element array A
   printf( "%s", "Enter 7 numbers in 3-element array b: " );
   for ( i = 0; i < 7; i++ ) {
      scanf( "%d", &b[ i ] ); // input values into array b
   } // end for

   // if the program is still running, display the numbers
   // in array a. If you see this message, the computer did not crash."
   printf( "%s", "Here are the numbers now in array A: " );
   for ( i = 0; i < 3; i++ ) {
      printf( "%d", a[ i ] );
   } // end for

   printf( "%s", "Here are the numbers now in array A: " );
   for ( i = 0; i < 3; i++ ) {
      printf( "%d", a[ i ] );
   } // end for

   return 0;
} // end main

> 程序输出
> 3 元素数组 A 中的原始数字为：1 1 1
> 现在我们将 7 个数字存储在 3 元素数组 b 中。
> 如果你看到这条消息，说明计算机没有崩溃。
> 数组 b 中的 7 个数字为：5 5 5 5 5 5 5
> 数组 A 中现在的数字为：5 5 5

让我们更仔细地看看发生了什么。请注意，数组 a 最初的值为 1、1、1，但最终变成了 5、5、5。之所以会这样，是因为程序第 21 行和第 22 行的循环将值 5 存储在了七个数组元素中，尽管数组 'a' 分配的内存只够存储三个值。其余的值被存储在不属于数组 'a' 的相邻内存位置中。在这种情况下，其中一些值属于数组 'a'，因此其内容被覆盖并销毁。图 8-8 说明了这一点。

## Figure 8-8

![](img/c9f24889fd2f47832bbfd58a740f2229_811_0.png)

数组 'a' 元素中分配的数字如何溢出数组边界

![](img/c9f24889fd2f47832bbfd58a740f2229_811_1.png)

你可以看出，为什么在每次为数组元素赋值时，确保值写在数组边界内是很重要的。

## 警惕离之一错误

使用数组时，一种常见的错误是离之一错误。这个错误很容易犯，因为数组下标从 0 开始，而不是从 1 开始。例如，请看下面的代码：

```
// This code has an off-by-one error
const int SIZE = 100;
int numbers[SIZE];
for (int count = 0; count <= SIZE; count++)
    numbers[count] = 0; // Error here!
```

这段代码的意图是创建一个包含 100 个元素的整数数组，并在每个元素中存储值 0。然而，这段代码存在离之一错误。循环使用其计数器变量 count 作为 numbers 数组的下标。在循环执行期间，变量 count 取值为 0 到 100，而应取值为 0 到 99。结果，程序尝试访问第 100 个元素，此外，在最后一次迭代期间，循环尝试将 100 作为下标访问元素。因为 100 是无效下标，程序将在数组边界之外写入数据。

## 检查点

### 8.1 定义以下数组：

- A) empNums，一个包含 100 个元素的 int 数组
- B) payRate，一个包含 25 个元素的 double 数组
- C) miles，一个包含 14 个元素的 float 数组
- D) letter，一个包含 26 个元素的 char 数组
- E) lightYears，一个包含 1,000 个元素的 double 数组

### 8.2 以下数组定义有什么问题？

```
int readings[10];
double temperatures[4.5];
char name[];
```

### 8.3 在一个包含四个元素的 double 数组中，有效的下标值是多少？

### 8.4 数组的大小说明符和下标有什么区别？

### 8.5 什么是“数组边界检查”？C++ 会执行它吗？

### 8.6 以下代码的输出是什么？

```
int values[5];        // Array
for (count = 0; count < 5; count++)
    values[count] = count * 2;
for (count = 0; count < 5; count++)
    cout << values[count] << endl;
```

### 8.7 完成以下程序骨架，以便它能使用一个名为 nums 的 10 元素 int 数组。完成后，程序应询问七位渔夫捕获了多少条鱼，并将此信息存储在 nums 中。然后它应该显示数组中的数据。

```
#include <iostream>
using namespace std;

int main()
{
    const int NUM_FISH = 10;
    // Define an array named fish that can hold 10
    // int values

    // You must finish this program so it works as
    // described above.

    return 0;
}
```

## 8.4 数组初始化

概念：数组在定义时可以进行初始化。

有时在程序中设置变量值比输入它们更合适。但是，为数组的各个元素编写单独的赋值语句可能需要大量输入，尤其是对于大型数组。例如，请考虑程序 8-5。

### 程序 8-5

```
// This program displays the number of days in each month.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   int days[NUM_MONTHS];

   days[0] = 31; // January
   days[1] = 28; // February
   days[2] = 31; // March
   days[3] = 30; // April
   days[4] = 31; // May
   days[5] = 30; // June
   days[6] = 31; // July
   days[7] = 31; // August
   days[8] = 30; // September
   days[9] = 31; // October
   days[10] = 30; // November
   days[11] = 31; // December

   for (int month = 0; month < MONTHS; month++)
       cout << "Month " << setw(2) << (month + 1) << ": has "
            << days[month] << " days.\n";
   return 0;
}
```

> 程序输出
> 第 1 个月有 31 天。
> 第 2 个月有 28 天。
> 第 3 个月有 31 天。
> 第 4 个月有 30 天。
> 第 5 个月有 31 天。
> 第 6 个月有 30 天。
> 第 7 个月有 31 天。
> 第 8 个月有 31 天。
> 第 9 个月有 30 天。
> 第 10 个月有 31 天。
> 第 11 个月有 30 天。
> 第 12 个月有 31 天。

幸运的是，有一种替代方法。如你在程序 8-4 中简要看到的那样，C++ 允许你在定义数组时对其进行初始化。通过使用初始化列表，可以在创建数组时初始化其所有元素。以下语句定义数组 days，并使用与程序 8-5 中一组赋值语句建立的相同值对其进行初始化：

```
int days[MONTHS] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
```

这些值按照它们在列表中出现的顺序存储在数组元素中。（第一个值 31 存储在 days[0] 中，第二个值 28 存储在 days[1] 中，以此类推。）图 8-9 显示了初始化后的数组内容。

## 图 8-9

程序 8.5 是程序 8.5 的修改版。它在创建数组时初始化 days 数组，而不是使用单独的赋值语句。请注意，初始化列表分布在多行中。该程序还添加了一个字符串对象数组来保存月份名称。

### 程序 8-6

```
// This program displays the number of days in each month. It uses an
// array of string objects to hold the month names and an int array
// to hold the number of days in each month. Both are initialized with
// initialization lists at the time they are created.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   string names[NUM_MONTHS] = {"January", "February", "March",
                     "April", "May", "June",
                     "July", "August", "September",
                     "October", "November", "December"};
   int days[NUM_MONTHS] = {31, 28, 31, 30,
```

