

10) 以及用于访问这些字段的 set 和 get 方法。虽然本示例中的 set 方法不验证数据，但在“工业级”系统中应该这样做。

```java
// Fig. 17.4: AccountRecord.java
// AccountRecord class maintains information for one account.
package com.deitel.ch17; // packaged for reuse

public class AccountRecord
{
   private int account;
   private String firstName;
   private String lastName;
   private double balance;

   // no-argument constructor calls other constructor with default values
   public AccountRecord()
   {
      this( 0, "", "", 0.0 ); // call four-argument constructor
   } // end no-argument AccountRecord constructor

   // initialize a record
   public AccountRecord( int acct, String first, String last, double bal )
   {
      setAccount( acct );
      setFirstName( first );
      setLastName( last );
      setBalance( bal );
   } // end four-argument AccountRecord constructor

   // set account number
   public void setAccount( int acct )
   {
      account = acct;
   } // end method setAccount

   // get account number
   public int getAccount()
   {
      return account;
   } // end method getAccount

   // set first name
   public void setFirstName( String first )
   {
      firstName = first;
   } // end method setFirstName

   // get first name
   public String getFirstName()
   {
      return firstName;
   } // end method getFirstName

   // set last name
   public void setLastName( String last )
   {
      lastName = last;
   } // end method setLastName

   // get last name
   public String getLastName()
   {
      return lastName;
   } // end method getLastName

   // set balance
   public void setBalance( double bal )
   {
      balance = bal;
   } // end method setBalance

   // get balance
   public double getBalance()
   {
      return balance;
   } // end method getBalance
} // end class AccountRecord
```

## 图 17.4 | AccountRecord 类为一个账户维护信息。（第 2 部分，共 2 部分）

要编译 AccountRecord 类，请打开命令窗口，将目录更改为本章的 fig17_05 目录（其中包含 AccountRecord.java），然后键入：

```
javac -d . AccountRecord.java
```

这会将 AccountRecord.class 放入其包目录结构中，并将包放在包含本章所有示例的 ch17 文件夹中。编译 AccountRecord 类（或本章中将被重用的任何其他类）时，应将它们放在一个共同目录中。编译或执行使用 AccountRecord 类的类（例如，图 17.5 中的 CreateTextFile）时，必须同时为 javac 和 java 指定命令行参数 -classpath，如下所示：

```
javac -classpath .:c:\examples\ch17 CreateTextFile.java
java -classpath .:c:\examples\ch17 CreateTextFile
```

当前目录（用 . 指定）包含在类路径中，以确保编译器可以定位与正在编译的类位于同一目录中的其他类。前面命令中使用的路径分隔符必须适合您的平台——Windows 上为分号 (;)，UNIX/Linux/Mac OS X 上为冒号 (:)。前面的命令假设包含 AccountRecord 的包位于 Windows 计算机的目录 C:\examples\ch17 中。

## CreateTextFile 类

现在让我们来看看 CreateTextFile 类（图 17.5）。第 14 行声明了 Formatter 变量 output。如第 17.2 节所述，Formatter 对象输出格式化的字符串，使用与方法 System.out.printf 相同的格式化功能。Formatter 对象可以输出到各种位置，例如屏幕或文件，如本示例所示。Formatter 对象在 openFile 方法（第 17–34 行）的第 21 行实例化。第 21 行使用的构造函数接受一个参数——一个包含文件名（包括其路径）的字符串。如果未指定路径（如本示例所示），JVM 假设文件位于执行程序的目录中。对于文本文件，我们使用 .txt 文件扩展名。如果文件不存在，将创建它。如果打开现有文件，其内容将被截断——文件中的所有数据都将被丢弃。此时文件已打开以供写入，生成的 Formatter 对象可用于将数据写入文件。

```java
1 // Fig. 17.5: CreateTextFile.java
2 // Writing data to a sequential text file with class Formatter.
3
4 import java.io.FileNotFoundException;
5 import java.lang.SecurityException;
6 import java.util.Formatter;
7 import java.util.FormatterClosedException;
8 import java.util.NoSuchElementException;
9 import java.util.Scanner;
10
11 import com.deitel.ch17.AccountRecord;
12
13 public class CreateTextFile
14 {
15 private Formatter output; // object used to output text to file
16
17 // enable user to open file
18 public void openFile()
19 {
20 try
21 {
22 output = new Formatter( "clients.txt" ); // open the file
23 } // end try
24 catch ( SecurityException securityException )
25 {
26 System.err.println(
27 "You do not have write access to this file." );
28 System.exit( 1 ); // terminate the program
29 } // end catch
30 catch ( FileNotFoundException fileNotFoundException )
31 {
32 System.err.println( "Error opening or creating file." );
33 System.exit( 1 ); // terminate the program
34 } // end catch
35 } // end method openFile
36
37 // add records to file
38 public void addRecords()
39 {
40 AccountRecord record = new AccountRecord();
```

