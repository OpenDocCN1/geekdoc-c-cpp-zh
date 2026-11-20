

```java
131 case DEBIT BALANCE:
132     System.out.printf( "%nAccounts with debit balances:%n" );
133     break;
134 } // end switch
135
136 readRecords();
137 accountType = getRequest();
138 } // end while
139 } // end method processRequests
140 } // end class CreditInquiry
```

图 17.12 | 信用查询程序。（第 4 部分，共 4 部分。）

```java
1 // Fig. 17.13: CreditInquiryTest.java
2 // This program tests class CreditInquiry.
3
4 public class CreditInquiryTest
5 {
6    public static void main( String[] args )
7    {
8       CreditInquiry application = new CreditInquiry();
9       application.processRequests();
10   } // end main
11 } // end class CreditInquiryTest
```

图 17.13 | 测试 CreditInquiry 类。

Enter request
1 - List accounts with zero balances
2 - List accounts with credit balances
3 - List accounts with debit balances
4 - End of run
? 1

Accounts with zero balances:
300 Pam White 0.00

Enter request
1 - List accounts with zero balances
2 - List accounts with credit balances
3 - List accounts with debit balances
4 - End of run
? 2

Accounts with credit balances:
200 Steve Doe -345.67
400 Sam Stone -42.16

图 17.14 | 图 17.13 中信用查询程序的示例输出。（第 1 部分，共 2 部分。）

Enter request
1 - List accounts with zero balances
2 - List accounts with credit balances
3 - List accounts with debit balances
4 - End of run
?
3
Accounts with debit balances:
100 Bob Jones 24.98
500 Sue Rich 224.62
?
4

图 17.14 | 图 17.13 中信用查询程序的示例输出。（第 2 部分，共 2 部分。）

记录信息通过读取文件并确定每条记录是否满足所选账户类型的标准来收集。方法 processRequests（图 17.12 的第 116–139 行）调用方法 getRequest 来显示菜单选项（第 119 行），将用户输入的数字转换为 MenuOption，并将结果存储在 MenuOption 变量 accountType 中。第 121–139 行循环，直到用户指定程序应终止。第 123–134 行为当前要输出到屏幕的记录集显示标题。第 136 行调用方法 readRecords（第 22–67 行），该方法遍历文件并读取每条记录。

方法 readRecords 的第 30 行使用 Scanner 打开文件以供读取。每次调用此方法时，都会使用新的 Scanner 对象打开文件以供读取，以便我们可以再次从文件开头读取。第 34–37 行读取一条记录。第 40 行调用方法 shouldDisplay（第 70–85 行）以确定当前记录是否满足请求的账户类型。如果 shouldDisplay 返回 true，则程序显示账户信息。当到达文件结束标记时，循环终止，第 65 行调用 Scanner 的 close 方法来关闭 Scanner 和文件。请注意，这发生在 finally 块中，无论文件是否成功读取，该块都会执行。读取所有记录后，控制权返回到方法 processRequests，并再次调用 getRequest（第 137 行）以获取用户的下一个菜单选项。图 17.13 包含方法 main，并在第 9 行调用方法 processRequests。

### 17.4.4 更新顺序访问文件

许多顺序文件中的数据在修改时存在破坏文件中其他数据的风险。例如，如果需要将姓名“White”更改为“Worthington”，则不能简单地覆盖旧姓名，因为新姓名需要更多空间。White 的记录写入文件为

```
300 Pam White 0.00
```

如果使用新姓名从文件中的同一位置重写该记录，则记录将变为

```
300 Pam Worthington 0.00
```

新记录比原记录大（字符更多）。“Worthington”中第二个“o”之后的字符将覆盖文件中下一条顺序记录的开头。这里的问题是，文本文件中的字段——因此记录——的大小可能不同。例如，7、14、–117、2074 和 27383 在内部都是占用相同字节数（4）的 int，但在屏幕上显示或作为文本写入文件时，它们的字段大小不同。因此，顺序访问文件中的记录通常不会原地更新。相反，通常会重写整个文件。要对姓名进行上述更改，300 Pam White 0.00 之前的记录将被复制到新文件，新记录（其大小可以与被替换的记录不同）将被写入，300 Pam White 0.00 之后的记录将被复制到新文件。仅为了更新一条记录而重写整个文件是不经济的，但如果需要更新大量记录，则是合理的。

## 17.5 对象序列化。

