

## 程序 8-9

```
// This program uses an array to store the hours worked by
// a set of employees who all make the same hourly wage.

Program Wages;
{Include <cstdio>}
using namespace std;

int main()
{
    const int NUM_WORKERS = 5; // Set the number of employees
    int hours[NUM_WORKERS]; // Array to hold each employee's hours
    double payRate; // Hourly pay rate for all employees

    // Input hours worked by each employee
    for (int worker = 0; worker < NUM_WORKERS; worker++)
        cout << "Employee #" << (worker + 1) << ": ";
    cin >> hours[worker];
}

// Input the hourly pay rate for all employees
cout << "Enter the hourly pay rate for all the employees: ";
cin >> payRate;
```

```
// Display each employee's gross pay
cout << "Enter the hours worked for each employee:\n";
for (int count = 0; count < NUM_EMPLOYEES; count++)
{
    cout << "Employee #" << (count + 1) << ": ";
    cin >> hours[count];
}
cout << "\nEnter the hourly pay rate for each employee:\n";
for (int count = 0; count < NUM_EMPLOYEES; count++)
{
    cin >> payRate[count];
}
// Display each employee's gross pay.
cout << "Here is the gross pay for each employee:\n";
for (int count = 0; count < NUM_EMPLOYEES; count++)
{
    grossPay = hours[count] * payRate[count];
    cout << "Employee #" << (count + 1)
         << ": $" << grossPay << endl;
}
return 0;
```

### 程序输出，示例输入以粗体显示

```
Enter the hours worked by
Employee #1 [40] [Enter]
Employee #2 [10] [Enter]
Employee #3 [15] [Enter]
Employee #4 [15] [Enter]
Employee #5 [40] [Enter]
Enter the hourly pay rate for all the employees: [12.75] [Enter]
Here is the gross pay for each employee:
Employee #1: $ 637.50
Employee #2: $ 127.75
Employee #3: $ 191.25
Employee #4: $ 255.00
Employee #5: $ 510.00
```

数组元素可以以与普通变量完全相同的方式使用。你已经了解如何读取一个值并将其存储在数组元素中，如何给数组元素赋值，以及如何显示元素的值。

数组元素也可用于关系表达式。例如，下面的 if 语句测试 count[20] 以确定它是否小于 count[9]：

```
if (count[20] < count[9])
```

这一行开始一个 while 循环，只要 value[place] 不等于 0 就会继续迭代：

```
while (value[place] != 0)
```

## 将一个数组复制到另一个数组

我们已经讨论过，不能简单地将一个数组赋值给另一个数组。要将一个数组的内容复制到另一个数组，必须将第一个数组的每个元素逐个赋值给第二个数组的对应元素。下面的代码段使用 for 循环来完成此操作。

```
const int SIZE = 10;
int array1[SIZE] = {0, 10, 20, 30, 40, 50, 60, 70, 80, 90};
int array2[SIZE] = { 2, 4, 6, 8, 10, 12, 14, 16, 18, 20};
int index;

for (index = 0; index < SIZE; index++)
    array2[index] = array1[index];
```

循环的第一次迭代中，index = 0，因此 array2[0] 被赋予 array1[0] 中存储的值。第二次迭代中，index = 1，因此 array2[1] 被赋予 array1[1] 中存储的值。此过程持续进行，直到 array2 的所有元素逐一被复制到 array1。当循环执行完毕后，两个数组都将包含值 2、4、6、8、10、12。

此代码可在学生光盘的程序 ArrayCopy.cpp 中找到。

## 比较两个数组

正如不能用一条语句将一个数组复制到另一个数组一样，也不能用一条语句比较两个数组的内容。也就是说，不能使用两个数组名与 = 运算符来确定数组是否相等。下面的代码看似在比较两个数组的内容，但实际上并没有。

