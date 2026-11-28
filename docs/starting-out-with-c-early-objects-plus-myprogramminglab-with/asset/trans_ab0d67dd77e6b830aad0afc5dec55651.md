

您也可以使用另一个向量中的值来初始化向量。例如，如果set1是一个已经包含值的int向量，则以下语句将创建一个名为set2的新向量，它是set1的精确副本。

```
vector<int> set2(set1);
```

执行此语句后，向量set2将具有相同数量的元素，并包含与set1相同的值集合。

## 表 8-2 向量定义示例

| 定义格式 | 描述 |
|---|---|
| `vector<double> values2(values1);` | 将values2定义为double向量。values1（也是double向量）的所有元素都会被复制到values2。 |
| `vector<int> scores(15);` | 将scores定义为包含15个int的向量。 |
| `vector<char> letters(25, 'A');` | 将letters定义为包含25个字符的向量。每个元素都初始化为'A'。 |
| `vector<string> names;` | 将names定义为空字符串对象向量。 |

## 在向量中存储和检索值

要将值存储在向量中已存在的元素中，可以使用数组下标运算符[ ]。程序8-22（是程序8-13的修改版）说明了这一点。

### 程序 8-22

```
1 // This program stores employee hours worked and hourly pay rates
2 // in vectors.
3 #include <iostream>
4 #include <iomanip>
5 #include <vector> // Needed to use vectors
6 using namespace std;
7
8 int main()
9 {
10 const int NUM_EMPS = 5; // Number of employees
11 vector<int> hours(NUM_EMPS); // Define a vector of integers
12 vector<double> payRate(NUM_EMPS); // Define a vector of doubles
13 double grossPay;
14 int index; // Loop counter
15
16 // Get employee work data
17 cout << "Enter the hours worked and hourly pay rates of "
18 << NUM_EMPS << " employees.\n";
19
(program continues)
```

### 程序 8-22（续）

```
20     for (index = 0; index < NUM_EMPS; index++)
21     {
22         cout << "Hours worked by employee #" << (index + 1) << ": ";
23         cin >> hours[index];
24         cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
25         cin >> payRate[index];
26     }
27
28     // Display each employee's gross pay
29     cout << "\nHere is the gross pay for each employee:\n";
30     cout << fixed << showpoint << setprecision(2);
31     for (index = 0; index < NUM_EMPS; index++)
32     {
33         grossPay = hours[index] * payRate[index];
34         cout << "Employee #" << (index + 1)
35              << ": $ " << setw(7) << grossPay << endl;
36     }
37     return 0;
}
```

### 程序输出（示例输入以粗体显示）

```
Enter the hours worked and hourly pay rates of 5 employees.
Hours worked by employee #1: [10][Enter]
Hourly pay rate for employee #1: [9.75][Enter]
Hours worked by employee #2: [15][Enter]
Hourly pay rate for employee #2: [8.62][Enter]
Hours worked by employee #3: [20][Enter]
Hourly pay rate for employee #3: [10.50][Enter]
Hours worked by employee #4: [40][Enter]
Hourly pay rate for employee #4: [18.75][Enter]
Hours worked by employee #5: [40][Enter]
Hourly pay rate for employee #5: [15.65][Enter]

Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 129.30
Employee #3: $ 210.00
Employee #4: $ 750.00
Employee #5: $ 626.00
```

请注意，程序8-22在第11行和第12行使用以下语句来定义两个向量：

```
vector<int> hours(NUM_EMPS);    // Define a vector of integers
vector<double> payRate(NUM_EMPS); // Define a vector of doubles
```

因为名为常量NUM_EMPS等于5，两个向量都以起始大小5定义。程序使用第20行到第26行的以下循环来在两个向量的每个元素中存储一个值：

```
for (index = 0; index < NUM_EMPS; index++)
{
   cout << "Hours worked by employee #" << (index + 1) << ": ";
   cin >> hours[index];
   cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
   cin >> payRate[index];
}
```

因为用户输入的值正在存储在已存在的向量元素中，程序使用数组下标运算符[]，如第23行和第25行出现的以下语句所示：

```
cin >> hours[index];
cin >> payRate[index];
```

## 使用push_back成员函数

