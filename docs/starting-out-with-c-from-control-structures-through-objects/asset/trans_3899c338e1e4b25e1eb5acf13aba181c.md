

### 表 16-6（续）

| 成员函数 | 示例和描述 |
| :--- | :--- |
| `clear()` | 清除 vector 中的所有元素。示例：`vect.clear();` 该语句从 `vect` 中删除所有元素。 |
| `empty()` | 如果 vector 为空，则返回 true。否则，返回 false。示例：`if (vect.empty()) cout << "The vector is empty.";` 如果 `vect` 为空，该语句将显示该消息。 |
| `end()` | 返回指向 vector 最后一个元素的迭代器。示例：`iter = vect.end();` |
| `erase()` | 导致迭代器 `iter` 所指向的 vector 元素被删除。示例：`vect.erase(iter);` |
| `erase(iter1, iter2)` | 导致从迭代器 `iter1` 到迭代器 `iter2` 的所有 vector 元素被删除。示例：`vect.erase(firstIter, secondIter);` |
| `front()` | 返回对 vector 第一个元素的引用。示例：`cout << vect.front() << endl;` |
| `insert(iter, value)` | 将值插入 vector。示例：`vect.insert(iter, 22);` 该语句将值 22 插入 `vect`。该值将插入到 `iter` 所指向元素的前一个元素中。 |
| `resize(n, value)` | 通过 `n` 个新元素调整 vector 的大小。元素将用 `value` 初始化。示例：`vect.resize(10, 0);` 该语句向 `vect` 添加十个新元素，并将新元素初始化为值 0。 |
| `reverse()` | 反转 vector 中存储的项目顺序。示例：`vect.reverse();` |

## 算法

STL 中有许多算法，以函数模板的形式实现。程序 16-15 演示了 random_shuffle、sort 和 binary_search。

### 程序 16-15

```cpp
// A simple demonstration of STL algorithms
#include <iostream>
#include <vector> // Required for the vector type
#include <algorithm> // Required for STL algorithms
using namespace std;
int main()
{
 int count; // Loop counter
 // Define a vector object.
 vector<int> vect;
 // Use push_back to push values into the vector.
 for (count = 0; count < 10; count++)
 vect.push_back(count);
 // Display the vector's elements.
 cout << "The vector has " << vect.size()
 << " elements. Here they are:\n";
 for (count = 0; count < vect.size(); count++)
 cout << vect[count] << " ";
 cout << endl;
 // Randomly shuffle the vector's contents.
 random_shuffle(vect.begin(), vect.end());
 // Display the vector's elements.
 cout << "The elements have been shuffled:\n";
 for (count = 0; count < vect.size(); count++)
 cout << vect[count] << " ";
 cout << endl;
 // Now sort the vector's elements.
 sort(vect.begin(), vect.end());
 // Display the vector's elements again.
 cout << "The elements have been sorted:\n";
 for (count = 0; count < vect.size(); count++)
 cout << vect[count] << " ";
 cout << endl;
 // Now search for an element with the value 7.
 if (binary_search(vect.begin(), vect.end(), 7))
 cout << "The value 7 was found in the vector.\n";
 else
 cout << "The value 7 was not found in the vector.\n";
 return 0;
}
```

(程序输出继续)

### 程序 16-15（续）

### 程序输出

```
Program Output
The vector has 10 elements. Here they are:
0 1 2 3 4 5 6 7 8 9
The elements have been shuffled:
4 3 0 2 6 7 8 9 5 1
The elements have been sorted:
0 1 2 3 4 5 6 7 8 9
The value 7 was found in the vector.
```

> 注意：STL 算法需要 algorithm 头文件。

random_shuffle 函数重新排列容器中的元素。在程序 16-15 的第 26 行中，它以如下方式调用：

```cpp
random_shuffle( vect.begin(), vect.end() );
```

该函数接受两个参数，它们共同表示容器中一个元素范围。第一个参数是指向范围中第一个元素的迭代器。在此例中，使用了 vect.begin()。第二个参数是指向范围中最后一个元素的迭代器。此处使用了 vect.end()。这些参数指示 random_shuffle 重新排列 vect 容器从开头到结尾的所有元素。

sort 算法也接受指向元素范围的迭代器。以下是第 35 行中出现的函数调用：

```cpp
sort( vect.begin(), vect.end() );
```

