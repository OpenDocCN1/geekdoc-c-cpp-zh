

string name;
cout << "Enter your name: ";
cin >> name;
cout << "Hello, " << name << endl;

事实上，字符串通常被当作单个实体来处理。但是，C++ 提供了使用下标对其进行索引的能力，就像数组一样，因此可以逐个字符处理。如果在前面的代码段中为名称输入了 "Warren"，它将如图 8-11 所示存储在 name 字符串对象中。

### 图 8-11

| 'W' | 'a' | 'r' | 'r' | 'e' | 'n' |
|---|---|---|---|---|---|
| name | name | name | name | name | name |
| [0] | [1] | [2] | [3] | [4] | [5] |

> 注意：字符串对象和 C-字符串都作为字符存储在连续的内存字节中，如图 8-11 所示。字符串字面量和 C-字符串通过在字符串最后一个字符之后的内存字节中放置 '\0'（表示空终止符）来终止。但是，不能保证字符串对象将如何实现。许多版本的 C++ 确实用空终止符终止字符串对象，但绝不能假设它们会以这种方式终止。

如果我们想像常规数组一样逐个字符处理字符串，可以这样做。例如，语句

```
cout << name[0]; would print the letter W,
cout << name[1]; would print the letter a, and so forth
```

程序 8-12 说明了如何逐个字符处理字符串。它读取一个字符串，然后统计字符串中的元音字母数量。字符串类的成员函数 length 用于确定字符串中有多少个字符。

### 程序 8-12

```
1 // This program illustrates how a string can be processed as an array
2 // of individual characters. It reads in a string, then counts the
3 // number of vowels in the string. It uses the toupper function to
4 // uppercase each letter in the string and the string class member
5 // function length() to determine how many characters are in the string.
6 #include <iostream>
7 #include <string> // Needed to use string objects
8 #include <cctype> // Needed for the toupper function
9 using namespace std;
10
11 int main()
12 {
13 char ch;
14 int vowelCount = 0;
15 string sentence;
16 cout << "Enter any sentence you wish and I will \n"
17 << "tell you how many vowels are in it.\n";
18 getline(cin, sentence);
19
20 for (int pos = 0; pos < sentence.length(); pos++)
21 {
22 // Uppercase a copy of the next character and assign it to ch
23 ch = toupper(sentence[pos]);
24
25 // If the character is a vowel, increment vowelCount
26 switch(ch)
27 {
28 case 'A':
29 case 'E':
30 case 'I':
31 case 'O':
32 case 'U': vowelCount++;
33 }
34 }
35 cout << "There are " << vowelCount << " vowels in the sentence.\n";
36 return 0;
37 }
```

**程序输出，示例输入以粗体显示**
请输入您希望的任何句子，我会
告诉您其中有多少个元音字母。
**敏捷的棕色狐狸跳过懒惰的狗。**[Enter]
句子中有 12 个元音字母。

字符串处理的其他示例将在第 12 章中介绍。

## 8.6 使用平行数组

**概念：** 通过使用相同的下标，可以建立两个或多个数组中存储的数据之间的关系。

有时，将相关数据存储在两个或多个数组中很有用。当相关数据的数据类型不同时，这尤其有用。我们在程序 8-6 和 8-7 中就是这样做的，其中 name 数组存储了 12 个月的名称，days 数组存储了给定月份的天数。月份名称及其天数通过具有相同的下标而相关联。例如，days[3] 存储了月份名称存储在 month[3] 的那个月的天数。当两个或多个数组中存储的数据项以这种方式相关联时，这些数组称为 *平行数组*。程序 8-13 是工资单程序的一个变体，使用了平行数组。一个 int 数组存储每位员工的工作小时数，一个 double 数组存储每位员工的时薪。

### 程序 8-13

```
// This program stores employee hours worked
// and hourly pay rates in two parallel arrays.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_EMPS = 5;
   int index;
   int hours[NUM_EMPS];        // Define 2 parallel arrays
   double payRate[NUM_EMPS];
   double grossPay;

   // Get employee work data
   cout << "Enter the hours worked and hourly pay rates of "
        << NUM_EMPS << " employees.\n";
   for (index = 0; index < NUM_EMPS; index++)
   {
      cout << "Hours worked by employee #" << (index + 1) << ": ";
      cin >> hours[index];
      cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
      cin >> payRate[index];
   }

   // Display the data
   cout << "\nHere is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (index = 0; index < NUM_EMPS; index++)
   {
      grossPay = hours[index] * payRate[index];
      cout << "Employee #" << (index + 1);
      cout << ": $ " << setw(7) << grossPay << endl;
   }
   return 0;
}
```

