

## 多维数组声明

### 语法

```
Type Array_Name[Size_Dim_1][Size_Dim_2] ... [Size_Dim_Last];
```

### 示例

```
char page[30][100];
int matrix[2][3];
double three_d_picture[10][20][30];
```

按所示形式的数组声明，为数组索引的每个组合定义一个索引变量。例如，示例声明中的第二个为数组 matrix 定义了以下六个索引变量：

```
matrix[0][0], matrix[0][1], matrix[0][2],
matrix[1][0], matrix[1][1], matrix[1][2]
```

```
char page[30][100];
```

将二维数组视为数组的数组，有助于你理解 C++ 如何处理多维数组的参数。例如，以下函数接受一个数组参数（如 page），并将其打印到屏幕上：

```
void display_page(const char p[][100], int size_dimension_1)
{
    for (int index1 = 0; index1 < size_dimension_1; index1++)
    {
        //Printing one Line:
        for (int index2 = 0; index2 < 100; index2++)
        cout << p[index1][index2];
        cout << endl;
    }
}
```

注意，对于二维数组参数，未给出第一维的大小，因此必须包含一个 int 参数来指定第一维的大小。（与普通数组一样，编译器允许你通过在第一对方括号内放置一个数字来指定第一维。但是，这样的数字仅是注释；编译器会忽略任何这样的数字。）第二维的大小（以及如果超过两个维度，则所有其他维度的大小）在数组参数之后给出，如参数所示

```
const char p [] [100]
```

## 多维数组参数

当在函数标题或函数声明中给出多维数组参数时，未给出第一维的大小，但其余维度的大小必须用方括号给出。由于未给出第一维的大小，你通常需要一个额外的 int 类型参数来指定第一维的大小。以下是带有二维数组参数 p 的函数声明示例：

void get_page(char p[][100], int size_dimension_1);

如果你意识到多维数组是数组的数组，那么这条规则就开始有意义了。由于二维数组参数

```
const char p[][100]
```

是数组的数组的参数，第一维实际上是数组的索引，并且就像普通一维数组的数组索引一样被处理。第二维是基类型描述的一部分，该基类型是大小为 100 的字符数组。

### 编程示例 二维成绩程序

显示 7.14 包含一个程序，该程序使用名为 grade 的二维数组来存储然后显示小班的成绩记录。该班有四名学生，包括三次测验。显示 7.15 说明了数组 grade 如何用于存储数据。第一个数组索引用于指定学生，第二个数组索引用于指定测验。由于学生和测验的编号是从 1 而不是 0 开始的，我们必须从学生编号中减 1，从测验编号中减 1，以获得存储特定测验分数的索引变量。例如，学生 4 在测验 1 上获得的分数记录在 grade[3][0] 中。

我们的程序还使用两个普通的一维数组。数组 st_ave 将用于记录每个学生的平均测验分数。例如，程序将把 st_ave[0] 设置为学生 1 获得的测验分数的平均值，st_ave[1] 设置为学生 2 获得的测验分数的平均值，依此类推。数组 quiz_ave 将用于记录每个测验的平均分数。例如，程序将把 quiz_ave[0] 设置为测验 1 的所有学生分数的平均值，quiz_ave[1] 将记录平均

### 显示 7.14 二维数组（第 1 部分，共 3 部分）

