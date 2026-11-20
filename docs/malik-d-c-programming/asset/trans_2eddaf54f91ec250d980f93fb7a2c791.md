

- 31. 以下 C++ 程序段的输出是什么？(9, 10)

```cpp
int list[] = {5, 7, 6, 4, 8, 15, 32, 40};
for (auto num: list)
    cout << num / 2 << " ";
cout << endl;
```

- 32. 以下 C++ 程序段的输出是什么？(9, 10)

```cpp
string names[] = {"Blair, Cindy", "Johnson, Chris", "Mann, Sheila"};
string str1, str2;
char ch = ',';
int pos, length;

for (auto &str: names)
{
    pos = str.find(ch);
    length = str.length();
    str1 = str.substr(0, pos);
    str2 = str.substr(pos + 2, length - pos - 1);
    str = str2 + " " + str1;
}

for (auto str: names)
    cout << str << endl;
```

- 33. 考虑以下函数声明。(9, 10)

void modifyList(int list[], int length)

在函数 modifyList 的定义中，可以使用基于范围的 for 循环来处理 list 的元素吗？请说明理由。

- 34. 给定声明：

char string15[16];

将以下语句标记为有效或无效。如果语句无效，请解释原因。(11)

a. strcpy(string15, "Hello there");
b. strlen(string15);
c. string15 = "Jacksonville";
d. cin >> string15;
e. cout << string15;
f. if (string15 > "Nice day")
    cout << string15;
g. string15[6] = 't';

- 35. 给定声明：

char str1[15];
char str2[15] = "Good day";

将以下语句标记为有效或无效。如果语句无效，请解释原因。(11, 12)

a. str1 = str2;
b. if (str1 == str2)
   cout << " Both strings are of the same length." << endl;
c. if (strlen(str1) >= strlen(str2))
   str1 = str2;
d. if (strcmp(str1, str2) < 0)
   cout << "str1 is less than str2." << endl;

- 36. 给定声明：

char name[8] = "Shelly";

如果以下语句输出 Shelly，则将其标记为 "Yes"。否则，将语句标记为 "No"，并解释为什么它不输出 Shelly。(11)

a. cout << name;
b. for (int j = 0; j < 6; j++)
   cout << name[j];
c. int j = 0;
   while (name[j] != '\0')
   cout << name[j++];
d. int j = 0;
   while (j < 8)
   cout << name[j++];

- 37. 给定声明：(11, 12)

char str1[21];
char str2[21];

a. 编写一条 C++ 语句，将 "Sunny Day" 存储在 str1 中。
b. 编写一条 C++ 语句，将 str1 的长度存储到 int 变量 length 中。
c. 编写一条 C++ 语句，将 name 的值复制到 str2 中。
d. 编写 C++ 代码，如果 str1 小于或等于 str2，则输出 str1，否则输出 str2。

- 38. 假设有以下声明：

char name[21];
char yourName[21];
char studentName[31];

将以下语句标记为有效或无效。如果语句无效，请解释原因。(11, 12, 13)

a. cin >> name;
b. cout << studentName;
c. yourName[0] = '\0';
d. yourName = studentName;
e. if (yourName == name)
   studentName = name;
f. int x = strcmp(yourName, studentName);
g. strcpy(studentName, name);
h. for (int j = 0; j < 21; j++)
   cout << name[j];

- 39. 定义一个名为 temp 的二维数组，包含三行四列，类型为 int，第一行初始化为 6、8、12、9；第二行初始化为 17、5、10、6；第三行初始化为 14、13、16、20。(15)

- 40. 假设数组 temp 如练习 39 所定义。编写 C++ 语句以完成以下任务：(15)

a. 输出 temp 第一行第一列元素的内容。
b. 输出 temp 第一行最后一列元素的内容。
c. 输出 temp 最后一行第一列元素的内容。
d. 输出 temp 最后一行最后一列元素的内容。

- 41. 考虑以下声明：(15)

```cpp
const int CAR_TYPES = 5;
const int COLOR_TYPES = 6;
double sales[CAR_TYPES][COLOR_TYPES];
```

a. 数组 sales 有多少个元素？
b. 数组 sales 的行数是多少？
c. 数组 sales 的列数是多少？
d. 若按 CAR_TYPES 汇总销售额，需要进行什么样的处理？
e. 若按 COLOR_TYPES 汇总销售额，需要进行什么样的处理？

- 42. 编写 C++ 语句以完成以下任务：(15)