在第 17.4 节中，我们演示了如何将 AccountRecord 对象的各个字段作为文本写入文件，以及如何从文件读取这些字段并将其值放入内存中的 AccountRecord 对象。在示例中，AccountRecord 用于汇总一条记录的信息。当 AccountRecord 的实例变量输出到磁盘文件时，某些信息会丢失，例如每个值的类型。例如，如果从文件中读取值“3”，则无法判断它来自 int、String 还是 double。磁盘上只有数据，没有类型信息。如果要读取此数据的程序“知道”数据对应的对象类型，则数据会直接读入该类型的对象中。例如，在第 17.4.2 节中，我们知道正在输入一个 int（账号），接着是两个 String（名和姓）和一个 double（余额）。我们还知道这些值由空格分隔，每行只有一条记录。有时我们不会确切知道文件中数据的存储方式。在这种情况下，我们想要从文件中读取或写入整个对象。Java 提供了一种这样的机制，称为对象序列化。所谓序列化对象是表示为字节序列的对象，该序列包含对象的数据以及有关对象类型和对象中存储的数据类型的信息。将序列化对象写入文件后，可以从文件中读取并反序列化——即，可以使用表示对象及其数据的类型信息和字节在内存中重新创建对象。

> 软件工程观察 17.1 序列化机制会创建对象的精确副本。这使得克隆对象变得简单，而无需重写 Object 方法 clone。

### 类 ObjectInputStream 和 ObjectOutputStream

类 ObjectInputStream 和 ObjectOutputStream 分别实现 ObjectInput 和 ObjectOutput 接口，使整个对象能够从流（可能是文件）中读取或写入流。要将序列化与文件一起使用，我们使用读取和写入文件的流对象（分别是 FileInputStream 和 FileOutputStream 类的对象）来初始化 ObjectInputStream 和 ObjectOutputStream 对象。以这种方式使用其他流对象初始化流对象有时称为包装——新创建的流对象包装作为构造函数参数指定的流对象。例如，要将 FileInputStream 包装在 ObjectInputStream 中，我们将 FileInputStream 对象传递给 ObjectInputStream 的构造函数。

### 接口 ObjectOutput 和 ObjectInput

ObjectOutput 接口包含方法 writeObject，该方法以 Object 作为参数并将其信息写入 OutputStream。实现 ObjectOutput 接口的类（例如 ObjectOutputStream）声明此方法，并确保要输出的对象实现 Serializable 接口（稍后讨论）。相应地，ObjectInput 接口包含方法 readObject，该方法从 InputStream 读取并返回对 Object 的引用。读取对象后，其引用可以强制转换为对象的实际类型。如在第 27 章中所示，通过网络（例如 Internet）通信的应用程序也可以跨网络传输整个对象。

### 17.5.1 使用对象序列化创建顺序访问文件

本节和第 17.5.2 节使用对象序列化创建和操作顺序访问文件。此处展示的对象序列化是基于字节的流执行的，因此创建和操作的顺序文件将是二进制文件。请回顾，二进制文件通常无法在标准文本编辑器中查看。出于此原因，我们编写了一个单独的应用程序，该应用程序知道如何读取和显示序列化对象。我们首先创建并将序列化对象写入顺序访问文件。该示例与第 17.4 节中的示例类似，因此我们只关注新功能。

### 定义类 AccountRecordSerializable

让我们先修改 AccountRecord 类，以便该类的对象可以被序列化。类 AccountRecordSerializable（图 17.15）实现 Serializable 接口（第 7 行），这允许 AccountRecordSerializable 的对象分别使用 ObjectOutputStream 和 ObjectInputStream 进行序列化和反序列化。Serializable 接口是一个标记接口。此类接口不包含方法。实现 Serializable 的类被标记为 Serializable 对象。这一点很重要，因为 ObjectOutputStream 不会输出对象，除非它是 Serializable 对象，而任何实现 Serializable 的类的对象都是这种情况。

```java
1 // Fig. 17.15: AccountRecordSerializable.java
2 // AccountRecordSerializable class for serializable objects.
3 package com.deitel.ch17; // package for reuse
4 
5 import java.io.Serializable;
6 
7 public class AccountRecordSerializable implements Serializable
8 {
9    private int account;
10   private String firstName;
11   private String lastName;
12   private double balance;
13 
14   // no-argument constructor calls other constructor with default values
15   public AccountRecordSerializable()
16   {
17      this( 0, "", "", 0.0 );
18   } // end no-argument AccountRecordSerializable constructor
```

图 17.15 | 可序列化对象的 AccountRecordSerializable 类。（第 1 部分，共 3 部分。）

