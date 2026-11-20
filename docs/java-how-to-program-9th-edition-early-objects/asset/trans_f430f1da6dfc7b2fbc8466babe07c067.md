

Formatter 对象——文件 clients.txt。格式字符串 "%d %s %s %.2f\n" 表示当前记录将作为整数（账号）后跟一个字符串（名）、另一个字符串（姓）和一个浮点数值（余额）存储。每条信息之间用空格分隔，双精度值（余额）输出时小数点右侧保留两位数字（由 %.2f 中的 .2 指示）。文本文件中的数据可以用文本编辑器查看，或稍后由专门读取该文件的程序检索（第 17.4.2 节）。

当执行第 67–69 行时，如果 Formatter 对象已关闭，将抛出 FormatterClosedException 异常。该异常在第 77–81 行进行处理。[注：你也可以使用类 java.io.PrintWriter 将数据输出到文本文件，该类提供 format 和 printf 方法用于输出格式化数据。]

第 94–98 行声明了方法 closeFile，用于关闭 Formatter 和底层输出文件。第 97 行通过简单调用方法 close 来关闭该对象。如果未显式调用方法 close，通常在程序执行结束时操作系统会关闭文件——这是操作系统“清理工作”的一个示例。但是，当文件不再需要时，你应始终显式关闭文件。

## 平台特定的行分隔符字符

第 67–69 行输出一行文本，后跟一个换行符 (\n)。如果使用文本编辑器打开生成的 clients.txt 文件，每条记录可能不会分行显示。例如，在记事本（Microsoft Windows）中，用户将看到一行连续的文本。这是因为不同平台使用不同的行分隔符字符。在 UNIX/Linux/Mac OS X 上，行分隔符是换行符 (\n)。在 Windows 上，它是回车和换行的组合——表示为 \r\n。你可以在格式控制字符串中使用 %n 格式说明符来输出平台特定的行分隔符，从而确保文本文件可以在创建文件的平台上的文本编辑器中正确打开和查看。方法 System.out.println 在其参数后输出平台特定的行分隔符。此外，无论文本文件中使用哪种行分隔符，Java 程序仍然可以识别文本行并读取它们。

## 类 CreateTextFileTest

图 17.7 运行该程序。第 8 行创建一个 CreateTextFile 对象，随后用于打开文件、向其中添加记录并关闭文件（第 10–12 行）。本应用程序的示例数据如图 17.8 所示。在该程序的示例执行中，用户输入五个账户的信息，然后输入文件结束符以表示数据输入完成。示例执行未显示数据记录在文件中的实际显示方式。在下一节中，为验证文件是否已成功创建，我们展示了一个读取文件并打印其内容的程序。由于这是一个文本文件，你也可以通过在文本编辑器中打开文件来简单验证信息。

```java
// Fig. 17.7: CreateTextFileTest.java
// Testing the CreateTextFile class.

public class CreateTextFileTest
{
   public static void main( String[] args )
   {
      CreateTextFile application = new CreateTextFile();
      application.openFile();
      application.addRecords();
      application.closeFile();
   } // end main
} // end class CreateTextFileTest
```

要终止输入，在提示输入时键入文件结束符指示符。
- 在 UNIX/Linux/Mac OS X 上键入 <ctrl> d 然后按 Enter
- 在 Windows 上键入 <ctrl> z 然后按 Enter

输入账号（> 0）、名、姓和余额。
? 100 Bob Jones 24.98
输入账号（> 0）、名、姓和余额。
? 200 Steve Doe -345.67
输入账号（> 0）、名、姓和余额。
? 300 Pam White 0.00
输入账号（> 0）、名、姓和余额。
? 400 Sam Stone -42.16
输入账号（> 0）、名、姓和余额。
? 500 Sue Rich 224.62
输入账号（> 0）、名、姓和余额。
? AZ

### 图 17.7 | 测试 CreateTextFile 类。（第 2 部分，共 2 部分）。

