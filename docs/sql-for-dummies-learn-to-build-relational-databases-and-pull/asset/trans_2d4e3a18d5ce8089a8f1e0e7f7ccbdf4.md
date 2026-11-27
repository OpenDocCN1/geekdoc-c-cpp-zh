

## 使用 SQL 操作 XML 数据

### 本章内容

- 将 SQL 与 XML 结合使用
- 探索 XML、数据库与 Internet 之间的关系

自 SQL:2008 起，ISO/IEC 标准 SQL 即支持 XML。XML（可扩展标记语言）文件已成为在不同平台之间交换数据的通用公认标准。使用 XML 时，无论你与之共享数据的人拥有不同的应用环境、不同的操作系统，甚至不同的硬件，都无关紧要。XML 可以在你们之间形成一座数据桥梁。

### XML 与 SQL 的关系

XML 与 HTML 类似，是一种标记语言，这意味着它不是像 C++ 或 Java 那样的全功能语言。它甚至不像 SQL 那样是一种数据子语言。然而，与那些语言不同，它能感知其所传输数据的内容。HTML 仅处理文档中文本和图形的格式，而 XML 则为文档内容提供结构。XML 本身不处理格式。要实现格式化，你需要为 XML 添加样式表。样式表对 XML 文档应用格式，就像它对 HTML 所做的那样。

XML 文档的结构由其 XML 架构提供，XML 架构是 *元数据*（描述数据的数据）的一个示例。XML 架构描述元素可以在文档中出现的位置以及出现的顺序。它还可以描述元素的数据类型，并限制类型可能包含的值。

SQL 和 XML 提供了两种不同的数据结构方式，以便你可以保存数据并从中检索所选信息：

- SQL 是处理可按数据类型分类且具有明确大小的数值和文本数据的绝佳工具。

SQL 被创建为一种标准方式，用于维护和操作存储在关系数据库中的数据。

- XML 更擅长处理难以轻松分类的非结构化数据。

创建 XML 的主要动机是为在不同计算机之间传输数据以及在 Web 上显示数据提供通用标准。

SQL 和 XML 的优势和目标是互补的。各自在自己的领域内占据主导地位，并与对方结盟，为用户提供他们想要的信息，在他们想要的时候，在他们想要的地方。

### XML 数据类型

XML 类型是随着 SQL:2003 引入的。这意味着符合标准的实现可以直接存储和操作 XML 格式的数据，而无需先将其从其他 SQL 数据类型转换为 XML。

XML 数据类型（包括其子类型）虽然是任何支持它的实现固有的部分，但其行为类似于用户定义类型（UDT）。子类型如下：

- XML (DOCUMENT (UNTYPED))
- XML (DOCUMENT (ANY))
- XML (DOCUMENT (XMLSCHEMA))
- XML (CONTENT (UNTYPED))
- XML (CONTENT (ANY))
- XML (CONTENT (XMLSCHEMA))
- XML (SEQUENCE)

XML 类型使 SQL 与 XML 紧密结合，因为它使应用程序能够对 XML 内容执行 SQL 操作，对 SQL 内容执行 XML 操作。你可以在查询的 WHERE 子句中的连接操作中，将 XML 类型的列与第 2 章中介绍的任何其他预定义类型的列一起包含在内。以真正的关系数据库方式，你的 DBMS 将确定执行查询的最佳方式，然后执行它。

### 何时使用 XML 类型

是否应该以 XML 格式存储数据，取决于你计划如何使用这些数据。以下是一些以 XML 格式存储数据合理的情况：

- 当你想要存储整个数据块并稍后检索整个数据块时。
- 当你希望能够查询整个 XML 文档时。某些实现已扩展 EXTRACT 运算符的范围，以便从 XML 文档中提取所需内容。
- 当你需要在 SQL 语句中对数据进行强类型化时。使用 XML 类型可保证数据值是有效的 XML 值，而不仅仅是任意文本字符串。
- 为确保与未来（目前尚未指定）可能不支持现有类型（如 CHARACTER LARGE OBJECT 或 CLOB）的存储系统兼容。（有关 CLOB 的更多信息，请参见第 2 章。）
- 为利用未来仅支持 XML 类型的优化。

以下是使用 XML 类型的示例：

