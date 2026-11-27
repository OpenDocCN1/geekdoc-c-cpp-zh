

## 程序 7-22

```cpp
// This program stores, in two arrays, the hours worked by 5
// employees, and their hourly pay rates.
#include <iostream>
#include <iomanip>
#include <vector> // Needed to define vectors
using namespace std;

int main()
{
 vector<int> hours; // hours is an empty vector
 vector<double> payRate; // payRate is an empty vector
 int numEmployees; // The number of employees
 int index; // Loop counter

 // Get the number of employees.
 cout << "How many employees do you have? ";
 cin >> numEmployees;

 // Input the payroll data.
 cout << "Enter the hours worked by " << numEmployees;
 cout << " employees and their hourly rates.\n";
 for (index = 0; index < numEmployees; index++)
 {
 int tempHours; // To hold the number of hours entered
 double tempRate; // To hold the pay rate entered

 cout << "Hours worked by employee #" << (index + 1);
 cout << ": ";
 cin >> tempHours;
 hours.push_back(tempHours); // Add an element to hours
 cout << "Hourly pay rate for employee #";
 cout << (index + 1) << ": ";
 cin >> tempRate;
 payRate.push_back(tempRate); // Add an element to payRate
 }

 // Display each employee's gross pay.
 cout << "Here is the gross pay for each employee:\n";
 cout << fixed << showpoint << setprecision(2);
 for (index = 0; index < numEmployees; index++)
 {
 double grossPay = hours[index] * payRate[index];
 cout << "Employee #" << (index + 1);
 cout << ": $" << grossPay << endl;
 }

 return 0;
}
```

## 程序 7-22
（续）

### 程序输出（示例输入以粗体显示）

你有多少名员工？3 [Enter]
输入 3 名员工的工作时数和他们的时薪。
员工 #1 的工作时数：40 [Enter]
员工 #1 的时薪：12.65 [Enter]
员工 #2 的工作时数：25 [Enter]
员工 #2 的时薪：10.35 [Enter]
员工 #3 的工作时数：45 [Enter]
员工 #3 的时薪：22.65 [Enter]

以下是每位员工的总薪资：
员工 #1: $505.20
员工 #2: $258.75
员工 #3: $1019.25

请注意，在第 40 到 45 行中，第二个循环（用于计算并显示每位员工的总薪资）使用 [] 运算符来访问 hours 和 payRate 向量的元素：

```cpp
for (index = 0; index < numEmployees; index++)
{
    double grossPay = hours[index] * payRate[index];
    cout << "Employee #" << (index + 1);
    cout << ": $" << grossPay << endl;
}
```

之所以可行，是因为第 22 到 35 行中的第一个循环使用 push_back 成员函数在两个向量中创建元素。

## 确定 vector 的大小

与数组不同，向量可以报告其包含的元素数量。这是通过 size 成员函数完成的。以下是使用 size 成员函数的语句示例：

```cpp
numValues = set.size();
```

在此语句中，假设 numValues 是 int 类型，set 是一个向量。语句执行后，numValues 将包含 set 中的元素数量。

size 成员函数在编写接受向量作为参数的函数时特别有用。例如，请查看 showValues 函数的以下代码：

```cpp
void showValues(vector<int> vect)
{
    for (int count = 0; count < vect.size(); count++)
        cout << vect[count] << endl;
}
```

因为向量可以报告其大小，所以此函数不需要接受第二个参数来指示向量中的元素数量。程序 7-23 演示了此函数。

## 程序 7-23

```cpp
// This program demonstrates the vector size
// member function.
#include <iostream>
#include <vector>
using namespace std;

// Function prototype
void showValues(vector<int>);

int main()
{
   vector<int> values;

   // Put a series of numbers in the vector.
   for (int count = 0; count < 7; count++)
      values.push_back(count * 2);

   // Display the numbers.
   showValues(values);
   return 0;
}

/*************************************************************
 * Definition of function showValues.                        *
 * This function accepts an int vector as its                  *
 * argument. The value of each of the vector's                 *
 * elements is displayed.                                    *
 *************************************************************/
void showValues(vector<int> vect)
{
   for (int count = 0; count < vect.size(); count++)
      cout << vect[count] << endl;
}
```

### 程序输出

0
2
4
6
8
10
12