## 图 17.5 | 使用 Formatter 类将数据写入顺序文本文件。（第 1 部分，共 3 部分）

```java
Scanner input = new Scanner( System.in );

System.out.printf( "%s\n%s\n%s\n%s\n\n",
"To terminate input, type the end-of-file indicator ",
"when you are prompted to enter input.",
"On UNIX/Linux/Mac OS X type <ctrl> d then press Enter",
"On Windows type <ctrl> z then press Enter" );

System.out.printf( "%s\n%s\n",
"Enter account number (> 0), first name, last name and balance.",
"? " );

while ( input.hasNext() ) // loop until end-of-file indicator
{
// output values to file
try // retrieve data to be output
{
record.setAccount( input.nextInt() ); // read account number
record.setFirstName( input.next() ); // read first name
record.setLastName( input.next() ); // read last name
record.setBalance( input.nextDouble() ); // read balance

if ( record.getAccount() > 0 )
{
// write new record
output.format( "%d %s %s %.2f\n", record.getAccount(),
record.getFirstName(), record.getLastName(),
record.getBalance() );
} // end if
else
{
System.out.printf(
"Account number must be greater than 0." );
} // end else
} // end try
catch ( FormatterClosedException formatterClosedException )
{
System.err.println( "Error writing to file." );
return;
} // end catch
catch ( NoSuchElementException elementException )
{
System.err.println( "Invalid input. Please try again." );
input.nextLine(); // discard input so user can try again
} // end catch

System.out.printf( "%s \n%s\n", "Enter account number (>0),",
"first name, last name and balance.", "? " );
} // end while
} // end method addRecords
```

```java
93 // close file
94 public void closeFile()
95 {
96 if ( output != null )
97 output.close();
98 } // end method closeFile
99 } // end class CreateTextFile
```

## 图 17.5 | 使用 Formatter 类将数据写入顺序文本文件。（第 3 部分，共 3 部分）

第 23–28 行处理 SecurityException，如果用户没有权限将数据写入文件，则会发生此异常。第 29–33 行处理 FileNotFoundException，如果文件不存在且无法创建新文件，则会发生此异常。如果打开文件时出错，也可能发生此异常。在两个异常处理程序中，我们调用静态方法 System.exit 并传递值 1。该方法终止应用程序。向方法 exit 传递参数 0 表示程序成功终止。非零值（如本示例中的 1）通常表示发生了错误。此值将传递给执行程序的命令窗口。如果程序在 Windows 系统的批处理文件或 UNIX/Linux/Mac OS X 系统的 shell 脚本中执行，则该参数很有用。批处理文件和 shell 脚本提供了一种按顺序执行多个程序的便捷方式。当第一个程序结束时，下一个程序开始执行。可以在批处理文件或 shell 脚本中使用方法 exit 的参数来确定是否应执行其他程序。有关批处理文件或 shell 脚本的更多信息，请参阅操作系统的文档。

addRecords 方法（第 37–91 行）提示用户输入每条记录的各个字段，或在数据输入完成时输入结束文件键序列。图 17.6 列出了各种计算机系统输入结束文件的键组合。

| 操作系统 | 键组合 |
|---|---|
| UNIX/Linux/Mac OS X | <Enter> <Ctrl> d |
| Windows | <Ctrl> z |

## 图 17.6 | 结束文件键组合。

第 40 行创建一个 AccountRecord 对象，用于存储用户输入的当前记录的值。第 42 行创建一个 Scanner 对象以从键盘读取用户输入。第 44–48 行和第 50–52 行提示用户输入。

第 54 行使用 Scanner 方法 hasNext 来确定是否已输入结束文件键组合。循环执行直到 hasNext 遇到结束文件。

第 59–62 行从用户读取数据，将记录信息存储在 AccountRecord 对象中。如果数据格式不正确（例如，期望 int 时为 String）或输入中没有更多数据，每条语句都会抛出 NoSuchElementException（在第 82–86 行处理）。如果账户号大于 0（第 64 行），则使用方法 format 将记录的信息写入 clients.txt（第 67–69 行），该方法可以执行与前面章节中广泛使用的 System.out.printf 方法相同的格式化。方法 format 将格式化的字符串输出到输出目标

