

## 信用查询程序

图 14.7 使信用经理能够显示那些余额为零（即不欠公司任何款项的客户）、贷方（负）余额（即公司欠款的客户）和借方（正）余额（即因过去收到商品和服务而欠公司款项的客户）的账户信息。该程序显示一个菜单，允许信用经理输入三个选项之一以获取信用信息。选项 1 生成余额为零的账户列表。选项 2 生成贷方余额的账户列表。选项 3 生成借方余额的账户列表。选项 4 终止程序执行。输入无效选项会显示提示以输入另一个选择。第 64–65 行使程序在读取文件末尾后能够从文件开头读取。

```
// Fig. 14.7: Fig14_07.cpp
// Credit inquiry program.
#include <iostream>
#include <fstream>
#include <iomanip>
#include <string>
#include <cstdlib>
using namespace std;

enum RequestType { ZERO_BALANCE = 1, CREDIT_BALANCE, DEBIT_BALANCE, END };
int getRequest();
bool shouldDisplay( int, double );
void outputLine( int, const string &, double );

int main()
{
// ifstream constructor opens the file
ifstream inClientFile( "clients.txt", ios::in );

// exit program if ifstream could not open file
if ( !inClientFile )
{
   cerr << "File could not be opened" << endl;
   exit( EXIT_FAILURE );
} // end if

int account; // the account number
string name; // the account owner's name
double balance; // the account balance

// get user's request (e.g., zero, credit or debit balance)
int request = getRequest();

// process user's request
while ( request != END )
{
   switch ( request )
   {
```

图 14.7 | 信用查询程序。（第 1 部分，共 4 部分。）

```
case ZERO_BALANCE:
   cout << "\nAccounts with zero balances:\n";
   break;
case CREDIT_BALANCE:
   cout << "\nAccounts with credit balances:\n";
   break;
case DEBIT_BALANCE:
   cout << "\nAccounts with debit balances:\n";
   break;
} // end switch

// read account and balance from file
inClientFile >> account >> name >> balance;

// display file contents (until eof)
while ( !inClientFile.eof() )
{
   // display record
   if ( shouldDisplay( request, balance ) )
      outputLine( account, name, balance );

   // read account, name and balance from file
   inClientFile >> account >> name >> balance;
} // end inner while

inClientFile.clear(); // reset eof for next input
inClientFile.seekg( 0 ); // reposition to beginning of file
request = getRequest(); // get additional request from user
} // end outer while

cout << "End of run." << endl;
} // end main
```

```
// obtain request from user
int getRequest()
{
   int request; // request from user

   // display request options
   cout << "\nEnter request" << endl
      << " 1 - List accounts with zero balances" << endl
      << " 2 - List accounts with credit balances" << endl
      << " 3 - List accounts with debit balances" << endl
      << " 4 - End of run" << fixed << showpoint;

   do // input user request
   {
      cout << "\n?";
      cin >> request;
   } while ( request < ZERO_BALANCE || request > END );

   return request;
} // end function getRequest
```

```
// determine whether to display given record
bool shouldDisplay( int type, double balance )
{
   // determine whether to display zero balances
   if ( type == ZERO_BALANCE && balance == 0 )
      return true;

   // determine whether to display credit balances
   if ( type == CREDIT_BALANCE && balance < 0 )
      return true;

   // determine whether to display debit balances
   if ( type == DEBIT_BALANCE && balance > 0 )
      return true;

   return false;
} // end function shouldDisplay

// display single record from file
void outputLine( int account, const string &name, double balance )
{
   cout << left << setw( 10 ) << account << setw( 13 ) << name
   << setw( 7 ) << setprecision( 2 ) << right << balance << endl;
} // end function outputLine
```

输入请求
1 - 列出余额为零的账户
2 - 列出贷方余额的账户
3 - 列出借方余额的账户
4 - 结束运行
? 1
余额为零的账户：
300 White 0.00

输入请求
1 - 列出余额为零的账户
2 - 列出贷方余额的账户
3 - 列出借方余额的账户
4 - 结束运行
? 2
贷方余额的账户：
400 Stone -42.16

输入请求
1 - 列出余额为零的账户
2 - 列出贷方余额的账户
3 - 列出借方余额的账户
4 - 结束运行
? 3
借方余额的账户：
100 Jones 24.98
200 Doe 345.67
500 Rich 224.62

