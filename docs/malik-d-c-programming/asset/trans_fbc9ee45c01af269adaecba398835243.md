

inFile.get(ch); //Line 7
cout << "Line 8: The first byte: " << ch << endl; //Line 8
//position the reading marker six bytes to the
//right of its current position
inFile.seekg(6L, ios::cur); //Line 9
inFile.get(ch); //read the character //Line 10
cout << "Line 11: Current byte read: " << ch //Line 11
<< endl;
//position the reading marker seven bytes
//from the beginning
inFile.seekg(7L, ios::beg); //Line 12
inFile.get(ch); //read the character //Line 13
cout << "Line 14: Seventh byte from the beginning: " //Line 14
<< ch << endl;
//position the reading marker 26 bytes
//from the end
inFile.seekg(-26L, ios::end); //Line 15
inFile.get(ch); //read the character //Line 16
cout << "Line 17: Byte 26 from the end: " << ch //Line 17
<< endl;
return 0; //Line 18
}

### 示例运行

- 第 8 行：第一个字节：0
- 第 11 行：当前读取的字节：7
- 第 14 行：从开头算起的第七个字节：7
- 第 17 行：从末尾算起的第 26 个字节：A

输入文件包含以下文本行：

```
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

以下程序演示了 seekg 函数如何与结构体一起工作。

## 示例 E-5

假设 customerType 结构体定义如下：

```
struct customerType
{
 char firstName[15];
 char lastName[15];
 int ID;
 double balance;
};
```

示例 E-2 中的程序创建了由某些客户数据组成的二进制文件 customer.dat。您可以使用 seekg 函数将此文件的读取位置移动到任何记录。假设 inFile 是用于打开二进制文件 customer.dat 的 ifstream 对象。

以下语句计算 customerType 结构体的大小，并将其存储在变量 custSize 中：

```
long custSize = sizeof(cust);
```

我们可以使用变量 custSize 的值将读取位置移动到文件中的特定记录。例如，考虑以下语句：

```
inFile.seekg(6 * custSize, ios::beg);
```

该语句将读取位置移动到第六个客户记录之后，即第七个客户记录之前。

以下程序进一步说明了 seekg 函数如何与结构体一起工作。

## 示例 E-6

```
//Reading a file randomly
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
void printCustData(const customerType& customer);
int main()
{
   customerType cust;
   ifstream inFile;       //Line 1
   long custSize = sizeof(cust);   //Line 3
   inFile.open("customer.dat", ios::binary);   //Line 4
   if (!inFile)           //Line 5
   {
       cout << "The input file does not exist. "
            << "The program terminates!!!" << endl; //Line 6
       return 1;                                      //Line 7
   }

   cout << fixed << showpoint << setprecision(2);     //Line 8

   //randomly read the records and output them
   inFile.seekg(6 * custSize, ios::beg);              //Line 9
   inFile.read(reinterpret_cast<char *>(&cust),
                 sizeof(cust));                         //Line 10
   cout << "Seventh customer's data: " << endl;       //Line 11
   printCustData(cust);                               //Line 12

   inFile.seekg(8 * custSize, ios::beg);              //Line 13
   inFile.read(reinterpret_cast<char *>(&cust),
                 sizeof(cust));                         //Line 14
   cout << "Ninth customer's data: " << endl;         //Line 15
   printCustData(cust);
   inFile.seekg(-8 * custSize, ios::end);             //Line 16
   inFile.read(reinterpret_cast<char *>(&cust),
                 sizeof(cust));                         //Line 17
   cout << "Eighth (from the end) customer's data: "  //Line 18
        << endl;
   printCustData(cust);                               //Line 19

   inFile.close();     //close the file             //Line 20

   return 0;                                        //Line 21
}

void printCustData(const customerType& customer)
{
    cout << " ID: " << customer.ID <<endl
         << " First Name: " << customer.firstName <<endl
         << " Last Name: " << customer.lastName <<endl
         << " Account Balance: $" << customer.balance
         << endl;
}
```

### 示例运行

```
Seventh customer's data:
ID: 22222
First Name: Jose
Last Name: Ramey
Account Balance: $25345.35
Ninth customer's data:
ID: 55555
First Name: Tommy
Last Name: Pitts
Account Balance: $892.85
Eighth (from the end) customer's data:
ID: 11111
First Name: Rita
Last Name: Gupta
Account Balance: $14863.50
```

示例 E-6 中的程序说明了 seekg 函数的工作原理。使用 seekg 函数，可以将文件中的读取位置移动到文件中的任何位置。同样，可以使用 seekp 函数将文件中的写入位置移动到任何位置。此外，还可以使用这些函数创建二进制文件，其中的数据根据变量或结构体的特定组件的值进行组织。例如，假设一个班级中最多有 100 名学生。每个学生都有一个 1 到 100 范围内的唯一 ID。使用学生 ID，我们可以创建一个随机访问二进制文件，使文件中学生的数据写入由其 ID 指定的位置。这就像将文件视为数组一样。优点是，一旦文件创建完成，就可以直接使用学生 ID 从文件中读取学生的数据。另一个优点是，文件中的数据是按 ID 排序的。

这里，我们假设学生 ID 在 1 到 100 的范围内。但是，如果您使用三位、四位或五位数作为学生 ID，而班级中只有少数学生，则文件中的数据可能会分散。换句话说，可能会使用大量空间仅来存储少数几名学生的数据。在这种情况下，会使用更高级的技术来组织数据，以便可以高效地访问。

示例 E-7 中的程序说明了如何使用学生 ID 来组织二进制文件中的数据。该程序还展示了如何输出文件。

## 示例 E-7

```
//Creating and reading a random access file.

#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;

struct studentType
{
    char firstName[15];
    char lastName[15];
    int ID;
    double GPA;
};

void printStudentData(const studentType& student);

int main()
{
    studentType st;                 //Line 1
    ifstream inFile;                //Line 2
    ofstream outFile;               //Line 3

    long studentSize = sizeof(st);  //Line 4

    //open the input file, which is a text file
    inFile.open("studentData.txt"); //Line 5

    if (!inFile)                    //Line 6
    {
        cout << "The input file does not exist. "
             << "The program terminates!!!" << endl; //Line 7
        return 1;                   //Line 8
    }

    //open a binary output file
    outFile.open("student.dat", ios::binary); //Line 9

    inFile >> st.ID >> st.firstName
           >> st.lastName >> st.GPA;          //Line 10

    while (inFile)                   //Line 11
    {
        outFile.seekp((st.ID - 1) * studentSize,
                      ios::beg);     //Line 12
        outFile.write(reinterpret_cast<const char *>(&st),
                      sizeof(st));   //Line 13
        inFile >> st.ID >> st.firstName
               >> st.lastName >> st.GPA; //Line 14
    }

    inFile.close();                  //Line 15
    inFile.clear();                  //Line 16
    outFile.close();                 //Line 17

    cout << left << setw(3) << "ID"
         << setw(16) << "First Name"
         << setw(16) << "Last Name"
         << setw(12) << "Current GPA" << endl; //Line 18
    cout << fixed << showpoint << setprecision(2); //Line 19

    //open the input file, which is a binary file
    inFile.open("student.dat", ios::binary); //Line 20

    if (!inFile)                     //Line 21
    {
        cout << "The input file does not exist. "
             << "The program terminates!!!" << endl; //Line 22
        return 1;                    //Line 23
    }
}

