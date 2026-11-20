

- c) 正确。
- b) 错误。类 Formatter 包含方法 format，它使格式化的数据能够输出到屏幕或文件。

### 17.2
- a) Scanner inOldMaster = new Scanner( new File( "oldmast.txt" ) );
- b) Scanner inTransaction = new Scanner( new File( "trans.txt" ) );
- c) Formatter outNewMaster = new Formatter( "newmast.txt" );
- d) AccountRecord account = new AccountRecord();
  account.setAccount( inOldMaster.nextInt() );
  account.setFirstName( inOldMaster.next() );
  account.setLastName( inOldMaster.next() );
  account.setBalance( inOldMaster.nextDouble() );
- e) TransactionRecord transaction = new TransactionRecord();
  transaction.setAccount( inTransaction.nextInt() );
  transaction.setAmount( inTransaction.nextDouble() );
- f) outNewMaster.format( "%d %s %s %.2f%n",
  account.getAccount(), account.getFirstName(),
  account.getLastName(), account.getBalance() );

### 17.3
- a) ObjectInputStream inOldMaster = new ObjectInputStream(
  new FileInputStream( "oldmast.ser" ) );
- b) ObjectInputStream inTransaction = new ObjectInputStream(
  new FileInputStream( "trans.ser" ) );
- c) ObjectOutputStream outNewMaster = new ObjectOutputStream(
  new FileOutputStream( "newmast.ser" ) );
- d) accountRecord = ( AccountRecord ) inOldMaster.readObject();
- e) transactionRecord = ( TransactionRecord ) inTransaction.readObject();
- f) outNewMaster.writeObject( accountRecord );

### 17.4
- a) 错误：在尝试向流输出数据之前，文件未打开。
  更正：通过创建封装 FileOutputStream 对象的新 ObjectOutputStream 对象，打开用于输出的文件。
- b) 错误：此示例将 Scanner 与文本文件一起使用；没有对象序列化。因此，无法使用方法 readObject 从文件中读取数据。必须分别读取每个数据，然后用于创建 PayablesRecord 对象。
  更正：使用 inPayable 的方法读取 PayablesRecord 对象的每个部分。

## 练习

### 17.5 (文件匹配)
自测练习 17.2 要求你编写一系列单条语句。实际上，这些语句构成了一种重要文件处理程序的核心——即文件匹配程序。在商业数据处理中，每个应用系统中通常有多个文件。例如，在应收账款系统中，通常有一个主文件，包含每个客户的详细信息，如客户姓名、地址、电话号码、未付余额、信用额度、折扣条款、合同安排，以及最近购买和现金付款的简要历史（如果有）。
当主文件（即应收账款文件）通过邮件到达时，关于它们的信息被输入到一个文件中。在每个业务周期结束时（一些公司为一个月，其他公司为一周，某些情况下为一天），更新文件（称为 "trans.txt"）被应用到主文件（称为 "oldmast.txt"）以更新每个账户的购买和付款记录。在更新过程中，主文件被重写为文件 "newmast.txt"，然后在下一个业务周期结束时用于再次开始更新过程。

文件匹配程序必须处理单文件程序中不会出现的某些问题。例如，匹配并不总是发生。如果主文件上的客户在当前业务周期内没有进行任何购买或现金付款，则事务文件上不会出现该客户的任何记录。同样，一个确实进行了一些购买或现金付款的客户可能刚刚搬到这个社区，如果是这样，公司可能没有机会为该客户创建主记录。

编写一个完整的文件匹配应收账款程序。使用每个文件上的账户号作为匹配目的的记录键。假设每个文件都是顺序文本文件，记录按账户号递增顺序存储。

- a) 定义类 TransactionRecord。该类的对象包含事务的账户号和金额。提供修改和检索这些值的方法。
- b) 修改图 17.4 中的类 AccountRecord，以包含方法 combine，该方法接受一个 TransactionRecord 对象，并将 AccountRecord 对象的余额与 TransactionRecord 对象的金额值合并。
- c) 编写一个应用程序来测试该程序。使用图 17.22 和 17.23 中的示例账户数据。运行程序以创建文件 trans.txt 和 oldmast.txt，供你的文件匹配程序使用。

