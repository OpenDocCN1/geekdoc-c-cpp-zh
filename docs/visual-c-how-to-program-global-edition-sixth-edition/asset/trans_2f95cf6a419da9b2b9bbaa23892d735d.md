

```
19 // display a welcome message to the GradeBook user
20 public void DisplayMessage()
21 {
22 // auto-implemented property CourseName gets the name of course
23 Console.WriteLine(
24 $"Welcome to the grade book for\n{CourseName}\n");
25 }
26
27 // perform various operations on the data
28 public void ProcessGrades()
29 {
30 // output grades array
31 OutputGrades();
32
33 // call method GetAverage to calculate the average grade
34 Console.WriteLine($"\nClass average is {GetAverage():F}");
35
36 // call methods GetMinimum and GetMaximum
37 Console.WriteLine($"Lowest grade is {GetMinimum()}");
38 Console.WriteLine($"Highest grade is {GetMaximum()}\n");
39
40 // call OutputBarChart to display grade distribution chart
41 OutputBarChart();
42 }
43
44 // find minimum grade
45 public int GetMinimum()
46 {
47 var lowGrade = grades[0]; // assume grades[0] is smallest
48
49 // loop through grades array
50 foreach (var grade in grades)
51 {
52 // if grade lower than lowGrade, assign it to lowGrade
53 if (grade < lowGrade)
54 {
55 lowGrade = grade; // new lowest grade
56 }
57 }
58
59 return lowGrade; // return lowest grade
60 }
61
62 // find maximum grade
63 public int GetMaximum()
64 {
65 var highGrade = grades[0]; // assume grades[0] is largest
66
67 // loop through grades array
68 foreach (var grade in grades)
69 {
70 {
// if grade greater than highGrade, assign it to highGrade
if (grade > highGrade)
{
    highGrade = grade; // new highest grade
}
}

return highGrade; // return highest grade
}

// determine average grade for test
public double GetAverage()
{
    var total = 0.0; // initialize total as a double

    // sum students' grades
    foreach (var grade in grades)
    {
        total += grade;
    }

    // return average of grades
    return total / grades.Length;
}

// output bar chart displaying grade distribution
public void OutputBarChart()
{
    Console.WriteLine("Grade distribution:");

    // stores frequency of grades in each range of 10 grades
    var frequency = new int[11];

    // for each grade, increment the appropriate frequency
    foreach (var grade in grades)
    {
        ++frequency[grade / 10];
    }

    // for each grade frequency, display bar in chart
    for (var count = 0; count < frequency.Length; ++count)
    {
        // output bar labels ("00-09: ", ..., "90-99: ", "100: ")
        if (count == 10)
        {
            Console.Write(" 100: ");
        }
        else
            Console.Write("{0:D2}-{1:D2}: ", count * 10, count * 10 + 9);

// display bar of asterisks
for (var stars = 0; stars < frequency[count]; ++stars)
{
    Console.Write("*" );
}
Console.WriteLine(); // start a new line of output
}
// output the contents of the grades array
public void OutputGrades()
{
    Console.WriteLine("The grades are:\n");
// output each student's grade
for (var student = 0; student < grades.Length; ++student)
{
    Console.WriteLine(
    $"Student {student + 1,2}: {grades[student],3}");
}
}
```

Fig. 8.15 | 使用数组存储测试成绩的成绩簿。（第 3 部分，共 4 部分。）
Fig. 8.15 | 使用数组存储测试成绩的成绩簿（第 4 部分，共 4 部分）。

构造函数（第 14–18 行）接收课程名称和成绩数组。当应用（例如，图 8.16 中的类 GradeBookTest）创建 GradeBook 对象时，应用会将现有的 int 数组传递给构造函数，构造函数将数组的引用赋给实例变量 grades（图 8.15，第 17 行）。grades 的大小由将数组传递给构造函数的类决定。因此，GradeBook 可以处理可变数量的成绩——数量取决于调用者数组中的元素。传递的数组中的成绩值可能是用户在键盘上输入的，也可能是从磁盘上的文件中读取的（如第 17 章所述）。在我们的测试应用中，我们只需用一组成绩值初始化一个数组（图 8.16，第 9 行）。一旦成绩存储在 GradeBook 类的实例变量 grades 中，该类的所有方法都可以根据需要访问 grades 的元素，以执行各种计算。

