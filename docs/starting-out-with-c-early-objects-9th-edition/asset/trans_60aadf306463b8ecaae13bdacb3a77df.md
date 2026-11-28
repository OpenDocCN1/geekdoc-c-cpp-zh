

### Program 8-26 (续)

```cpp
// Display each employee's gross pay
cout << "In here is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < numEmployees; index++)
{
    grossPay = hours[index] * payRate[index];
    cout << "Employee #" << (index + 1);
    cout << ": $" << setw(7) << grossPay << endl;
}
return 0;
}
```

### 显示加粗示例输入的程序输出

有多少名员工？3[Enter]
输入 3 名员工的工作时数和时薪。
员工 #1 的工作时数：40[Enter]
员工 #1 的时薪：12.63[Enter]
员工 #2 的工作时数：25[Enter]
员工 #2 的时薪：10.35[Enter]
员工 #3 的工作时数：45[Enter]
员工 #3 的时薪：22.65[Enter]
以下是每位员工的总薪资：
员工 #1: $ 505.20
员工 #2: $ 258.75
员工 #3: $1019.25

请注意，Program 8-26 中第 40 至 45 行的循环用于计算并显示每位员工的总薪资，它使用 [] 运算符来访问 hours 和 payRate 向量的元素。之所以可行，是因为第 25 至 36 行的第一个循环已经使用 push_back 成员函数在两个向量中创建了元素。

## 确定向量的大小

与数组不同，向量可以报告其包含的元素数量。这是通过 size 成员函数实现的。以下是使用 size 成员函数的语句示例：

```
numValues = set.size();
```

在此语句中，假设 numValues 是 int 类型，set 是一个向量。语句执行后，numValues 将包含 set 中的元素数量。

size 成员函数对于编写接受向量作为参数的函数尤其有用。例如，请查看 showValues 函数的以下代码：

```
void showValues(vector<int> vect)
{
    for (int count = 0; count < vect.size(); count++)
        cout << vect[count] << endl;
}
```

因为向量可以报告其大小，所以此函数不需要第二个参数来指示向量中的元素数量。Program 8-27 演示了此函数。

### Program 8-27

```cpp
// This program demonstrates the vector size member function.
#include <iostream>
#include <vector>
using namespace std;
// Function prototype
void showValues(vector<int>);
int main()
{
   vector<int> values;
   // Store a series of numbers in the vector
   for (int count = 0; count < 7; count++)
      values.push_back(count * 2);
   // Display the numbers
   showValues(values);
   return 0;
}
/*************************************************************
 *                     showValues                             *
 * This function accepts an int vector as its sole argument,  *
 * and displays the value stored in each of the vector's      *
 * elements.                                                  *
 *************************************************************/
void showValues(vector<int> vect)
{
   for (int count = 0; count < vect.size(); count++)
      cout << vect[count] << " ";
   cout << endl;
}
```

### 程序输出

0 2 4 6 8 10 12

请注意，当 Program 8-27 中的向量在第 11 行定义时，它没有给定任何元素。因此，第 15 行向向量存储值的语句使用了 Program 8-26 中介绍的 push_back 函数。push_back 函数在每次调用时都会创建一个新的向量元素来存储值。

## 从向量中删除元素

要从向量中删除最后一个元素，可以使用 pop_back 成员函数。以下语句从名为 collection 的向量中删除最后一个元素。

```
collection.pop_back();
```

### Program 8-28

```cpp
// This program demonstrates the vector size,
// push_back, and pop_back member functions.
#include <iostream>
#include <vector>
using namespace std;

int main()
{
   vector<int> values;

   // Store values in the vector
   values.push_back(1);
   values.push_back(2);
   values.push_back(3);
   cout << "The size of values is " << values.size() << endl;

   // Remove a value from the vector
   cout << "Popping a value from the vector...\n";
   values.pop_back();
   cout << "The size of values is now " << values.size() << endl;

   // Now remove another value from the vector
   cout << "Popping a value from the vector...\n";
   values.pop_back();
   cout << "The size of values is now " << values.size() << endl;

   // Remove the last value from the vector
   cout << "Popping a value from the vector...\n";
   values.pop_back();
   cout << "The size of values is now " << values.size() << endl;
   return 0;
}
```

### 程序输出

```
The size of values is 3
Popping a value from the vector...
The size of values is now 2
Popping a value from the vector...
The size of values is now 1
Popping a value from the vector...
The size of values is now 0
```

> NOTE: pop_back 函数是一个 void 函数，不返回从向量中删除的值。以下代码行无法正常工作：
> cout << "The value being removed from the vector is "
> << values.pop_back() << endl; // Error!

## 清空向量

要完全清空向量的内容，请使用 clear 成员函数，如以下示例所示：

```
numbers.clear();
```

此语句执行后，numbers 将清除所有元素。Program 8-29 演示了该函数。

### Program 8-29

```
1 // This program demonstrates the vector clear member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 int main()
7 {
8 vector<int> values(100);
9
10 cout << "The values vector has "
11 << values.size() << " elements.\n";
12 cout << "I will call the clear member function...\n";
13 values.clear();
14 cout << "Now the values vector has "
15 << values.size() << " elements.\n";
16 return 0;
17 }
```

### 程序输出

```
The values vector has 100 elements.
I will call the clear member function...
Now the values vector has 0 elements.
```

## 检测空向量

要确定向量是否为空，请使用 empty 成员函数。如果向量为空，该函数返回 true；如果向量中存储了元素，则返回 false。假设 numberVector 是一个向量，以下是其用法示例：

```
if (numberVector.empty())
cout << "No values in numberVector.\n";
```

Program 8-30 展示了如何将向量传递给函数。名为 avgVector 的函数演示了 empty 成员函数。

### Program 8-30

```
1 // This program demonstrates the vector empty member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 // Function prototype
7 double avgVector(vector<int>);
8
9 int main()
10 {
11 vector<int> values; // Define a vector to hold int values
12 int numValues; // Number of values to be averaged
13 double average; // Average of the stored values
14
15 // Get the number of values to average
16 cout << "How many values do you wish to average? ";
17 cin >> numValues;
18
19 // Get the values and store them in a vector
20 for (int count = 0; count < numValues; count++)
21 {
22 int tempValue;
23 cout << "Enter an integer value: ";
24 cin >> tempValue;
25 values.push_back(tempValue);
26 }
27
28 // Get the average of the values and display it
29 average = avgVector(values);
30 cout << "Average: " << average << endl;
31 return 0;
32 }
33
34 /**********************************************************************
35 * avgVector *
36 * This function accepts an int vector as its argument. If *
37 * the vector contains values, the function returns the *
38 * average of those values. Otherwise, an error message is *
39 * displayed and the function returns 0.0. *
40 ***********************************************************************/
41 double avgVector(vector<int> vect)
42 {
43 int total = 0; // Accumulator
44 double avg = 0.0;
45
46 if (vect.empty()) // Determine if the vector is empty
47 cout << "No values to average.\n";
48 else
49 {
50 for (int count = 0; count < vect.size(); count++)
51 total += vect[count];
52 avg = static_cast<double>(total) / vect.size();
53 }
54 return avg;
55 }
```

### 显示加粗示例输入的程序输出

您希望对多少个值求平均值？4[Enter]
输入一个整数值：12[Enter]
输入一个整数值：3[Enter]
输入一个整数值：7[Enter]
输入一个整数值：9[Enter]
平均值：7.75

### 显示不同加粗示例输入的程序输出

您希望对多少个值求平均值？0[Enter]
没有值可供平均。
平均值：0