| | | | |
|---|---|---|---|
| 100 | Bob | Jones | 24.98 |
| 200 | Steve | Doe | -345.67 |
| 300 | Pam | White | 0.00 |
| 400 | Sam | Stone | -42.16 |
| 500 | Sue | Rich | 224.62 |

### 图 17.8 | 图 17.5–17.7 中程序的示例数据。

## 17.4.2 从顺序访问文本文件读取数据

数据存储在文件中，以便在需要时可检索进行处理。第 17.4.1 节演示了如何创建用于顺序访问的文件。本节展示了如何从文本文件顺序读取数据。我们演示了如何使用类 Scanner 从文件而非键盘输入数据。

图 17.9 和 17.10 中的应用程序从第 17.4.1 节的应用程序创建的文件“clients.txt”读取记录并显示记录内容。图 17.9 第 13 行声明了一个将用于从文件检索输入的 Scanner。

```java
// Fig. 17.9: ReadTextFile.java
// This program reads a text file and displays each record.
import java.io.File;
import java.io.FileNotFoundException;
import java.lang.IllegalStateException;
import java.util.NoSuchElementException;
import java.util.Scanner;

import com.deitel.ch17.AccountRecord;

public class ReadTextFile
{
   private Scanner input;

   // enable user to open file
   public void openFile()
   {
      try
      {
         input = new Scanner( new File( "clients.txt" ) );
      } // end try
      catch ( FileNotFoundException fileNotFoundException )
      {
         System.err.println( "Error opening file." );
         System.exit( 1 );
      } // end catch
   } // end method openFile

   // read record from file
   public void readRecords()
   {
      // object to be written to screen
      AccountRecord record = new AccountRecord();

      System.out.printf( "%-10s%-12s%-12s%10s%n", "Account",
         "First Name", "Last Name", "Balance" );

      try // read records from file using Scanner object
      {
         while ( input.hasNext() )
         {
            record.setAccount( input.nextInt() ); // read account number
            record.setFirstName( input.next() ); // read first name
            record.setLastName( input.next() ); // read last name
            record.setBalance( input.nextDouble() ); // read balance

            // display record contents
            System.out.printf( "%-10d%-12s%-12s%10.2f%n",
               record.getAccount(), record.getFirstName(),
               record.getLastName(), record.getBalance() );
         } // end while
      } // end try
      catch ( NoSuchElementException elementException )
      {
         System.err.println( "File improperly formed." );
         input.close();
         System.exit( 1 );
      } // end catch

      catch ( IllegalStateException stateException )
      {
         System.err.println( "Error reading from file." );
         System.exit( 1 );
      } // end catch
   } // end method readRecords

   // close file and terminate application
   public void closeFile()
   {
      if ( input != null )
         input.close(); // close file
   } // end method closeFile
} // end class ReadTextFile
```

### 图 17.9 | 使用 Scanner 进行顺序文件读取。（第 2 部分，共 2 部分）。

```java
// Fig. 17.10: ReadTextFileTest.java
// Testing the ReadTextFile class.

public class ReadTextFileTest
{
   public static void main( String[] args )
   {
      ReadTextFile application = new ReadTextFile();

      application.openFile();
      application.readRecords();
      application.closeFile();
   } // end main
} // end class ReadTextFileTest
```

| 账号 | 名 | 姓 | 余额 |
|---|---|---|---|
| 100 | Bob | Jones | 24.98 |
| 200 | Steve | Doe | -345.67 |
| 300 | Pam | White | 0.00 |
| 400 | Sam | Stone | -42.16 |
| 500 | Sue | Rich | 224.62 |

### 图 17.10 | 测试 ReadTextFile 类。

方法 openFile（第 16–27 行）通过在第 20 行实例化一个 Scanner 对象来打开文件以供读取。我们将一个 File 对象传递给构造函数，该构造函数指定 Scanner 对象将从应用程序执行所在目录中的文件 "clients.txt" 读取。如果找不到文件，将发生 FileNotFoundException 异常。该异常在第 22–26 行进行处理。

