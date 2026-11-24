

```
{
   votes[level-1][rockGroup-1]++;
   voteFile >> level >> rockGroup;
}
WriteReport(votes, name, reportFile);
WritePerRockGroup(votes, name, reportFile);
WritePerLevel(votes, reportFile);
return 0;
}
```

```
//******************************************************************
void OpenFiles(ifstream& text, ofstream& outFile)
{
   string inFileName;
   string outFileName;
   cout << "Enter the name of the file to be processed"
       << endl;
   cin >> inFileName;
   text.open(inFileName.c_str());
   cout << "Enter the name of the output file" << endl;
   cin >> outFileName;
   outFile.open(outFileName.c_str());
   outFile << "Analysis of exams on file " << inFileName
       << endl << endl;
}
```

```
//******************************************************************
void GetNames(string name[])
{
   string inputStr;
   int rockGroup;
   cout << "Enter the names of the rock groups, one per line,"
       << endl << "in the order they appear on the ballot." << endl;
   getline(cin, inputStr); // Bypass eoln
   for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
   {
      getline(cin, inputStr);
      name[rockGroup] = inputStr.substr(0,16);
   }
}
```

```
//******************************************************************
void ZeroVotes(VoteArray votes)
{
   int level;
   int rockGroup;
   for (level = 0; level < NUM_LEVELS; level++)
      for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
         votes[level][rockGroup] = 0;
}
```

```
void WriteReport(const VoteArray votes, const string name[],
   ofstream& reportFile )
{
   int level;
   int rockGroup;

   reportFile << " ";
   for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
      reportFile << setw(17) << name[rockGroup];
   reportFile << endl;

   // Print array by row
   for (level = 0; level < NUM_LEVELS; level++)
   {
      reportFile << "level" << setw(4) << level + 1;
      for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
         reportFile << setw(17) << votes[level][rockGroup];
      reportFile << endl << endl;
   }
}
```

```
void WritePerRockGroup(const VoteArray votes, const string name[],
   ofstream& reportFile)
{
   int level;
   int rockGroup;
   int total;    // Total votes for a rockGroup

   for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
   {
      total = 0;

      // Compute column sum
      for (level = 0; level < NUM_LEVELS; level++)
         total = total + votes[level][rockGroup];
      reportFile << "Total votes for "
         << setw(17) << name[rockGroup] << " :"
         << setw(3) << total << endl;
   }
   reportFile << endl;
}
```

```
void WritePerLevel(const VoteArray votes, ofstream& reportFile)
{
    int level;
    int rockGroup;
    int total;

    for (level = 0; level < NUM_LEVELS; level++)
    {
        total = 0;

        // Compute row sum
        for (rockGroup = 0; rockGroup < NUM_ROCK_GROUPS; rockGroup++)
            total = total + votes[level][rockGroup];

        reportFile << "Total votes for level"
                   << setw(3) << level + 1 << ':'
                   << setw(5) << total << endl;
    }
}
```

TESTING: 该程序使用下面列出的文件数据执行。（为了节省空间，我们将数据列为三列。）键盘输入/输出显示在文件内容下方。在此数据集中，每个级别的每个组至少有一票。案例研究后续练习 7 要求你为该程序制定完整的测试策略。

Input data on file Votes.dat:

```
1 1   3 1   3 3
1 1   4 3   4 4
1 2   3 4   4 4
1 2   3 2   4 3
1 3   3 4   4 4
1 4   3 1   4 4
2 1   2 3   4 1
2 2   4 1   4 4
2 2   4 3   4 2
2 3   4 4   2 4
2 1   3 2   4 4
```

Keyboard I/O:

```
Enter the name of the file to be processed
Votes.dat
Enter the name of the output file
Votes.out
Enter the names of the rock groups, one per line,
in the order they appear on the ballot.
Chas B Abbage
Boole's Brothers
Ada Love
Augie DeM
```

## 问题求解案例研究

Output on file Votes.out:

