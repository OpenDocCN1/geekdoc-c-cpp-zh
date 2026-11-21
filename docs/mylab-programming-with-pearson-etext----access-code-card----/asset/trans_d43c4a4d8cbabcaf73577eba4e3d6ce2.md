

```cpp
#include <fstream>
#include <cstdlib>
#include "ClientData.h" // ClientData class definition
using namespace std;

int main()
{
   ofstream outCredit( "credit.dat", ios::out | ios::binary );

   // exit program if ofstream could not open file
   if ( !outCredit )
   {
      cerr << "File could not be opened." << endl;
      exit( EXIT_FAILURE );
   } // end if

   ClientData blankClient; // constructor zeros out each data member

   // output 100 blank records to file
   for ( int i = 0; i < 100; ++i )
      outCredit.write( reinterpret_cast< const char * >( &blankClient ),
         sizeof( ClientData ) );
   } // end main
```

![](img/0310f3cd20c160f0738f75124d000f05_652_0.png)

## 14.8 向随机访问文件随机写入数据

图 14.8 将数据写入文件 credit.dat，并使用 fstream 函数 seekp 和 write 的组合将数据存储在文件的精确位置。函数 seekp 将输出文件位置指针设置为文件中的特定位置，然后函数 write 输出数据。第 6 行包含图 14.9 中定义的头文件 ClientData.h，因此程序可以使用 ClientData 对象。

```cpp
// Fig. 14.12: Fig14_12.cpp
// Writing to a random-access file.
#include <iostream>
#include <fstream>
#include <cstdlib>
#include "ClientData.h" // ClientData class definition
using namespace std;

int main()
{
   int accountNumber;
   string lastName;
   string firstName;
   double balance;

   fstream outCredit( "credit.dat", ios::in | ios::out | ios::binary );

   // exit program if fstream cannot open file
   if ( !outCredit )
   {
      cerr << "File could not be opened." << endl;
      exit( EXIT_FAILURE );
   } // end if

   cout << "Enter account number (1 to 100, 0 to end input)\n? ";

   // require user to specify account number
   ClientData client;
   cin >> accountNumber;

   // user enters information, which is copied into file
   while ( accountNumber > 0 && accountNumber < 100 )
   {
      // user enters last name, first name and balance
      cout << "Enter lastname, firstname, balance\n? ";
      cin >> lastName;
      cin >> firstName;
      cin >> balance;

      // set record accountNumber, lastName, firstName and balance values
      client.setAccountNumber( accountNumber );
      client.setLastName( lastName );
      client.setFirstName( firstName );
      client.setBalance( balance );

      // seek position in file of user-specified record
      outCredit.seekp( ( client.getAccountNumber() - 1 ) *
         sizeof( ClientData ) );

      // write user-specified information in file
      outCredit.write( reinterpret_cast< const char * >( &client ),
         sizeof( ClientData ) );

      // enable user to enter another account
      cout << "\nEnter account number\n? ";
      cin >> accountNumber;
   } // end while

} // end main
```

![](img/0310f3cd20c160f0738f75124d000f05_652_1.png)

请输入账户号码（1 到 100，0 结束输入）
? 37
请输入姓、名和余额
? Barker Doug 0.00
请输入账户号码
? 79
请输入姓、名和余额
? Brown Nancy -24.54
请输入账户号码
? 96

图 14.12 | 向随机访问文件写入数据。（第 2 部分，共 3 部分。）

请输入姓、名和余额
? Stone Sam 34.98
请输入账户号码
? 88
请输入姓、名和余额
? Smith Dave 258.34
请输入账户号码
? 33
请输入姓、名和余额
? Dunn Stacey 314.33
请输入账户号码
? 0

图 14.12 | 向随机访问文件写入数据。（第 3 部分，共 3 部分。）

### 以二进制模式打开文件以进行输入和输出

第 16 行使用 fstream 对象 outCredit 打开现有的 credit.dat 文件。通过组合文件打开模式 ios::in、ios::out 和 ios::binary，以二进制模式打开该文件以进行输入和输出。以这种方式打开现有的 credit.dat 文件可确保该程序可以操作由图 14.11 的程序写入文件的记录，而不是从头开始创建文件。

### 定位文件位置指针

第 47–48 行将对象 outCredit 的输出文件位置指针定位到由以下内容计算的字节位置：

```
( client.getAccountNumber() - 1 ) * sizeof( ClientData )
```

由于账户号码介于 1 和 100 之间，在计算记录的字节位置时，会从账户号码中减去 1。因此，对于记录 1，文件位置指针将设置为文件的第 0 字节。

## 14.9 顺序读取随机访问文件

在前面的章节中，我们创建了一个随机访问文件并向其中写入了数据。在本节中，我们将开发一个程序，顺序读取该文件并仅打印包含数据的记录。这些程序会产生一个额外的好处。看看你能否确定这是什么；我们将在本节末尾揭晓。

