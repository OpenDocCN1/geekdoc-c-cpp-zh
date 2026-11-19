

```
c. s1[0]
d. s1[0] < s2[0]
e. strcpy(s1, s2)
f. strcmp(s1, s2)
g. strlen(s1)
```

## 关键术语

| 术语 | 页码 | 术语 | 页码 |
|---|---|---|---|
| 数组 | 286 | C字符串 | 312 |
| 数组大小说明符 | 287 | 索引 | 287 |
| 数组索引 | 288 | 线性查找 | 306 |
| 数组初始化器 | 289 | 空终止符 ('\0') | 312 |
| 二分查找 | 306 | 选择排序 | 310 |
| const 数组 | 300 | | |

## 章节摘要

- 1. 数组存储同一类型的值列表。
- 2. 数组使用以下语法声明：
  `elementType arrayName[size]`
- 3. 数组中的每个元素使用以下语法表示：`arrayName[index]`。
- 4. 索引必须是整数或整数表达式。
- 5. 数组索引从0开始，意味着第一个元素的索引为0。
- 6. 程序员常常错误地使用索引1而不是0来引用数组中的第一个元素。这会导致*索引离一错误*。
- 7. 使用超出边界的索引访问数组元素会导致越界错误。
- 8. 越界是一个严重错误，但C++编译器不会自动检查它。
- 9. C++有一种简写表示法，称为*数组初始化器*，它在单个语句中使用以下语法声明并初始化数组：
  `elementType arrayName[] = {value0, value1, ..., valuek};`
- 10. 当将数组传递给函数时，数组的起始地址会传递给函数中的数组参数。
- 11. 当将数组参数传递给函数时，通常还应在另一个参数中传递大小，以便函数知道数组中有多少个元素。
- 12. 可以指定`const`数组参数以防止数组被意外修改。
- 13. 以空终止符结尾的字符数组称为C字符串。
- 14. 字符串字面量是一个C字符串。
- 15. C++提供了几个用于处理C字符串的函数。
- 16. 可以使用strlen函数获取C字符串的长度。
- 17. 可以使用strcpy函数将C字符串复制到另一个C字符串。
- 18. 可以使用strcmp函数比较两个C字符串。
- 19. 可以使用itoa函数将整数转换为C字符串，并使用atoi将字符串转换为整数。

## 测验

在www.cs.armstrong.edu/liang/cpp3e/quiz.html上在线回答本章的测验。

## 编程练习

### 第7.2–7.4节

- 7.1 (Assign grades) 编写一个程序，读取学生分数，获取最高分，然后根据以下方案分配等级：

```
Grade is A if score is >= best - 10;
Grade is B if score is >= best - 20;
Grade is C if score is >= best - 30;
Grade is D if score is >= best - 40;
Grade is F otherwise.
```

程序提示用户输入学生总数，然后提示用户输入所有分数，最后显示等级。以下是示例运行：

```
Enter the number of students: 4 [Enter]
Enter 4 scores: 40 55 70 58 [Enter]
Student 0 score is 40 and grade is C
Student 1 score is 55 and grade is B
Student 2 score is 70 and grade is A
Student 3 score is 58 and grade is B
```

- 7.2 (Largest and Smallest integers) 编写一个程序，读取6个整数并显示其中最大和最小的整数。

- 7.3 (Count occurrence of numbers) 编写一个程序，读取最多100个介于1和100之间的整数并统计每个数字出现的次数。假设输入以0结束。以下是程序的示例运行：

```
Enter the integers between 1 and 100: 2 5 6 5 4 3 23 43 2 0 [Enter]
2 occurs 2 times
3 occurs 1 time
4 occurs 1 time
5 occurs 2 times
6 occurs 1 time
23 occurs 1 time
43 occurs 1 time
```

请注意，如果一个数字出现多次，输出中将使用复数形式“times”。

- **7.4** (Count the number of Vowels and Consonants) 编写一个程序，读取不特定数量的大写或小写字母，并确定其中有多少是元音，有多少是辅音。输入零表示输入结束。

- **7.5** (Print distinct numbers) 编写一个程序，读取10个数字并显示不同的数字（即，如果一个数字出现多次，则仅显示一次）。（提示：读取一个数字，如果它是新的，则将其存储到数组中。如果该数字已经在数组中，则丢弃它。输入后，数组包含不同的数字。）以下是程序的示例运行：

```
Enter ten numbers: 1 2 3 2 1 6 3 4 5 2 [Enter]
The distinct numbers are: 1 2 3 6 4 5
```

- *7.6 (Revise Listing 5.17, PrimeNumber.cpp) Listing 5.17通过检查2、3、4、5、6、...、n/2是否为约数来确定数字n是否为素数。如果找到约数，则n不是素数。确定n是否为素数的更有效方法是检查小于或等于√n的任何素数是否能整除n。如果不能，则n是素数。使用此方法重写Listing 5.17以显示前50个素数。您需要使用数组来存储素数，并稍后使用它们来检查它们是否可能是n的约数。

- *7.7 (Sum of Even random numbers) 编写一个程序，生成介于0和25之间的二十五个随机整数并显示偶数整数的和。（提示：使用rand() % 25生成介于0和25之间的随机整数。使用包含25个整数的数组，例如num，来存储生成的介于0和25之间的随机整数。）

### 第7.5–7.7节

- 7.8 (Product of an array) 编写两个重载函数，返回数组中元素的乘积，函数头如下：

```
int product(const int array[], int size);
double product(const double array[], int size);
```

编写一个测试程序，提示用户输入3个double值，调用此函数，并显示这些值的乘积。

- 7.9 (Find the smallest element) 编写一个函数，使用以下函数头查找double值数组中的最小元素：

```
double min(double array[], int size)
```

编写一个测试程序，提示用户输入10个数字，调用此函数，并显示最小值。以下是程序的示例运行：

![](img/ee1edca5e149dc7b6a059a942086b278_324_0.png)

- 7.10 (Find the index of the largest element) 编写一个函数，返回整数数组中最大元素的索引。如果有多个这样的元素，返回最大索引。使用以下函数头：

```
int indexOfLargestElement(double array[], int size)
```

编写一个测试程序，提示用户输入15个数字，调用此函数以返回最大元素的索引，并显示该索引。

- *7.11 (Statistics: compute deviation) 编程练习5.47计算数字的标准差。本练习使用一个不同但等效的公式来计算n个数字的标准差。

![](img/ee1edca5e149dc7b6a059a942086b278_324_1.png)

要使用此公式计算偏差，必须使用数组存储各个数字，以便在获得平均值后可以使用它们。

您的程序应包含以下函数：

```
// Compute the mean of an array of double values
double mean(const double x[], int size)
```

```
// Compute the deviation of double values
double deviation(const double x[], int size)
```

编写一个测试程序，提示用户输入10个数字并显示平均值和偏差，如以下示例运行所示：

![](img/ee1edca5e149dc7b6a059a942086b278_324_2.png)

### 第7.8-7.9节

- 7.12 (Execution time) 编写一个程序，随机生成一个包含100000个整数的数组和一个键。估计调用清单7.9中的linearSearch函数的执行时间。对数组进行排序，并估计调用清单7.10中的binarySearch函数的执行时间。您可以使用以下代码模板来获取执行时间：

```
long startTime = time(0);
perform the task;
long endTime = time(0);
long executionTime = endTime - startTime;
```

