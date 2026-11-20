

```
//open the input file
inFile.open("ids.dat"); //Line 11
if (!inFile) //Line 12
{
    cout << "The input file does not exist. "
         << "The program terminates!!!" << endl; //Line 13
    return 1; //Line 14
}
//input the data into the array arrayID
inFile.read(reinterpret_cast<char *>(arrayID),
            sizeof(arrayID)); //Line 15
//output the data of the array arrayID
for (int i = 0; i < 5; i++) //Line 16
    cout << arrayID[i] << " "; //Line 17
cout << endl; //Line 18
//read the student's data
inFile.read(reinterpret_cast<char *>(&student),
            sizeof(student)); //Line 19
//output studentData
cout << student.ID << " " << student.firstName
     << " " << student.lastName << endl; //Line 20
inFile.close(); //close the file //Line 21
return 0; //Line 22
}
```

### 示例运行：

111111 222222 333333 444444 555555
777777 John Wilson

前面程序的输出不言自明。细节留作练习。

> 注意 在示例 E-1 的程序中，第 2 行的语句声明了结构体变量 newStudent 并对其进行初始化。因为 newStudent 有三个分量，我们希望初始化所有分量，所以在花括号中用逗号分隔指定了三个值。换句话说，结构体变量也可以在声明时进行初始化。

下一个示例程序进一步说明了如何创建二进制文件，然后从二进制文件中读取数据。

## 示例 E-2

```cpp
//Creating and reading a binary file consisting of
//bank customers' data

#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;

struct customerType
{
   char firstName[15];
   char lastName[15];
   int ID;
   double balance;
};

int main()
{
   customerType cust;                          //Line 1
   ifstream inFile;                            //Line 2
   ofstream outFile;                           //Line 3

   inFile.open("CustomerData.txt");            //Line 4

   if (!inFile)                                //Line 5
   {
      cout << "The input file does not exist. " //Line 6
            << "The program terminates!!!" << endl; //Line 6
      return 1;                                 //Line 7
   }

   outFile.open("customer.dat", ios::binary);  //Line 8

   inFile >> cust.ID >> cust.firstName >> cust.lastName
           >> cust.balance;                    //Line 9

   while (inFile)                              //Line 10
   {
      outFile.write(reinterpret_cast<const char *> (&cust),
                     sizeof(cust));             //Line 11
      inFile >> cust.ID >> cust.firstName >> cust.lastName
             >> cust.balance;                   //Line 12
   }

   inFile.close();                             //Line 13
   inFile.clear();                             //Line 14
   outFile.close();                            //Line 15
   inFile.open("customer.dat", ios::binary); //Line 16
   if (!inFile) //Line 17
   {
       cout << "The input file does not exist. " << endl; //Line 18
       cout << "The program terminates!!!" << endl; //Line 18
       return 1; //Line 19
   }

   cout << left << setw(8) << "ID"
   << setw(16) << "First Name"
   << setw(16) << "Last Name"
   << setw(10) << " Balance" << endl; //Line 20
   cout << fixed << showpoint << setprecision(2); //Line 21

   //read and output the data from the binary
   //file customer.dat
   inFile.read(reinterpret_cast<char *> (&cust),
   sizeof(cust)); //Line 22
   while (inFile) //Line 23
   {
       cout << left << setw(8) << cust.ID
       << setw(16) << cust.firstName
       << setw(16) << cust.lastName
       << right << setw(10) << cust.balance
       << endl; //Line 24
       inFile.read(reinterpret_cast<char *> (&cust),
       sizeof(cust)); //Line 25
   }

   inFile.close(); //close the file //Line 26

   return 0; //Line 27
}
```

### 示例运行：

| ID | 名 | 姓 | 余额 |
|---|---|---|---|
| 77234 | Ashley | White | 4563.50 |
| 12345 | Brad | Smith | 128923.45 |
| 87123 | Lisa | Johnson | 2345.93 |
| 81234 | Sheila | Robinson | 674.00 |
| 11111 | Rita | Gupta | 14784.50 |
| 23422 | Ajay | Kapoor | 72682.90 |
| 22222 | Jose | Ramey | 25345.35 |
| 54234 | Sheila | Duffy | 65222.00 |
| 55555 | Tommy | Pitts | 892.85 |
| 23452 | Salma | Quade | 2812.90 |
| 32657 | Jennifer | Ackerman | 9823.89 |
| 82722 | Steve | Sharma | 78932.00 |

## 随机文件访问

在第 3 章和前一节中，你学习了如何从文件读取数据以及向文件写入数据。具体来说，你使用 ifstream 对象从文件读取数据，使用 ofstream 对象向文件写入数据。但是，文件是按顺序读取和/或写入的。按顺序从文件读取数据对于各种应用来说效果不佳。例如，考虑一个处理银行客户数据的程序。通常，银行中有成千上万甚至数百万客户。假设我们想要访问包含此类数据的文件中的客户数据，例如，用于账户更新。如果数据是按顺序访问的，从第一个位置开始读取，直到找到所需客户的数据，这个过程可能会非常耗时。同样，在航空公司的预订系统中，按顺序访问乘客的预订信息也可能非常耗时。在这种情况下，数据检索必须高效。一种方便的方法是能够从文件中随机读取数据，也就是说，随机访问文件中的任何记录。

在前一节中，你学习了如何使用流函数 read 读取特定数量的字节，以及使用函数 write 写入特定数量的字节。

流函数 seekg 用于将读取位置移动到文件中的任何字节。使用函数 seekg 的一般语法是：

```
fileVariableName.seekg(offset, position);
```

流函数 seekp 用于将写入位置移动到文件中的任何字节。使用函数 seekp 的一般语法是：

```
fileVariableName.seekp(offset, position);
```

offset 指定读取/写入位置要移动的字节数，position 指定从哪里开始偏移。offset 可以从文件开头、文件末尾或文件中的当前位置计算。此外，offset 是偏移量的长整数表示。表 E-3 显示了可用于 position 的值。

| position | 说明 |
|---|---|
| ios::beg | 偏移量从文件开头计算。 |
| ios::cur | 偏移量从文件中读取标记的当前位置计算。 |
| ios::end | 偏移量从文件末尾计算。 |

## 示例 E-3

假设你有以下文本行存储在文件中，例如 digitsAndLetters.txt：

```
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

另外，假设 inFile 是一个 ifstream 对象，并且文件 digitsAndLetters.txt 已使用对象 inFile 打开。每个字符使用一个字节存储。此外，第一个字符的位置是 0。

| 语句 | 说明 |
|---|---|
| `inFile.seekg(10L, ios::beg);` | 将 inFile 的读取位置设置为第 11 个字节（字符），位于位置 10。也就是说，它将读取位置设置在数字 9 之后或字母 A 之前。 |
| `inFile.seekg(5L, ios::cur);` | 将 inFile 的读取位置相对于当前位置向右移动五个字节。 |
| `inFile.seekg(-6L, ios::end);` | 将 inFile 的读取位置设置为从末尾算起的第六个字节（字符）。也就是说，它将读取位置设置在字母 U 之前。 |

下一个示例程序进一步说明了函数 seekg 和 seekp 的工作原理。

## 示例 E-4

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    char ch;
    ifstream inFile;    //Line 1
    inFile.open("digitsAndAlphabet.txt");    //Line 2
    if (!inFile)    //Line 3
    {
        cout << "The input file does not exist. "
             << "The program terminates!!!!" << endl;    //Line 4
        return 1;    //Line 5
    }    //Line 6
```

