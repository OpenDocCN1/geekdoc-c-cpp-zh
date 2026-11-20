

```cpp
double childTicketPrice;
int noOfAdultTicketsSold;
int noOfChildTicketsSold;
double percentDonation;
double grossAmount;
double amountDonated;
double netSaleAmount;

cout << fixed << showpoint << setprecision(2); //Step 2
cout << "Enter the movie name: "; //Step 3
getline(cin, movieName); //Step 4
cout << endl; //Step 4

cout << "Enter the price of an adult ticket: "; //Step 5
cin >> adultTicketPrice; //Step 6
cout << endl; //Step 6

cout << "Enter the price of a child ticket: "; //Step 7
cin >> childTicketPrice; //Step 8
cout << endl; //Step 8

cout << "Enter the number of adult tickets "
<< "sold: "; //Step 9
cin >> noOfAdultTicketsSold; //Step 10
cout << endl; //Step 10

cout << "Enter the number of child tickets "
<< "sold: "; //Step 11
cin >> noOfChildTicketsSold; //Step 12
cout << endl; //Step 12

cout << "Enter the percentage of donation: "; //Step 13
cin >> percentDonation; //Step 14
cout << endl; //Step 14

//Step 15
grossAmount = adultTicketPrice * noOfAdultTicketsSold +
childTicketPrice * noOfChildTicketsSold;

//Step 16
amountDonated = grossAmount * percentDonation / 100;
netSaleAmount = grossAmount - amountDonated; //Step 17

//Step 18: Output results
cout << "*******************************" << endl;
cout << "*" << "*******************************" << endl;
cout << setfill('.') << left << setw(35) << "Movie Name: "
<< right << " " << movieName << endl;
cout << left << setw(35) << "Number of Tickets Sold: "
     << setfill(' ') << right << setw(10)
     << noOfAdultTicketsSold + noOfChildTicketsSold
     << endl;
cout << setfill('.') << left << setw(35)
     << "Gross Amount: "
     << setfill(' ') << right << " $"
     << setw(8) << grossAmount << endl;
cout << setfill('.') << left << setw(35)
     << "Percentage of Gross Amount Donated: "
     << setfill(' ') << right << " %" << endl;
cout << setfill('.') << left << setw(35)
     << "Amount Donated: "
     << setfill(' ') << right << " $"
     << setw(8) << amountDonated << endl;
cout << setfill('.') << left << setw(35) << "Net Sale: "
     << setfill(' ') << right << " $"
     << setw(8) << netSaleAmount << endl;

return 0;
}
```

示例运行：在此示例运行中，用户输入部分已高亮显示。

请输入电影名称：Journey to Mars
请输入成人票价格：4.50
请输入儿童票价格：3.00
请输入售出的成人票数量：800
请输入售出的儿童票数量：1850
请输入捐赠百分比：10

******************************************************************
电影名称：........................ Journey to Mars
售出票数：.......................... 2650
总金额：............................ $ 9150.00
捐赠占总金额的百分比：10.00%
捐赠金额：.......................... $ 915.00
净销售额：.......................... $ 8235.00

请注意，输出的前六行用于获取生成最后六行输出所需的数据。

## 编程示例：学生成绩

编写一个程序，读取学生姓名及随后的五个测试成绩。程序应输出学生姓名、五个测试成绩以及平均测试成绩。平均测试成绩保留两位小数输出。

要读取的数据存储在名为 test.txt 的文件中。输出应存储在名为 testavg.out 的文件中。

**输入** 包含学生姓名和五个测试成绩的文件。示例输入为：

Andrew Miller 87.50 89 65.75 37 98.50

**输出** 学生姓名、五个测试成绩以及五个测试成绩的平均值，保存到文件中。

## 问题分析与算法设计

要计算五个测试成绩的平均值，需将五个测试成绩相加，然后将总和除以 5。输入数据的形式如下：学生姓名后跟五个测试成绩。因此，必须先读取学生姓名，再读取五个测试成绩。此问题分析转化为以下算法：