但是，您不能使用[]运算符来访问尚不存在的向量元素。要在没有起始大小或已满的向量中存储值，应使用push_back成员函数。该函数接受一个值作为参数，并将其存储在放置在向量末尾的新元素中。（它将值“推入”向量的“末尾”。）以下示例使用push_back函数向名为numbers的int向量添加一个元素。

```
numbers.push_back(25);
```

此语句创建一个包含25的新元素，并将其放置在numbers的末尾。如果numbers之前没有元素，则新元素成为其唯一元素。

程序8-23是程序8-22的修改版。但是，此版本允许用户指定员工数量。两个向量hours和payRate在没有起始大小的情况下定义。因为这些向量没有起始元素，所以使用push_back成员函数在其中存储值。

### 程序 8-23

```
// This program stores employee hours worked and hourly pay rates
// in two vectors. It demonstrates the use of the push_back member
// function to add new elements to the vectors.
#include <iostream>
#include <iomanip>
#include <vector>
using namespace std;

int main()
{
   vector<int> hours;          // hours is an empty integer vector
   vector<double> payRate;     // payRate is an empty double vector
   double grossPay;
   int numEmployees;           // Number of employees
   int index;                  // Loop counter

   // Get the number of employees
   cout << "How many employees do you have? ";
   cin >> numEmployees;
```

### 程序 8-23（续）

```
// Input the payroll data
cout << "Enter the hours worked and hourly pay rates of the "
     << numEmployees << " employees.\n";

for (index = 0; index < numEmployees; index++)
{
   int tempHours;       // Number of hours entered
   double tempRate;     // Pay rate entered

   cout << "Hours worked by employee #" << (index + 1) << ": ";
   cin >> tempHours;
   hours.push_back(tempHours); // Add an element to hours
   cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
   cin >> tempRate;
   payRate.push_back(tempRate); // Add an element to payRate
}

// Display each employee's gross pay
cout << "\nHere is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < numEmployees; index++)
{
   grossPay = hours[index] * payRate[index];
   cout << "Employee #" << (index + 1)
        << ": $ " << setw(7) << grossPay << endl;
}
return 0;
}
```

### 程序输出（示例输入以粗体显示）

```
How many employees do you have? 3[Enter]
Enter the hours worked by 3 employees and their hourly rates.
Hours worked by employee #1: 40[Enter]
Hourly pay rate for employee #1: 12.63[Enter]
Hours worked by employee #2: 25[Enter]
Hourly pay rate for employee #2: 10.35[Enter]
Hours worked by employee #3: 45[Enter]
Hourly pay rate for employee #3: 22.65[Enter]

Here is the gross pay for each employee:
Employee #1: $ 505.20
Employee #2: $ 258.75
Employee #3: $1019.25
```

请注意，程序8-23中第40行到第45行的循环（用于计算和显示每位员工的总薪资）使用[]运算符来访问hours和payRate向量的元素。之所以可行，是因为第25行到第36行的第一个循环已经使用push_back成员函数在两个向量中创建了元素。

## 确定向量的大小

与数组不同，向量可以报告其包含的元素数量。这是通过size成员函数完成的。以下是使用size成员函数的语句示例：

```
numValues = set.size();
```

在此语句中，假设numValues是int，set是向量。语句执行后，numValues将包含set中的元素数量。

size成员函数在编写接受向量作为参数的函数时特别有用。例如，请查看showValues函数的以下代码：

```
void showValues(vector<int> vect)
{
   for (int count = 0; count < vect.size(); count++)
      cout << vect[count] << endl;
}
```

因为向量可以报告其大小，此函数不需要第二个参数来指示向量中的元素数量。程序8-24演示了此函数。

### 程序 8-24

```
1 // This program demonstrates the vector size member function.
2 #include <iostream>
3 #include <vector>
4 using namespace std;
5
6 // Function prototype
7 void showValues(vector<int>);
8
9 int main()
10 {
11    vector<int> values;
12
13    // Store a series of numbers in the vector
14    for (int count = 0; count < 7; count++)
15       values.push_back(count * 2);
16
17    // Display the numbers
18    showValues(values);
19
20    return 0;
21 }
22
(program continues)