istream 函数 read 将指定数量的字节从指定流的当前位置输入到对象中。例如，图 14.13 的第 31–32 行从与 ifstream 对象 inCredit 关联的文件中读取由 sizeof( ClientData ) 指定的字节数，并将数据存储在 client 记录中。函数 read 的第一个参数要求 char * 类型。由于 &client 是 ClientData * 类型，因此必须使用强制转换运算符 reinterpret_cast 将 &client 转换为 char *。

```cpp
1 // Fig. 14.13: Fig14_13.cpp
2 // Reading a random-access file sequentially.
3 #include <fstream>
#include <iostream>
#include <fstream>
#include <cstddef>
#include "ClientData.h" // ClientData class definition
using namespace std;

void outputLine( ostream&, const ClientData & ); // prototype

int main()
{
    ifstream inCredit( "credit.dat", ios::in | ios::binary );

    // exit program if ifstream cannot open file
    if ( !inCredit )
    {
        cerr << "File could not be opened." << endl;
        exit( EXIT_FAILURE );
    } // end if

    // output column heads
    cout << left << setw( 10 ) << "Account" << setw( 16 )
        << "Last Name" << setw( 11 ) << "First Name" << left
        << setw( 10 ) << right << "Balance" << endl;

    ClientData client; // create record

    // read first record from file
    inCredit.read( reinterpret_cast< char * >( &client ),
        sizeof( ClientData ) );

    // read all records from file
    while ( inCredit && !inCredit.eof() )
    {
        // display record
        if ( client.getAccountNumber() != 0 )
            outputLine( cout, client );

        // read next from file
        inCredit.read( reinterpret_cast< char * >( &client ),
            sizeof( ClientData ) );
    } // end while

} // end main

// display single record
void outputLine( ostream &output, const ClientData &record )
{
    output << left << setw( 10 ) << record.getAccountNumber()
        << setw( 16 ) << record.getLastName()
        << setw( 11 ) << record.getFirstName()
        << setw( 10 ) << setprecision( 2 ) << right << fixed
        << showpoint << record.getBalance() << endl;
} // end function outputLine
```

图 14.13 | 顺序读取随机访问文件：（第 1 部分，共 3 部分。）

图 14.13 | 顺序读取随机访问文件。（第 2 部分，共 3 部分。）

| 账户 | 姓 | 名 | 余额 |
|---|---|---|---|
| 29 | Brown | Nancy | -24.54 |
| 33 | Dunn | Stacey | 314.33 |
| 37 | Barker | Doug | 0.00 |
| 88 | Smith | Dave | 258.34 |
| 96 | Stone | Sam | 34.98 |

图 14.13 | 顺序读取随机访问文件：（第 3 部分，共 3 部分。）

图 14.13 顺序读取 credit.dat 文件中的每条记录，检查每条记录以确定其是否包含数据，并为包含数据的记录显示格式化输出。第 35 行的条件使用 ios 成员函数 eof 来确定何时到达文件末尾，并导致 while 语句的执行终止。此外，如果从文件读取时发生错误，循环将终止，因为 inCredit 的值为 false。从文件输入的数据由函数 outputLine（第 48–55 行）输出，该函数接受两个参数——一个 ostream 对象和要输出的 ClientData 结构。ostream 参数类型很有趣，因为任何 ostream 对象（如 cout）或 ostream 的任何派生类的对象（如 ofstream 类型的对象）都可以作为参数提供。这意味着，例如，同一函数可用于向标准输出流和文件流执行输出，而无需编写单独的函数。

我们承诺的那个额外好处是什么呢？如果你查看输出窗口，会注意到记录是按排序顺序列出的（按账户号码）。这是我们使用直接访问技术将这些记录存储在文件中的结果。使用直接访问技术进行排序速度相对较快。这种速度是通过使文件足够大以容纳可能创建的每条记录来实现的。这当然意味着文件大部分时间可能稀疏占用，导致存储浪费。这是空间-时间权衡的一个示例：通过使用大量空间，我们可以开发出快得多的排序算法。幸运的是，存储单元价格的持续降低使得这不再是一个大问题。

## 14.10 案例研究：事务处理程序

我们现在介绍一个使用随机访问文件来实现即时访问处理的大型事务处理程序（图 14.14）。该程序维护银行的账户信息。它更新现有账户、添加新账户、删除账户，并将所有当前账户的格式化列表存储在文本文件中。我们假设图 14.11 的程序已执行以将初始数据插入 credit.dat，且图 14.12 的程序已执行以插入初始数据。第 25 行通过创建一个用于以二进制格式同时进行读取和写入的 fstream 对象来打开 credit.dat 文件。

```cpp
1 // Fig. 14.14: Fig14_14.cpp
2 // This program reads a random-access file sequentially, updates
3 // data previously written to the file, creates data to be placed
4 // in the file, and deletes data previously stored in the file.
```

图 14.14 | 银行账户程序。（第 1 部分，共 6 部分。）