## 方法 ProcessGrades 和 OutputGrades

方法 ProcessGrades（图 8.15，第 29–43 行）包含一系列方法调用，其结果是输出一份汇总成绩的报告。第 32 行调用方法 OutputGrades 以显示数组 grades 的内容。方法 OutputGrades 中的第 139–143 行使用 for 语句输出学生成绩。我们使用 for 语句而不是 foreach，因为第 141–142 行使用计数器变量 student 的值将每个成绩输出到特定的学生编号旁边（参见图 8.14）。虽然数组索引从 0 开始，但教师通常会从 1 开始编号学生。因此，第 141–142 行将 student + 1 输出为学生编号，以生成成绩标签“Student 1: ”、“Student 2: ”等等。

## 方法 GetAverage

方法 ProcessGrades 接着调用方法 GetAverage（第 35 行）以获取数组中成绩的平均值。方法 GetAverage（第 82–94 行）使用 foreach 语句在计算平均值之前对数组 grades 中的值求和。foreach 标题中的迭代变量表示，在每次迭代中，grade 都会获取数组 grades 中的一个值。第 93 行中的平均值计算使用 grades.Length 来确定正在求平均的成绩数量。请注意，我们将 total 初始化为 double（0.0），因此不需要强制转换。

## 方法 GetMinimum 和 GetMaximum

方法 ProcessGrades 中的第 38–39 行分别调用方法 GetMinimum 和 GetMaximum，以确定考试中任何学生的最低成绩和最高成绩。这些方法中的每一个都使用 foreach 语句遍历数组 grades。方法 GetMinimum 中的第 51–58 行遍历数组，第 54–57 行将每个成绩与 lowestGrade 进行比较。如果成绩小于 lowestGrade，则将 lowestGrade 设置为该成绩。当第 60 行执行时，lowestGrade 包含数组中的最低成绩。方法 GetMaximum（第 64–79 行）的工作方式与方法 GetMinimum 相同。

## 方法 OutputBarChart

最后，方法 ProcessGrades 中的第 42 行调用方法 OutputBarChart 以显示成绩数据的分布图，使用的技术类似于图 8.7。在该示例中，我们通过简单查看一组成绩，手动计算了每个类别（即 0–9、10–19、...、90–99 和 100）中的成绩数量。在此示例中，第 102–108 行使用类似于图 8.8 和 8.9 的技术来计算每个类别中成绩的频率。第 102 行声明变量 frequency，并使用 11 个 int 的数组对其进行初始化，以存储每个成绩类别中成绩的频率。对于数组 grades 中的每个成绩，第 105–108 行递增 frequency 数组的相应元素。要确定要递增哪个元素，第 107 行将当前成绩除以 10，使用整数除法。例如，如果 grade 是 85，则第 107 行递增 frequency[8] 以更新 80–89 范围内的成绩计数。接下来，第 111–130 行根据数组 frequency 中的值显示条形图（参见图 8.7）。类似于图 8.7 中的第 27–30 行，图 8.15 中的第 124–127 行使用数组 frequency 中的值来确定每个条中要显示的星号数量。

## 演示 GradeBook 类的 GradeBookTest 类

图 8.16 中的第 11–12 行使用 int 数组 gradesArray（在图 8.16 的第 9 行中声明并初始化）创建 GradeBook 类（图 8.15）的一个对象。第 13 行显示欢迎消息，第 14 行调用 GradeBook 对象的 ProcessGrades 方法。输出显示了 myGradeBook 中 10 个成绩的摘要。

> **软件工程观察 8.1**
> 测试框架（或测试应用）创建要测试的类的对象并为其提供数据，这些数据可以直接使用数组初始化器放入数组中，也可以来自键盘上的用户，或来自文件（如您将在第 17 章中看到）。初始化对象后，测试框架使用对象的成员来操作数据。像这样在测试框架中收集数据，可以使类能够操作来自多个来源的数据。

```
1 // Fig. 8.16: GradeBookTest.cs
2 // Create a GradeBook object using an array of grades.
3 class GradeBookTest
4 {
```

Fig. 8.16 | 使用成绩数组创建 GradeBook 对象。（第 1 部分，共 2 部分。）