```
CREATE TABLE CLIENT (
ClientName    CHAR (30)   NOT NULL,
Address1      CHAR (30),
Address2      CHAR (30),
City          CHAR (25),
State         CHAR (2),
PostalCode    CHAR (11),
Phone         CHAR (13),
Fax           CHAR (13),
ContactPerson CHAR (30),
Comments      XML (SEQUENCE) );
```

此 SQL 语句将把 XML 文档存储在 CLIENT 表的 Comments 列中。生成的文档可能如下所示：

```
<Comments>
<Comment>
<CommentNo>1</CommentNo>
<MessageTxt>Is Vetlab equipped to analyze penguin blood?</MessageTxt>
<ResponseRequested>Yes</ResponseRequested>
</Comment>
<Comment>
  <CommentNo>2</CommentNo>
  <MessageText>Thanks for the fast turnaround on the
  leopard seal sputum sample.</MessageText>
  <ResponseRequested>No</ResponseRequested>
</Comment>
```

### 何时不使用 XML 类型

仅因为 SQL 标准允许你使用 XML 类型，并不意味着你总是应该使用。事实上，在许多情况下，使用 XML 类型并不合理。当今关系数据库中的大多数数据以其当前格式保存，比以 XML 格式保存更好。以下是几个不应使用 XML 类型的示例：

- 当数据自然地分解为带有表、行和列的关系结构时
- 当你需要更新文档的片段，而不是将文档作为整体来处理时

### 将 SQL 映射到 XML 以及将 XML 映射到 SQL

要在 SQL 数据库和 XML 文档之间交换数据，SQL 数据库的各种元素必须能够转换为 XML 文档中的等效元素，反之亦然。我将在以下各节中描述需要转换的哪些元素。

### 映射字符集

在 SQL 中，支持的字符集取决于你使用的实现。这意味着 IBM 的 DB2 可能支持 Microsoft SQL Server 不支持的字符集。SQL Server 可能支持 Oracle 不支持的字符集。尽管最常见的字符集几乎得到普遍支持，但如果你使用不太常见的字符集，将数据库和应用程序从一个 RDBMS 平台迁移到另一个平台可能会很困难。

XML 与字符集没有兼容性问题——它仅支持一种字符集，即 Unicode。从在任何给定的 SQL 实现与 XML 之间交换数据的角度来看，这是一件好事。所有 RDBMS 厂商都必须定义其每种字符集的字符串与 Unicode 之间的映射，以及从 Unicode 到其每种字符集的反向映射。幸运的是，XML 也不支持多种字符集。如果支持，厂商将面临多对多问题，这需要更多映射和反向映射来解决。

### 映射标识符

XML 在标识符中允许的字符方面比 SQL 严格得多。在 SQL 中合法但在 XML 中非法的字符，在成为 XML 文档的一部分之前，必须映射为合法的内容。SQL 支持带分隔符的标识符。这意味着只要将各种奇怪的字符（如 %、$、& 和 >）括在双引号内，它们就是合法的。这些字符在 XML 中不合法。此外，以字符 XML（任意大小写组合）开头的 XML 名称是保留的，因此不能随意使用。如果你有任何以这些字母开头的 SQL 标识符，则必须更改它们。

一种商定的映射弥合了 SQL 与 XML 之间的标识符差距。在从 SQL 转换为 XML 时，所有 SQL 标识符都将转换为 Unicode。从那里开始，任何也是合法 XML 名称的 XML 标识符都保持不变。不是合法 XML 名称的 SQL 标识符字符将被替换为十六进制代码，其形式为 "_xNNNN_" 或 "_xNNNNNNNN_"，其中 N 表示大写十六进制数字。例如，下划线将表示为 "_x005F_"。冒号将由 "_x003A_" 表示。这些表示形式是下划线和冒号的 Unicode 字符代码。当 SQL 标识符以字符 x、m 和 / 开头的情况，通过在所有此类实例前加上形式为 "_xFFFF_" 的代码来处理。

从 XML 转换为 SQL 要容易得多。你只需扫描 XML 名称的字符，查找序列 "_xNNNN_" 或 "_xNNNNNNNN_"。每当找到此类序列时，将其替换为 Unicode 对应的字符。如果 XML 名称以字符 "_xFFFF_" 开头，则忽略它们。

遵循这些简单规则，你可以将 SQL 标识符映射到 XML 名称，然后再映射回 SQL 标识符。然而，这种理想情况不适用于从 XML 名称映射到 SQL 标识符，再映射回 XML 名称的情况。

![](img/53aa434bb0522d8a751315156b105fa3_378_0.png)