```
int array1[] = { 5, 10, 15, 20, 25, 35 };
int array2[] = { 5, 10, 15, 20, 25, 35 };

if (array1 == array2)    // This is a mistake
    cout << "The arrays are the same.\n";
else
```

当将 == 运算符与数组名一起使用时，运算符比较的是数组的起始内存地址，而不是数组的内容。这段代码中的两个数组显然有不同的地址，因此表达式 array1 == array2 的结果为 false，代码会报告数组不相同。

要比较两个数组的内容，必须比较它们的各个元素。例如，请看下面的代码。

```
const int SIZE = 5;
int array1[SIZE] = { 1, 2, 10, 20, 25 };
int array2[SIZE] = { 1, 2, 3, 20, 25 };
bool arrayEqual = true; // Loop variable
int count = 0;

// Determine whether the arrays contain the same data
while (count < SIZE && arrayEqual)
{
    if (array1[count] != array2[count])
        arrayEqual = false;
    else // If the corresponding elements match
    {
        count++; // Increment the counter
        if (count == SIZE)
            cout << "The arrays are equal.";
        else
            cout << "The arrays are not equal.";
    }
}
```

这段代码用于确定 array1 和 array2 是否包含相同的值。一个初始化为 true 的 bool 变量 arrayEqual 用于指示数组是否相等。另一个初始化为 0 的变量 count 用作循环计数器变量。

然后开始一个 while 循环。只要 arrayEqual 为 true 且计数器变量 count 小于 SIZE，循环就会执行。在每次迭代期间，它比较数组中不同的一对对应元素。如果发现不同的对应元素，它会将 arrayEqual 变量设置为 false，从而允许循环在不再检查更多值的情况下退出。循环结束后，一个 if 语句测试 arrayIsValid 变量。如果该变量仍为 true，则未发现差异。数组相等，并显示一条指示此信息的消息。否则，它们不相等，因此会显示一条不同的消息。此代码可在学生光盘的程序 ArrayCompare.java 中找到。

## 对数值数组中的值求和

要对数组中的值求和，必须使用带有累加器变量的循环。循环将每个数组元素中的值加到累加器中。例如，假设程序中出现以下语句：

```
int[] nums = {10, 20, 30, 40, 50};
int total = 0; // Initialize the accumulator.
for (int index = 0; index < nums.length; index++)
    total += nums[index];
```

下面的循环将数组中每个元素的值添加到 total 变量中。代码完成后，total 将包含数组元素的总和。

![](img/c9f24889fd2f47832bbfd58a740f2229_828_0.png)

注意：请注意 total 初始化为 0。回顾第 5 章，累加器变量在用于保持运行总和之前必须设置为 0，否则总和将不正确。

## 查找数值数组中值的平均值

计算数组中所有值的平均值的第一步是对这些值求和。第二步是将总和除以数组中的元素个数。假设程序中出现以下语句。

```
const int NUM_SCORES = 5;
double score[NUM_SCORES] = { 78, 89, 90, 81, 95};
```

下面的代码计算 scores 数组中值的平均值，并将结果存储在 average 变量中。

```
double total = 0; // Initialize accumulator
double average; // Will hold the average
for (int count = 0; count < NUM_SCORES; count++)
total += score[count];
average = total / NUM_SCORES;
```

请注意，最后一条语句（将 total 除以 NUM_SCORES）不在循环内部。该语句应仅在循环完成所有迭代后执行一次。

## 查找数值数组中的最高值和最低值

查找数组中最高值和最低值的算法非常相似。首先，让我们看看查找数组中最高值的代码。假设程序中出现以下语句。

```
const int SIZE = 20;
int numbers[SIZE] = { 20, 6, 3, 11, 22, 4, 0, 5, 9, 23};
```

查找数组中最高值的代码如下。

```
int count;
int highest;
highest = numbers[0];
for (count = 1; count < SIZE; count++)
if (numbers[count] > highest)
highest = numbers[count];
```