- 1. 读取学生姓名和五个测试成绩。
- 2. 输出学生姓名和五个测试成绩。
- 3. 计算平均值。
- 4. 输出平均值。

平均测试成绩以固定小数格式保留两位小数输出。

## 变量

程序需要读取学生的名和姓以及五个测试成绩。因此，需要两个变量来存储学生姓名，五个变量来存储五个测试成绩。

要计算平均值，必须将五个测试成绩相加，然后将总和除以 5。因此，需要一个变量来存储平均测试成绩。此外，因为输入数据在文件中，需要一个 ifstream 变量来打开输入文件。因为程序输出将存储在文件中，需要一个 ofstream 变量来打开输出文件。因此，程序至少需要以下变量：

```
ifstream inFile; //input file stream variable
ofstream outFile; //output file stream variable
double test1, test2, test3, test4, test5; //variables to //read the five test scores
double average; //variable to store the average test score
string firstName; //variable to store the first name
string lastName; //variable to store the last name
```

## 主算法

在前面的章节中，我们分析了问题并确定了执行计算的公式。我们也确定了必要的变量和命名常量。现在可以扩展之前的算法来解决本编程示例开头给出的问题：

- 1. 声明变量。
- 2. 打开输入文件。
- 3. 打开输出文件。
- 4. 要以带小数点和尾随零的固定小数格式输出浮点数，请设置操纵符 fixed 和 showpoint。另外，要以两位小数输出浮点数，请将精度设置为两位小数。
- 5. 读取学生姓名。
- 6. 输出学生姓名。
- 7. 读取五个测试成绩。
- 8. 输出五个测试成绩。
- 9. 计算平均测试成绩。
- 10. 输出平均测试成绩。
- 11. 关闭输入和输出文件。

由于此程序从文件读取数据并向文件输出数据，必须包含头文件 fstream。由于程序将平均测试成绩输出到两位小数，需要将精度设置为两位小数。因此，程序使用操纵符 setprecision，这要求包含头文件 iomanip。因为 firstName 和 lastName 是 string 变量，必须包含头文件 string。程序还包含头文件 iostream，以便在屏幕上打印一条消息，这样在程序执行期间你就不会盯着空白屏幕看。

## 完整程序清单

```
//*********************************************************************
//Author: D. S. Malik
//
//Program to calculate the average test score.
//Given a student's name and five test scores, this program
//calculates the average test score. The student's name, the
//five test scores, and the average test score are stored in
//the file testavg.out. The data is input from the file
//test.txt.
//*********************************************************************

#include <iostream>
#include <fstream>
#include <iomanip>
#include <string>

using namespace std;

int main()
{
    //Declare variables; Step 1
    ifstream inFile;
    ofstream outFile;

    double test1, test2, test3, test4, test5;
    double average;

    string firstName;
    string lastName;

    inFile.open("test.txt");    //Step 2
    outFile.open("testavg.out");    //Step 3

    outFile << fixed << showpoint;    //Step 4
    outFile << setprecision(2);    //Step 4

    cout << "Processing data" << endl;

    inFile >> firstName >> lastName;    //Step 5
    outFile << "Student name: " << firstName
           << " " << lastName << endl;    //Step 6

    inFile >> test1 >> test2 >> test3
           >> test4 >> test5;    //Step 7
    outFile << "Test scores: " << setw(6) << test1
           << setw(6) << test2 << setw(6) << test3
           << setw(6) << test4 << setw(6) << test5
           << endl;    //Step 8

    average = (test1 + test2 + test3 + test4
             + test5) / 5.0;    //Step 9

    outFile << "Average test score: " << setw(6)
           << average << endl;    //Step 10

    inFile.close();    //Step 11
    outFile.close();    //Step 11

    return 0;
}
```

## 示例运行：

输入文件（文件 test.txt 的内容）：

Andrew Miller 87.50 89 65.75 37 98.50

输出文件（文件 testavg.out 的内容）：

学生姓名：Andrew Miller

测试成绩：87.50 89.00 65.75 37.00 98.50

平均测试成绩：75.55