| 主文件账户号 | 姓名 | 余额 |
|---|---|---|
| 100 | Alan Jones | 348.17 |
| 300 | Mary Smith | 27.19 |
| 500 | Sam Sharp | 0.00 |
| 700 | Suzy Green | -14.22 |

图 17.22 | 主文件的示例数据。

| 事务文件账户号 | 事务金额 |
|---|---|
| 100 | 27.14 |
| 300 | 62.11 |
| 400 | 100.56 |
| 900 | 82.17 |

图 17.23 | 事务文件的示例数据。

- d) 创建类 FileMatch 以执行文件匹配功能。该类应包含读取 oldmast.txt 和 trans.txt 的方法。当发生匹配时（即，具有相同账户号的记录同时出现在主文件和事务文件中），将事务记录中的美元金额添加到主记录中的当前余额，并写入 "newmast.txt" 记录。（假设事务文件中的正金额表示购买，负金额表示付款。）当存在特定账户的主记录，但没有相应的事务记录时，仅将主记录写入 "newmast.txt"。当存在事务记录，但没有相应的主记录时，将消息 "Unmatched transaction record for account number..." 打印到日志文件中（从事务记录中填写账户号）。日志文件应为名为 "log.txt" 的文本文件。

### 17.6 (带多个事务的文件匹配)

有多个具有相同记录键的事务记录是可能的（实际上很常见）。例如，当客户在一个业务周期内进行多次购买和现金付款时，就会出现这种情况。重写你来自练习 17.5 的应收账款文件匹配程序，以提供处理多个具有相同记录键的事务记录的可能性。修改 CreateData.java 的测试数据，以包含图 17.24 中的其他事务记录。

| 账户号 | 美元金额 |
|---|---|
| 300 | 83.89 |
| 700 | 80.78 |
| 700 | 1.53 |

图 17.24 | 其他事务记录。

### 17.7 (带对象序列化的文件匹配)

使用对象序列化重新创建你对练习 17.6 的解决方案。使用练习 17.3 中的语句作为本程序的基础。你可能希望创建应用程序来读取存储在 .ser 文件中的数据——第 17.5.2 节中的代码可以为此目的进行修改。

### 17.8 (电话号码单词生成器)

标准电话键盘包含零到九的数字。数字二到九各自有三个相关联的字母（图 17.25）。许多人发现很难记住电话号码，因此他们使用数字和字母之间的对应关系来开发与其电话号码对应的七个字母单词。例如，一个电话号码为 686-2377 的人可能使用图 17.25 中指示的对应关系来开发七个字母单词 "NUMBERS"。每个七个字母单词正好对应一个七位数电话号码。一家希望增加外卖业务的餐馆，使用号码 825-3688（即 "TAKEOUT"）肯定可以做到。

| 数字 | 字母 | 数字 | 字母 | 数字 | 字母 |
|---|---|---|---|---|---|
| 2 | A B C | 5 | J K L | 8 | T U V |
| 3 | D E F | 6 | M N O | 9 | W X Y |
| 4 | G H I | 7 | P R S | | |

图 17.25 | 电话键盘数字和字母。

每个七位数电话号码对应许多不同的七个字母单词，但其中大多数单词代表无法识别的字母组合。然而，理发店的老板可能会很高兴知道，商店的电话号码 424-7288 对应 "HAIRCUT"。电话号码为 738-2273 的兽医会很高兴知道，该号码对应字母 "PETCARE"。汽车经销商会很高兴知道，经销商号码 639-2277 对应 "NEWCARS"。

编写一个程序，给定一个七位数字，使用 PrintStream 对象写入一个文件，包含对应于该数字的每个可能的七个字母单词组合。这样的组合有 2,187（3^7）个。避免包含数字 0 和 1 的电话号码。

### 17.9 (学生投票)

图 7.8 包含一个硬编码到程序中的调查响应数组。假设我们希望处理存储在文件中的调查结果。此练习需要两个