```
1 //Reads quiz scores for each student into the two-dimensional array grade (but
2 //the input code is not shown in this display). Computes the average score
3 //for each student and the average for each quiz. Displays the quiz scores
4 //and the averages.
5 #include <iostream>
6 #include <iomanip>
7 const int NUMBER_STUDENTS = 4, NUMBER_QUIZZES = 3;
8
9 void compute_st_ave(const int grade[][NUMBER_QUIZZES], double st_ave[]);
10 //Precondition: Global constants NUMBER_STUDENTS and NUMBER_QUIZZES
11 //are the dimensions of the array grade. Each of the indexed variables
12 //grade[st_num - 1, quiz_num - 1] contains the score for student st_num on quiz
13 //quiz_num.
14 //Postcondition: Each st_ave[st_num - 1] contains the average for student
15 //st_num.
16
17 void compute_quiz_ave(const int grade[][NUMBER_QUIZZES], double quiz_ave[]);
18 //Precondition: Global constants NUMBER_STUDENTS and NUMBER_QUIZZES
19 //are the dimensions of the array grade. Each of the indexed variables
20 //grade[st_num - 1, quiz_num - 1] contains the score for student st_num on quiz
21 //quiz_num.
22 //Postcondition: Each quiz_ave[quiz_num - 1] contains the average for quiz number
23 //quiz_num.
24
25 void display(const int grade[][NUMBER_QUIZZES],
26 const double st_ave[], const double quiz_ave[]);
27 //Precondition: Global constants NUMBER_STUDENTS and NUMBER_QUIZZES are the
28 //dimensions of the array grade. Each of the indexed variables grade[st_num - 1,
29 //quiz_num - 1] contains the score for student st_num on quiz quiz_num. Each
30 //st_ave[st_num - 1] contains the average for student st_num.
31 //quiz_ave[quiz_num - 1] contains the average for quiz number quiz_num.
32 //Postcondition: All the data in grade, st_ave, and quiz_ave has been output.
33
34 int main( )
35 {
36 using namespace std;
37 int grade[NUMBER_STUDENTS][NUMBER_QUIZZES];
38 double st_ave[NUMBER_STUDENTS];
39 double quiz_ave[NUMBER_QUIZZES];
40
<The code for filling the array grade goes here, but is not shown.>
```

### 显示 7.14 二维数组（第 2 部分，共 3 部分）

```
41 compute_st_ave(grade, st_ave);
42 compute_quiz_ave(grade, quiz_ave);
43 display(grade, st_ave, quiz_ave);
44 return 0;
45 }
46 void compute_st_ave(const int grade[][NUMBER_QUIZZES], double st_ave[])
47 {
48 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
49 { //Process one st_num:
50 double sum = 0;
51 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
52 sum = sum + grade[st_num - 1][quiz_num - 1];
53 //sum contains the sum of the quiz scores for student number st_num.
54 st_ave[st_num - 1] = sum/NUMBER_QUIZZES;
55 //Average for student st_num is the value of st_ave[st_num-1]
56 }
57 }
58
59 void compute_quiz_ave(const int grade[][NUMBER_QUIZZES], double quiz_ave[])
60 {
61 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
62 { //Process one quiz (for all students):
63 double sum = 0;
64 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
65 sum = sum + grade[st_num - 1][quiz_num - 1];
66 //sum contains the sum of all students' scores on quiz number quiz_num.
67 quiz_ave[quiz_num - 1] = sum/NUMBER_STUDENTS;
68 //Average for quiz quiz_num is the value of quiz_ave[quiz_num - 1]
69 }
70 }
71
72
73 //Uses iostream and iomanip:
74 void display(const int grade[][NUMBER_QUIZZES],
75 const double st_ave[], const double quiz_ave[])
76 {
77 using namespace std;
78 cout.setf(ios::fixed);
79 cout.setf(ios::showpoint);
80 cout.precision(1);
81 cout << setw(10) << "Student"
82 << setw(5) << "Ave"
83 << setw(15) << "Quizzes\n";
84 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
85 //(Display for one st_num:
```
(继续)

### 显示 7.14 二维数组（第 3 部分，共 3 部分）

```
cout << setw(10) << st_num
<< setw(5) << st_ave[st_num - 1] << " < ";
for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
    cout << setw(5) << grade[st_num - 1][quiz_num - 1];
cout << endl;
}
cout << "Quiz averages = ";
for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
    cout << setw(5) << quiz_ave[quiz_num - 1];
cout << endl;
}
```

### 示例对话

<填充数组 grade 的对话未显示。>

| 学生 | 平均分 | 测验 |
|---|---|---|
| 1 | 10.0 | 10 10 10 |
| 2 | 1.0 | 2 0 1 |
| 3 | 7.7 | 8 6 9 |
| 4 | 7.3 | 8 4 10 |
| 测验平均分 = | | 7.0 5.0 7.5 |

### 显示 7.15 二维数组 grade

![](img/c90b04008604404dac5baf37159858ca_461_0.png)