输入请求
1 - 列出余额为零的账户
2 - 列出贷方余额的账户
3 - 列出借方余额的账户
4 - 结束运行
? 4
结束运行。

图 14.7 | 信用查询程序。（第 4 部分，共 4 部分。）

## 14.5 更新顺序文件

如第 14.3 节所示，格式化并写入顺序文件的数据在修改时存在破坏文件中其他数据的风险。例如，如果需要将姓名“White”更改为“Worthington”，则不能直接覆盖旧姓名，否则会损坏文件。White 的记录写入文件为

```
300 White 0.00
```

如果使用较长的姓名从文件中相同位置重写此记录，则记录将变为

```
300 Worthington 0.00
```

新记录比原记录多六个字符。因此，“Worthington”中第二个“o”之后的字符将覆盖文件中下一个顺序记录的开头。问题在于，在使用流插入运算符 << 和流提取运算符 >> 的格式化输入/输出模型中，字段（因此也是记录）的大小可能不同。例如，值 7、14、–117、2074 和 27383 都是 int 类型，在内部存储相同数量的“原始数据”字节（通常 32 位机器上为四个字节，64 位机器上为八个字节）。但是，当这些整数作为格式化文本（字符序列）输出时，它们会根据实际值变成不同大小的字段。因此，格式化输入/输出模型通常不用于原地更新记录。第 14.6–14.10 节展示了如何使用固定长度记录执行原地更新。

这种更新可以笨拙地完成。例如，为了进行前述的姓名更改，顺序文件中 300 White 0.00 之前的记录可以复制到新文件，然后将更新后的记录写入新文件，再将 300 White 0.00 之后的记录复制到新文件。然后可以删除旧文件并将新文件重命名。这需要处理文件中的每条记录来更新一条记录。但是，如果在一次文件遍历中更新许多记录，这种技术是可以接受的。

## 14.6 随机访问文件

到目前为止，我们已经了解了如何创建顺序文件并搜索它们以定位信息。顺序文件不适用于即时访问应用程序，这类应用程序需要立即定位特定记录。常见的即时访问应用程序包括航空预订系统、银行系统、销售点系统、自动取款机以及其他需要快速访问特定数据的事务处理系统。一家银行可能有数十万（甚至数百万）其他客户，然而，当客户使用自动取款机时，程序会在几秒钟或更短时间内检查该客户的账户是否有足够资金。这种即时访问通过随机访问文件成为可能。随机访问文件的各个记录可以直接（并且快速）访问，而无需搜索其他记录。

如我们所说，C++ 不会对文件施加结构。因此，想要使用随机访问文件的应用程序必须自行创建它们。可以使用多种技术。也许最简单的方法是要求文件中的所有记录都具有相同的固定长度。使用相同大小的固定长度记录，使得程序可以轻松地（作为记录大小和记录键的函数）快速计算任何记录相对于文件开头的确切位置。我们很快将看到，这如何即使在大型文件中也能实现对特定记录的即时访问。

图 14.8 说明了 C++ 对由固定长度记录组成的随机访问文件的视图（在此示例中，每条记录长 100 字节）。随机访问文件就像一列火车，有许多相同大小的车厢——有些是空的，有些装有内容。

![](img/0310f3cd20c160f0738f75124d000f05_647_0.png)

数据可以插入到随机访问文件中，而不会破坏文件中的其他数据。之前存储的数据也可以更新或删除，而无需重写整个文件。在以下各节中，我们将解释如何创建随机访问文件、向文件中输入数据、按顺序和随机方式读取数据、更新数据以及删除不再需要的数据。

## 14.7 创建随机访问文件

ostream 成员函数 write 将固定数量的字节输出到指定流，起始于内存中的特定位置。当流与文件关联时，函数 write 将数据写入由放置文件位置指针指定的文件位置。istream 成员函数 read 将固定数量的字节从指定流输入到内存中从指定地址开始的区域。如果流与文件关联，函数 read 将在由“获取”文件位置指针指定的文件位置输入字节。

### 使用 ostream 成员函数 write 写入字节

当将整数写入文件时，而不是使用语句

```
outFile << number;
```

该语句对于四字节整数可能打印最少一位或最多 11 位数字（10 位数字加一个符号，每个需要一个字节的存储），我们可以使用语句