### 程序输出，示例输入以粗体显示

输入 5 名员工的工作小时数和时薪。
员工 #1 的工作小时数：**10**[Enter]
员工 #1 的时薪：**9.75**[Enter]
员工 #2 的工作小时数：**15**[Enter]
员工 #2 的时薪：**8.62**[Enter]
员工 #3 的工作小时数：**20**[Enter]
员工 #3 的时薪：**10.50**[Enter]
员工 #4 的工作小时数：**40**[Enter]
员工 #4 的时薪：**18.75**[Enter]
员工 #5 的工作小时数：**40**[Enter]
员工 #5 的时薪：**15.65**[Enter]

每位员工的总工资如下：
员工 #1: $ 97.50
员工 #2: $ 129.30
员工 #3: $ 210.00
员工 #4: $ 750.00
员工 #5: $ 626.00

请注意，在循环中，使用相同的下标来访问两个数组。这是因为特定员工的数据存储在每个数组中的相同相对位置。例如，员工 #1 的工作小时数存储在 hours[0] 中，同一员工的薪资率存储在 payRate[0] 中。下标关联了两个数组中的数据。此概念在图 8-12 中有所说明。

### 图 8-12

![](img/9245f44394d422ccff065269d9e9978e_559_0.png)

## 检查点

- 8.8 定义以下数组：
  - A) ages，一个由 10 个 int 元素组成的数组，初始化为值 5、7、9、14、15、17、18、19、21 和 23
  - B) temps，一个由 7 个 double 元素组成的数组，初始化为值 14.7、16.3、18.43、21.09、17.9、18.76 和 26.7
  - C) alpha，一个由 8 个 char 元素组成的数组，初始化为值 'J'、'B'、'L'、'A'、'z'、'$'、'H' 和 'M'

- 8.9 指出以下每个数组定义是有效还是无效。（如果定义无效，请解释原因。）
  - A) int numbers[10] = { 0, 0, 1, 0, 0, 1, 0, 0, 1, };
  - B) int matrix[5] = {1, 2, 3, 4, 5, 6, 7};
  - C) double radi[10] = {3.2, 4.7};
  - D) int table[7] = {2, , , 27, , 45, 39};
  - E) char codes[] = {'A', 'X', '!', '2', 's'};
  - F) int blanks[];
  - G) string suit[4] = {"Clubs", "Diamonds", "Hearts", "Spades"};

### 8.10 给定以下数组定义

```
double array1[4] = {1.2, 3.2, 4.2, 5.2};
double array2[4];
```

以下语句会工作吗？如果不会，为什么？

```
array2 = array1;
```

### 8.11 给定以下数组定义：

```
int values[] = {2, 6, 10, 14};
```

以下每项会显示什么？

- A) cout << values[2];
- B) cout << ++values[0];
- C) cout << values[1]++;
- D) x = 2;
    cout << values[++x];

### 8.12 给定以下数组定义

```
int nums[5] = {1, 2, 3};
```

以下语句将显示什么？

```
cout << nums[3];
```

### 8.13 以下代码的输出是什么？

```
double balance[5] = {100.0, 250.0, 325.0, 500.0, 1100.0};
const double INT_RATE = 0.1;

cout << fixed << showpoint << setprecision(2);
for (int count = 0; count < 5; count++)
    cout << (balance[count] * INT_RATE) << endl;
```

### 8.14 以下代码的输出是什么？

```
const int SIZE = 5;
int count;
int time[SIZE] = {1, 2, 3, 4, 5},
    speed[SIZE] = {18, 4, 27, 52, 100},
    dist[SIZE];

for (count = 0; count < SIZE; count++)
    dist[count] = time[count] * speed[count];

for (count = 0; count < SIZE; count++)
{
    cout << time[count] << " ";
    cout << speed[count] << " ";
    cout << dist[count] << endl;
}

