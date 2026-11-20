

```java
19 // four-argument constructor initializes a record
20 public AccountRecordSerializable(
21 int acct, String first, String last, double bal )
22 {
23 setAccount( acct );
24 setFirstName( first );
25 setLastName( last );
26 setBalance( bal );
27 } // end four-argument AccountRecordSerializable constructor
28
29 // set account number
30 public void setAccount( int acct )
31 {
32 account = acct;
33 } // end method setAccount
34
35 // get account number
36 public int getAccount()
37 {
38 return account;
39 } // end method getAccount
40
41 // set first name
42 public void setFirstName( String first )
43 {
44 firstName = first;
45 } // end method setFirstName
46
47 // get first name
48 public String getFirstName()
49 {
50 return firstName;
51 } // end method getFirstName
52
53 // set last name
54 public void setLastName( String last )
55 {
56 lastName = last;
57 } // end method setLastName
58
59 // get last name
60 public String getLastName()
61 {
62 return lastName;
63 } // end method getLastName
64
65 // set balance
66 public void setBalance( double bal )
67 {
68 balance = bal;
69 } // end method setBalance
70

```

图 17.15 | 用于可序列化对象的 AccountRecordSerializable 类。（第 2 部分，共 3 部分。）

```java
// get balance
public double getBalance()
{
   return balance;
} // end method getBalance
} // end class AccountRecordSerializable
```

图 17.15 | 用于可序列化对象的 AccountRecordSerializable 类。（第 3 部分，共 3 部分。）

在 Serializable 类中，每个实例变量都必须是 Serializable。非 Serializable 的实例变量必须声明为 transient，以指示它们在序列化过程中应被忽略。默认情况下，所有原始类型变量都是可序列化的。对于引用类型变量，您必须检查类的文档（以及可能的其超类）以确保该类型是 Serializable。例如，Strings 是 Serializable。默认情况下，数组是可序列化的；但是，在引用类型数组中，被引用的对象可能不是。类 AccountRecordSerializable 包含私有数据成员 account、firstName、lastName 和 balance——它们全部都是 Serializable。此类还提供公共 get 和 set 方法以访问私有字段。

## 将序列化对象写入顺序访问文件

现在让我们讨论创建顺序访问文件的代码（图 17.16–17.17）。此处我们仅关注新概念。如第 17.2 节所述，程序可以通过创建流类 FileInputStream 或 FileOutputStream 的对象来打开文件。在此示例中，文件将以输出方式打开，因此程序创建一个 FileOutputStream（图 17.16 的第 21 行）。传递给 FileOutputStream 构造函数的 String 参数表示要打开的文件的名称和路径。以这种方式打开用于输出的现有文件将被截断。我们为包含序列化对象的二进制文件选择了 .ser 文件扩展名，但这不是必需的。

### 常见编程错误 17.2
如果您实际上希望保留文件，却以输出方式打开现有文件，这是一个逻辑错误。类 FileOutputStream 提供一个重载构造函数，使您能够打开文件并将数据追加到文件末尾。这将保留文件的内容。

```java
// Fig. 17.16: CreateSequentialFile.java
// Writing objects sequentially to a file with class ObjectOutputStream.
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectOutputStream;
import java.io.NoSuchElementException;
import java.util.Scanner;

import com.deitel.ch17.AccountRecordSerializable;

public class CreateSequentialFile
{
   private ObjectOutputStream output; // outputs data to file
```

图 17.16 | 使用 ObjectOutputStream 创建的顺序文件。（第 1 部分，共 3 部分。）