## 从 vector 中删除元素

使用 pop_back 成员函数从向量中删除最后一个元素。在以下语句中，假设 collection 是向量的名称。

```cpp
collection.pop_back();
```

此语句从 collection 向量中删除最后一个元素。程序 7-24 演示了该函数。

## 程序 7-24

```cpp
// This program demonstrates the vector pop_back member function.
#include <iostream>
#include <vector>
using namespace std;

int main()
{
   vector<int> values;

   // Store values in the vector.
   values.push_back(1);
   values.push_back(2);
   values.push_back(3);
   cout << " The size of values is " << values.size() << endl;

   // Remove a value from the vector.
   cout << "Popping a value from the vector...\n";
   values.pop_back();
   cout << " The size of values is now " << values.size() << endl;

   // Now remove another value from the vector.
   cout << " Popping a value from the vector...\n";
   values.pop_back();
   cout << " The size of values is now " << values.size() << endl;

   // Remove the last value from the vector.
   cout << " Popping a value from the vector...\n";
   values.pop_back();
   cout << " The size of values is now " << values.size() << endl;
   return 0;
}
```

### 程序输出

values 的大小是 3
正在从 vector 中弹出一个值...
values 的大小现在是 2
正在从 vector 中弹出一个值...
values 的大小现在是 1
正在从 vector 中弹出一个值...
values 的大小现在是 0

## 清空 vector

要完全清除向量的内容，请使用 clear 成员函数，如以下语句所示：

```cpp
numbers.clear();
```

此语句执行后，numbers 将清除所有元素。程序 7-25 演示了该函数。

## 程序 7-25

```cpp
// This program demonstrates the vector clear member function.
#include <iostream>
#include <vector>
using namespace std;

int main()
{
   vector<int> values(100);

   cout << "The values vector has "
        << values.size() << " elements.\n";
   cout << "I will call the clear member function...\n";
   values.clear();
   cout << "Now, the values vector has "
        << values.size() << " elements.\n";
   return 0;
}
```

### 程序输出

values 向量有 100 个元素。
我将调用 clear 成员函数...
现在，values 向量有 0 个元素。

## 检测空 vector

要确定向量是否为空，请使用 empty 成员函数。如果向量为空，该函数返回 true；如果向量中存储了元素，则返回 false。假设 set 是一个向量，以下是其用法示例：

```cpp
if (set.empty())
   cout << "No values in set.\n";
```

程序 7-26 使用名为 avgVector 的函数，该函数演示了 empty 成员函数。

## 程序 7-26

```cpp
// This program demonstrates the vector's empty member function.
#include <iostream>
#include <vector>
using namespace std;

// Function prototype
double avgVector(vector<int>);

int main()
{
   vector<int> values;   // A vector to hold values
   int numValues;        // The number of values
   double average;       // To hold the average
15 // Get the number of values to average.
16 cout << "How many values do you wish to average? ";
17 cin >> numValues;
18 
19 // Get the values and store them in the vector.
20 for (int count = 0; count < numValues; count++)
21 {
22 int tempValue;
23 cout << "Enter a value: ";
24 cin >> tempValue;
25 values.push_back(tempValue);
26 }
27 
28 // Get the average of the values and display it.
29 average = avgVector(values);
30 cout << "Average: " << average << endl;
31 return 0;
32 }
33 
34 /**********************************************************************
35 * Definition of function avgVector. *
36 * This function accepts an int vector as its argument. If *
37 * the vector contains values, the function returns the *
38 * average of those values. Otherwise, an error message is *
39 * displayed and the function returns 0.0. *
40 ***********************************************************************/
41 
42 double avgVector(vector<int> vect)
43 {
44 int total = 0; // accumulator
45 double avg; // average
46 
47 if (vect.empty()) // Determine if the vector is empty
48 {
49 cout << "No values to average.\n";
50 avg = 0.0;
51 }
52 else
53 {
54 for (int count = 0; count < vect.size(); count++)
55 total += vect[count];
56 avg = total / vect.size();
57 }
58 return avg;
59 }
```

### 程序输出（示例输入以粗体显示）

你希望对多少个值求平均值？**5 [Enter]**
请输入一个值：12
请输入一个值：18
请输入一个值：3
请输入一个值：7
请输入一个值：9
平均值：9