范围内的所有元素均按升序排序。

binary_search 算法在元素范围中搜索一个值。如果找到该值，函数返回 true。否则，返回 false。例如，以下在第 44 行出现的函数调用，在 vect 的所有元素中搜索值 7。

```cpp
binary_search( vect.begin(), vect.end(), 7 )
```

程序 16-16 演示了 count 算法。

### 程序 16-16

```cpp
// This program demonstrates the STL count algorithm.
#include <iostream>
#include <vector> // Needed to define the vector
#include <algorithm> // Needed for the count algorithm
using namespace std;
int main()
{
// Define a vector object.
vector<int> values;

// Define an iterator for the vector.
vector<int>::iterator iter;

// Store some values in the vector.
values.push_back(1);
values.push_back(2);
values.push_back(2);
values.push_back(3);
values.push_back(3);
values.push_back(3);

// Display the values in the vector.
cout << "The values in the vector are:\n";
for (iter = values.begin(); iter < values.end(); iter++)
    cout << *iter << " ";
cout << endl << endl;

// Display the count of each number.
cout << "The number of 1s in the vector is ";
cout << count(values.begin(), values.end(), 1) << endl;
cout << "The number of 2s in the vector is ";
cout << count(values.begin(), values.end(), 2) << endl;
cout << "The number of 3s in the vector is ";
cout << count(values.begin(), values.end(), 3) << endl;

return 0;
}
```

### 程序输出

```
The values in the vector are:
1 2 2 3 3 3

The number of 1s in the vector is 1
The number of 2s in the vector is 2
The number of 3s in the vector is 3
```

程序 16-17 演示了 max_element 和 min_element 算法。

### 程序 16-17

```cpp
// A demonstration of the max_element and min_element algorithms
#include <iostream>
#include <vector>     // Needed to define the vector
#include <algorithm>  // Needed for the algorithms
using namespace std;

int main()
{
   // Define a vector object.

   vector<int> numbers;

// Define an iterator for the vector.
vector<int>::iterator iter;

// Store some numbers in the vector.
for (int count = 0; count < 10; count++)
   numbers.push_back(count);

// Display the numbers in the vector.
cout << "The numbers in the vector are:\n";
for (iter = numbers.begin(); iter != numbers.end(); iter++)
   cout << *iter << " ";
cout << endl << endl;

// Find the largest value in the vector.
iter = max_element(numbers.begin(), numbers.end());
cout << " The largest value in the vector is " << *iter << endl;

// Find the smallest value in the vector.
iter = min_element(numbers.begin(), numbers.end());
cout << " The smallest value in the vector is " << *iter << endl;

return 0;
}
```

### 程序输出

```
The numbers in the vector are:
0 1 2 3 4 5 6 7 8 9

The largest value in the vector is 9
The smallest value in the vector is 0
```

程序 16-18 演示了 find 算法。

### 程序 16-18

```cpp
// A demonstration of the STL find algorithm.
#include <iostream>
#include <vector> // Needed to define the vector
#include <algorithm> // Needed for the find algorithm
using namespace std;

int main()
{
   // Define a vector object.
   vector<int> numbers;

   // Define an iterator for the vector.
   vector<int>::iterator iter;

// Store some numbers in the vector.
for (int x = 0; x < 10; x++)
    numbers.push_back(x);
// Display the numbers in the vector.
cout << "The numbers in the vector are:\n";
for (iter = numbers.begin(); iter != numbers.end(); iter++)
    cout << *iter << " ";
cout << endl << endl;
// Find the number 7 in the vector.
iter = find(numbers.begin(), numbers.end(), 7);
cout << *iter << endl;
return 0;
}
```

### 程序输出

```
The numbers in the vector are:
0 1 2 3 4 5 6 7 8 9
7
```

程序 16-19 演示了 for_each 算法。

### 程序 16-19

```cpp
// A demonstration of the for_each algorithm.
#include <iostream>
#include <vector> // Needed to define the vector
#include <algorithm> // Needed for the for_each algorithm
using namespace std;
// Function prototype
void doubleValue(int &);
int main()
{
    // Define a vector object.
    vector<int> numbers;
    // Define an iterator for the vector.
    vector<int>::iterator iter;
    // Store some numbers in the vector.
    for (int x = 0; x < 10; x++)
        numbers.push_back(x);
```