```java
14 // allow user to specify file name
15 public void openFile()
16 {
17 try // open file
18 {
19 output = new ObjectOutputStream(
20 new FileOutputStream( "clients.ser" ) );
21 } // end try
22
23 catch ( IOException ioException )
24 {
25 System.err.println( "Error opening file." );
26 } // end catch
27 } // end method openFile
28
29 // add records to file
30 public void addRecords()
31 {
32 AccountRecordSerializable record; // object to be written to file
33 int accountNumber = 0; // account number for record object
34 String firstName; // first name for record object
35 String lastName; // last name for record object
36 double balance; // balance for record object
37
38 Scanner input = new Scanner( System.in );
39
40 System.out.printf(
41 "%s\n%s\n%s\n%s\n%s\n",
42 "To terminate input, type the end-of-file indicator ",
43 "when you are prompted to enter input.",
44 "On UNIX/Linux/Mac OS X type <ctrl> d then press Enter",
45 "On Windows type <ctrl> z then press Enter" );
46
47 System.out.printf( "%s\n%s\n",
48 "Enter account number (> 0), first name, last name and balance.",
49 "? " );
50 while ( input.hasNext() ) // loop until end-of-file indicator
51 {
52 try // output values to file
53 {
54 accountNumber = input.nextInt(); // read account number
55 firstName = input.next(); // read first name
56 lastName = input.next(); // read last name
57 balance = input.nextDouble(); // read balance
58
59 if ( accountNumber > 0 )
60 {
61 // create new record
62 record = new AccountRecordSerializable( accountNumber,
63 firstName, lastName, balance );
64 output.writeObject( record ); // output record
65 } // end if
66     else
67     {
68         System.out.println(
69             "Account number must be greater than 0." );
70     } // end else
71     } // end try
72
73     catch ( IOException ioException )
74     {
75         System.err.println( "Error writing to file." );
76         return;
77     } // end catch
78
79     catch ( NoSuchElementException elementException )
80     {
81         System.err.println( "Invalid input. Please try again." );
82         input.nextLine(); // discard input so user can try again
83     } // end catch
84
85     System.out.printf( "%s %s%s%s", "Enter account number (>0),",
86         "first name, last name and balance.", "? " );
87     } // end while
88     } // end method addRecords
89
90     // close file and terminate application
91     public void closeFile()
92     {
93         try // close file
94         {
95             if ( output != null )
96                 output.close();
97         } // end try
98         catch ( IOException ioException )
99         {
100             System.err.println( "Error closing file." );
101             System.exit( 1 );
102         } // end catch
103     } // end method closeFile
104 } // end class CreateSequentialFile
```

图 17.16 | 使用 ObjectOutputStream 创建的顺序文件。（第 3 部分，共 3 部分。）

```java
1 // Fig. 17.17: CreateSequentialFileTest.java
2 // Testing class CreateSequentialFile.
3
4 public class CreateSequentialFileTest
5 {
6    public static void main( String[] args )
7    {
8       CreateSequentialFile application = new CreateSequentialFile();
9
10      application.openFile();
11      application.addRecords();
12   }
```

图 17.17 | 测试类 CreateSequentialFile。（第 1 部分，共 2 部分。）

```java
12 application.closeFile();
13 } // end main
14 } // end class CreateSequentialFileTest
```

```
To terminate input, type the end-of-file indicator
when you are prompted to enter input.
On UNIX/Linux/Mac OS X type <ctrl> d then press Enter
On Windows type <ctrl> z then press Enter
Enter account number (> 0), first name, last name and balance.
? 100 Bob Jones 24.98
Enter account number (> 0), first name, last name and balance.
? 200 Sue Doe -345.67
Enter account number (> 0), first name, last name and balance.
? 300 Pam White 0.00
Enter account number (> 0), first name, last name and balance.
? 400 Sam Stone -42.16
Enter account number (> 0), first name, last name and balance.
? 500 Sue Rich 224.62
Enter account number (> 0), first name, last name and balance.
? AZ
```

图 17.17 | 测试类 CreateSequentialFile。（第 2 部分，共 2 部分。）

类 FileOutputStream 提供用于将字节数组和单个字节写入文件的方法，但我们希望将对象写入文件。出于此原因，我们通过将新的 FileOutputStream 对象传递给 ObjectOutputStream 的构造函数（第 20–21 行）来将 FileOutputStream 包装在 ObjectOutputStream 中。ObjectOutputStream 对象使用 FileOutputStream 对象将对象写入文件。如果在打开文件时出现问题（例如，在空间不足的驱动器上以写入方式打开文件，或以写入方式打开只读文件），第 20–21 行可能会抛出 IOException。如果是这样，程序会显示一条错误消息（第 23–26 行）。如果没有发生异常，文件即已打开，变量 output 可用于向其中写入对象。

此程序假设数据输入正确且记录编号顺序正确。方法 addRecords（第 30–86 行）执行写入操作。第 62–63 行根据用户输入的数据创建一个 AccountRecordSerializable 对象。第 64 行调用 ObjectOutputStream 方法 writeObject 将记录对象写入输出文件。只需一条语句即可写入整个对象。

方法 closeFile（第 89–101 行）在 output 上调用 ObjectOutputStream 方法 close 以关闭对象 OutputStream 及其底层的 FileOutputStream（第 94 行）。对方法 close 的调用包含在 try 块中。如果文件无法正常关闭，方法 close 会抛出 IOException。在这种情况下，通知用户文件中的信息可能已损坏非常重要。使用包装流时，关闭最外层流也会关闭底层文件。

在图 17.17 中程序的示例执行中，我们输入了五个账户的信息——与图 17.8 所示相同的信息。程序不显示数据记录在文件中的实际外观。请记住，现在我们使用的是二进制文件，它们不可读。为验证文件是否已成功创建，下一节介绍了一个读取文件内容的程序。

