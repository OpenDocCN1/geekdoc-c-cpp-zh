

这是因为第 22 到 35 行的第一个循环使用 push_back 成员函数在两个 vector 中创建元素。

## 确定 vector 的大小

与数组不同，vector 可以报告其包含的元素数量。这是通过 size 成员函数完成的。以下是使用 size 成员函数的语句示例：

```
numValues = set.size();
```

在这条语句中，假设 numValues 是 int 类型，set 是一个 vector。语句执行后，numValues 将包含 set 中的元素数量。

size 成员函数在编写接受 vector 作为参数的函数时尤其有用。例如，请查看 showValues 函数的以下代码：

```
void showValues(vector<int> vect)
{
   for (int count = 0; count < vect.size(); count++)
      cout << vect[count] << endl;
}
```

因为 vector 可以报告其大小，该函数不需要接受第二个参数来指示 vector 中的元素数量。程序 7-24 演示了该函数。

## 程序 7-24

```
1 // This program demonstrates the vector size
2 // member function.
3 #include <iostream>
4 #include <vector>
5 using namespace std;

6 // Function prototype
7 void showValues(vector<int>);

8
9 int main()
10 {
11    vector<int> values;

12
13    // Put a series of numbers in the vector.
14    for (int count = 0; count < 7; count++)
15       values.push_back(count * 2);

16
17    // Display the numbers.
18    showValues(values);
19    return 0;
20 }
23 //***************************************************************
24 // Definition of function showValues. *
25 // This function accepts an int vector as its *
26 // argument. The value of each of the vector's *
27 // elements is displayed. *
28 //***************************************************************
29
30 void showValues(vector<int> vect)
31 {
32 for (int count = 0; count < vect.size(); count++)
33 cout << vect[count] << endl;
34 }
```

## 程序输出

0
2
4
6
8
10
12

## 从 vector 中删除元素

使用 pop_back 成员函数从 vector 中删除最后一个元素。在以下语句中，假设 collection 是 vector 的名称。

```
collection.pop_back();
```

这条语句从 collection vector 中删除最后一个元素。程序 7-25 演示了该函数。

## 程序 7-25

```
1 // This program demonstrates the vector pop_back member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 int main()
7 {
8 vector<int> values;
9
10 // Store values in the vector.
11 values.push_back(1);
12 values.push_back(2);
13 values.push_back(3);
14 cout << "The size of values is " << values.size() << endl;

// Remove a value from the vector.
cout << "Popping a value from the vector...\n";
values.pop_back();
cout << "The size of values is now " << values.size() << endl;
// Now remove another value from the vector.
cout << "Popping a value from the vector...\n";
values.pop_back();
cout << "The size of values is now " << values.size() << endl;
// Remove the last value from the vector.
cout << "Popping a value from the vector...\n";
values.pop_back();
cout << "The size of values is now " << values.size() << endl;
return 0;
}
```

## 程序输出

values 的大小是 3
正在从 vector 中弹出一个值...
values 的大小现在是 2
正在从 vector 中弹出一个值...
values 的大小现在是 1
正在从 vector 中弹出一个值...
values 的大小现在是 0

## 清空 vector

要完全清空 vector 的内容，请使用 clear 成员函数，如以下语句所示：

```
numbers.clear();
```

该语句执行后，numbers 将清除所有元素。程序 7-26 演示了该函数。

## 程序 7-26

```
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
14 cout << "Now, the values vector has "
15     << values.size() << " elements.\n";
16 return 0;
17 }
```

## 程序输出

values 向量包含 100 个元素。
我将调用 clear 成员函数...
现在，values 向量包含 0 个元素。

## 检测空 vector

要确定 vector 是否为空，请使用 empty 成员函数。如果 vector 为空，该函数返回 true；如果 vector 中存储了元素，则返回 false。假设 set 是一个 vector，以下是其用法示例：

```
if (set.empty())
    cout << "No values in set.\n";
```

程序 7-27 使用名为 avgVector 的函数，演示了 empty 成员函数。

## 程序 7-27

```
1 // This program demonstrates the vector's empty member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 // Function prototype
double avgVector(vector<int>);

8
9 int main()
10 {
11     vector<int> values; // A vector to hold values
12     int numValues; // The number of values
13     double average; // To hold the average

14
15     // Get the number of values to average.
16     cout << "How many values do you wish to average? ";
17     cin >> numValues;

18
19     // Get the values and store them in the vector.
20     for (int count = 0; count < numValues; count++)
21     {
22         int tempValue;
23         cout << "Enter a value: ";
24         cin >> tempValue;
25         values.push_back(tempValue);
26     }

// Get the average of the values and display it.
average = avgVector(values);
cout << "Average: " << average << endl;
return 0;
}
//********************************************************************
// Definition of function avgVector.
// This function accepts an int vector as its argument. If *
// the vector contains values, the function returns the *
// average of those values. Otherwise, an error message is *
// displayed and the function returns 0.0. *
//********************************************************************
double avgVector(vector<int> vect)
{
   int total = 0; // accumulator
   double avg; // average
   if (vect.empty()) // Determine if the vector is empty
   {
      cout << "No values to average.\n";
      avg = 0.0;
   }
   else
   {
      for (int count = 0; count < vect.size(); count++)
         total += vect[count];
      avg = total / vect.size();
   }
   return avg;
}
```

## 以粗体显示示例输入的程序输出

```
How many values do you wish to average? 5 [Enter]
Enter a value: 12
Enter a value: 18
Enter a value: 3
Enter a value: 7
Enter a value: 9
Average: 9
```

## 以粗体显示不同示例输入的程序输出

```
How many values do you wish to average? 0 [Enter]
No values to average.
Average: 0
```

## vector 成员函数摘要

表 7-4 提供了我们讨论过的 vector 成员函数以及一些其他成员函数的摘要。

| 成员函数 | 描述 |
|---|---|
| `at(element)` | 返回 vector 中位于 *元素* 处的元素的值。示例：x = vect.at(5); 该语句将 vect 的第五个元素的值赋给 x。 |
| `capacity()` | 返回在无需分配额外内存的情况下，vector 可能存储的最大元素数量。（这与 size 成员函数返回的值不同）。示例：x = vect.capacity(); 该语句将 vect 的容量赋给 x。 |
| `clear()` | 清除 vector 的所有元素。示例：vect.clear(); 该语句从 vect 中删除所有元素。 |
| `empty()` | 如果 vector 为空，则返回 true。否则，返回 false。示例：if (vect.empty()) cout << "The vector is empty. "; 如果 vect 为空，该语句显示该消息。 |
| `pop_back()` | 从 vector 中删除最后一个元素。示例：vect.pop_back(); 该语句删除 vect 的最后一个元素，从而使其大小减 1。 |
| `push_back(value)` | 将值存储在 vector 的最后一个元素中。如果 vector 已满或为空，则会创建一个新元素。示例：vect.push_back(7); 该语句将 7 存储在 vect 的最后一个元素中。 |