```
level 1 Chas B Abbage Boole's Brothers Ada Love Augie DeM
1 1 2 1 1
level 2 2 2 2 1
level 3 1 2 2 1
level 4 1 1 3 6
Total votes for Chas B Abbage: 5
Total votes for Boole's Brothers: 7
Total votes for Ada Love: 8
Total votes for Augie DeM: 9
Total votes for level 1: 5
Total votes for level 2: 7
Total votes for level 3: 6
Total votes for level 4: 11
```

## 测试与调试

## 一维数组

处理数组时最常见的错误是使用越界的数组索引。也就是说，程序试图使用小于 0 或大于数组大小减 1 的索引来访问元素。例如，给定以下声明：

```
char line[100];
int counter;
```

以下语句将打印 line 数组的 100 个元素，然后打印第 101 个值——即位于数组末尾后紧邻内存位置的值：

```
for (counter = 0; counter <= 100; counter++)
cout << line[counter];
```

此错误易于检测，因为打印了 101 个字符而不是 100 个。循环测试应为 counter < 100。

不过，访问数组时并不总是使用简单的 For 语句。假设我们在程序的另一部分将数据读入 line 数组。让我们使用一个读取到换行符的 While 语句：

```
counter = 0;
cin.get(ch);
while (ch != '\n')
{
    line[counter] = ch;
    counter++;
    cin.get(ch);
}
```

这段代码看起来足够合理，但如果输入行超过 100 个字符怎么办？在读取并存储第 100 个字符到数组后，循环继续执行，数组索引越界。字符被存储到数组末尾之后的内存位置，覆盖了其他数据值（甚至程序中的机器语言指令！）。

故事的寓意是：处理数组时，要特别注意循环终止条件的设计。始终问自己：在处理完最后一个数组元素后，循环是否可能继续运行。

每当数组索引越界时，你首先应怀疑是循环未能正确终止。第二个需要检查的是涉及基于输入数据或计算的索引的任何数组访问。当数组索引作为数据输入时，数据验证检查是绝对必要的。

## 复杂结构

如前几章和本章中许多示例所示，数据结构可以以多种方式组合：其组件为结构体的结构体、其组件为数组的结构体、其组件为结构体的数组、其组件为数组的数组（多维数组）等等。当数组和结构体组合时，关于数组元素选择运算符（[]）和结构体成员选择运算符（.）的确切位置可能会产生混淆。

为了总结这些运算符的正确位置，让我们使用本章前面介绍的 StudentRec 类型：

```
struct StudentRec
{
    string stuName;
    float gpa;
    int examScore[4];
    GradeType courseGrade;
};
```

如果声明一个 StudentRec 类型的变量，

```
StudentRec student;
```

那么选择学生第一个考试成绩（即选择 student 的 examScore 成员的第 0 个元素）的语法是什么？点运算符是一个二元（两个操作数）运算符；其左操作数表示结构体变量，其右操作数是成员名：

```
StructVariable.MemberName
```

[] 运算符是一元（一个操作数）运算符；它紧跟在表示数组的表达式之后：

```
Array[IndexExpression]
```

因此，表达式

```
student
```

表示一个结构体变量；表达式

```
student.examScore
```

表示一个数组；表达式

```
student.examScore[0]
```

表示一个整数——即 student.examScore 数组第 0 个元素中的整数。

对于结构体或类对象的数组，你必须再次确保 [] 和 . 运算符位于正确的位置。给定声明

```
StudentRec gradeBook[150];
```

我们可以使用以下表达式访问 gradeBook 数组第一个元素的 gpa 成员：

```
gradeBook[0].gpa
```

索引 [0] 正确地附加到标识符 gradeBook，因为 gradeBook 是数组名。此外，表达式

```
gradeBook[0]
```

表示一个结构体，因此点运算符选择该结构体的 gpa 成员。

## 多维数组

处理多维数组时出现的错误通常分为两大类：索引表达式顺序错误和索引范围错误。

假设我们要扩展摇滚乐队程序以容纳十个摇滚乐队和四个级别。让我们将 votes 数组声明为

```
int votes[4][10];
```

第一个维度表示级别，第二个维度表示摇滚乐队。第一种错误（索引表达式顺序错误）的示例是按以下方式打印 votes 数组：