a. 声明一个包含 10 行 20 列的 int 类型数组 alpha。
b. 将数组 alpha 初始化为 0。
c. 在第一行存储 1，在其余行存储 2。
d. 在第一列存储 5，并确保每个后续列中的值是前一列值的两倍。
e. 按行打印数组 alpha，每行一行。
f. 按列打印数组 alpha，每列一行。

- 43. 考虑以下声明：(15)

`int beta[3][3];`

以下每条语句执行后，beta 中存储了什么？

a.

```cpp
for (i = 0; i < 3; i++)
  for (j = 0; j < 3; j++)
    beta[i][j] = 0;
```

b.

```cpp
for (i = 0; i < 3; i++)
  for (j = 0; j < 3; j++)
    beta[i][j] = i + j;
```

c.

```cpp
for (i = 0; i < 3; i++)
  for (j = 0; j < 3; j++)
    beta[i][j] = i * j;
```

d.

```cpp
for (i = 0; i < 3; i++)
  for (j = 0; j < 3; j++)
    beta[i][j] = 2 * (i + j) % 4;
```

e.

```cpp
for (int i = 2; i >= 0; i--)
  for (int j = 0; j < 3; j++)
    beta[i][j] = (i * j) % 3;
```

- 44. 假设有以下声明：(15)

```
int times[30][7];
int speed[15][7];
int trees[100][7];
int students[50][7];
```

a. 编写函数 print 的定义，可用于输出这些数组的内容。
b. 编写 C++ 语句，调用函数 print 输出数组 times、speed、trees 和 students 的内容。

## 编程练习

- 1. 编写一个 C++ 程序，声明一个包含 50 个 double 类型元素的数组 alpha。初始化数组，使前 25 个元素等于索引变量的平方，最后 25 个元素等于索引变量的三倍。输出数组，每行打印 10 个元素。

- 2. 编写一个 C++ 函数 smallestIndex，接受一个 int 数组及其大小作为参数，并返回数组中最小元素首次出现的索引。同时，编写一个程序来测试你的函数。

- 3. 编写一个 C++ 函数 lastLargestIndex，接受一个 int 数组及其大小作为参数，并返回数组中最大元素最后一次出现的索引。同时，编写一个程序来测试你的函数。

- 4. 编写一个程序，读取一个包含学生考试成绩（范围 0–200）的文件。然后确定在以下每个分数范围内的学生人数：0–24、25–49、50–74、75–99、100–124、125–149、150–174 和 175–200。输出分数范围和学生人数。（使用以下输入数据运行你的程序：76, 89, 150, 135, 200, 76, 12, 100, 150, 28, 178, 189, 167, 200, 175, 150, 87, 99, 129, 149, 176, 200, 87, 35, 157, 189。）

- 5. 编写一个程序，提示用户输入一个字符串，并以大写字母输出该字符串。（使用字符数组存储字符串。）

- 6. 你学校的历史老师需要帮助批改一份判断题试卷。学生的 ID 和试卷答案存储在一个文件中。文件中的第一个条目包含试卷答案，形式为：TFFTFFTTTTFFFTFTFTFTFT

文件中的其他每个条目是学生 ID，后跟一个空格，后跟学生的回答。例如，条目：ABC54301 TFFTFTFT TFFTFTFTFT

表示学生 ID 为 ABC54301，第 1 题的答案是 True，第 2 题的答案是 False，以此类推。该学生未回答第 9 题。考试共有 20 道题，班级有 150 多名学生。每答对一题得两分，每答错一题扣一分，未作答得零分。编写一个程序来处理试卷数据。输出应为学生 ID，后跟答案，后跟考试分数，后跟考试等级。假设以下等级标准：90%–100%：A；80%–89.99%：B；70%–79.99%：C；60%–69.99%：D；0%–59.99%：F。

- 7. 编写一个程序，允许用户输入地方选举中五位候选人的姓氏以及每位候选人获得的票数。程序随后应输出每位候选人的姓名、获得的票数以及候选人获得的总票数百分比。你的程序还应输出选举的获胜者。示例输出如下：

| 候选人 | 获得的票数 | 总票数百分比 |
|---|---|---|
| Johnson | 5000 | 25.91 |
| Miller | 4000 | 20.73 |
| Duffy | 6000 | 31.09 |
| Robinson | 2500 | 12.95 |
| Ashton | 1800 | 9.33 |
| 总计 | 19300 | |

选举的获胜者是 Duffy。

- 8. 考虑以下函数 main：

```cpp
int main()
{
   int inStock[10][4];
   int alpha[20];
   int beta[20];
   int gamma[4] = {11, 13, 15, 17};
   int delta[10] = {3, 5, 2, 6, 10, 9, 7, 11, 1, 8};
   .
   .
   .
}
```

