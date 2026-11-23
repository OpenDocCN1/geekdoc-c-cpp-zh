

## SQL SERVER 中的 CLR 集成

FOR XML EXPLICIT — 这种 FOR XML 查询形式可指定返回的每个列的精确 XML 类型。与列关联的数据可以作为属性或元素返回。特定的 XML 类型（如 CDATA 和 ID）可以与返回的列相关联。甚至可以使用 FOR XML EXPLICIT 查询指定列在 XML 层次结构中所处的级别。这种查询风格实现起来相当复杂。

FOR XML 查询非常灵活。使用 FOR XML EXPLICIT，可以生成任何形式的 XML 标准。需要做出的决定是 XML 配置在哪里进行。使用 Visual Basic，开发人员可以使用 XmlTextReader 和 XmlTextWriter 创建任何样式的 XML 文档。使用 XSLT 语言和 XSLT 文件，可以实现相同级别的配置。SQL Server（尤其是 FOR XML EXPLICIT）支持相同级别的 XML 自定义，但这种自定义在 SQL 级别进行，甚至可以配置为存储过程调用。在这三种选项之间进行选择应基于您对所涉及三种语言的相对熟悉程度。也就是说，喜欢在 T-SQL 中工作的人使用 FOR XML EXPLICIT 查询是个不错的选择，而偏好 XSLT 或 Visual Basic 的人则会选择这些工具。

## SQL SERVER 中的 CLR 集成

随着微软内部开发人员部门致力于 .NET Framework 和 Visual Basic，SQL Server 内的其他团队正在开发 SQL Server 的新版本。SQL 团队希望利用 .NET Framework，因此着手将公共语言运行时 (CLR) 集成到 SQL Server 2005 中。这种集成意味着开发人员可以在 SQL Server 上下文中使用 Visual Basic 代码。作为 DBA 的成功不仅取决于仅了解 T-SQL。此外，复杂的数据访问代码无需在数据库外部编写。对开发人员和 DBA 而言，其好处是选择开发语言的灵活性更高，并为数据库编程提供更多功能。

SQL Server 中默认禁用 CLR 集成。这是一项安全措施，因为大多数用户不需要它提供的功能。不启用它意味着黑客少了一条攻击途径。要启用使用 Visual Basic 创建 SQL 对象，需要启用集成。方法是在 SQL Server Management Studio 控制台的查询窗口中执行以下 SQL 语句：

```
sp_configure 'clr enabled', 1
GO
RECONFIGURE WITH OVERRIDE
GO
```

这不是一个应该轻率做出的决定。启用任何功能都意味着黑客可能也能使用该功能，如果像 CLR 集成这样强大的功能被攻破，您的服务器可能会变成危险的工具。但是，可用的 .NET Framework 功能是有限制的。

现在您可能已经被吓退，不敢启用 CLR 集成，但请注意，在某些情况下它是一个非常有用的工具。尽管 T-SQL 功能强大，但与 Visual Basic 相比，它仍是一种相对受限的语言。它缺少开发人员习惯使用的许多条件或循环结构，例如 WHILE 语句。此外，T-SQL 的调试功能传统上较为薄弱。最后，在 T-SQL 中使用外部库的能力有限。您可以通过在适当的时候使用 Visual Basic 来替代 T-SQL，从而绕过这些限制。

## 在 T-SQL 和 Visual Basic 之间做出选择

启用数据库的 CLR 集成后，接下来的一系列决策围绕何时使用 T-SQL 和 SQL Server 的本机服务，以及何时使用 Visual Basic 和 .NET Framework 展开。您的最终选择应基于应用程序的需求，而非因为某项技术新颖或有趣。表 12-2 概述了一些常见的应用程序构建场景以及最合适的选项。

### 表 12-2：使用 T-SQL 与 Visual Basic

| 场景 | T-SQL | Visual Basic |
| :--- | :--- | :--- |
| 用户定义类型 (UDT) | 通常应作为首选，如果不是唯一选择的话。 | 如果需要与其他托管代码集成，或 UDT 需要提供其他方法，可以使用它。如果 UDT 将与外部 Visual Basic 代码共享，这也是个好主意。 |
| 函数和存储过程 | 如果代码用于批量处理数据，或者过程代码很少，请使用它 | 如果代码需要进行大量过程处理或计算，或者需要访问外部库（例如 .NET Framework），请使用它 |
| 扩展存储过程 | 通常，这是为 SQL Server 提供新功能的主要方法。例如，xp_sendmail 过程可用于从 T-SQL 发送电子邮件。通常，应避免使用扩展存储过程，而改为在托管代码中创建过程，部分原因是扩展过程存在安全问题，但主要是因为它们可能会从未来版本的 SQL Server 中删除。 | 如果需要访问外部代码或库（例如 .NET Framework），请使用它。根据您的需求，代码可能仅限于在 SQL Server 上下文中工作，也可能访问外部资源（例如网络服务）。更好的内存管理和安全性优势使 Visual Basic 成为创建这些扩展存储过程的更好选择。 |
| 代码位置 | T-SQL 代码只能存在于 SQL Server 内。这使得查询优化成为可能。 | Visual Basic 代码可以位于 SQL Server 内部或客户端。这可能意味着您可以获取客户端代码并对其进行调整，使其在 SQL Server 内运行。在这种情况下，代码将更靠近数据执行，通常会提高性能。此外，SQL Server 类型的处理通常优于普通桌面，再次意味着代码执行速度更快。 |
| Web 服务 | T-SQL 支持创建 Web 服务，以通过 SOAP 公开任何函数或存储过程。 | 用 Visual Basic 编写的函数和存储过程可以从 SQL Server 公开为 Web 服务。对 XML 处理和过程逻辑的更好支持可能意味着在 Visual Basic 中创建这些 Web 服务更容易。 |
| XML 处理 | T-SQL 已扩展以提供一些读取和写入 XML 的功能。但是，这些扩展仅提供将 XML 作为整体来处理的能力。 | 提供出色的 XML 处理功能，无论是将文档作为整体处理，还是通过流式 API 处理。通常，如果需要进行大量 XML 处理，使用 Visual Basic 会让您的生活轻松得多。 |

## 创建用户定义类型

SQL Server 一个通常得不到应有关注的功能是创建用户定义类型 (UDT) 的能力。这些功能使开发人员能够定义可用于列、函数、存储过程等的新数据类型。它们可以通过对值应用特定约束，或者仅仅是为了更好地标识列的意图，从而简化数据库开发。例如，当面对一个包含数据类型为 varchar(11) 的列的表时，您可能仍不确定该值的用途；但如果该列的类型是 ssn，您就会将其识别为社会安全号码（如果您在美国）。

使用 SQL Server 2005 及更高版本，您可以使用 Visual Basic 创建 UDT。除了用户定义类型的常规优势外，用 Visual Basic 编写的 UDT 还有一个优势——它们还可以以方法的形式提供功能，这意味着您可以通过提供这些方法来扩展数据库的功能。

使用 Visual Basic 编写的 UDT 实现为结构或类。由于 Visual Studio 默认将 UDT 创建为结构，此处将按此假设，但请记住，您也可以将它们创建为类。结构的属性或字段将成为 UDT 的子类型。公共方法也可访问，就像在 Visual Basic 应用程序中一样。

除了编写结构时使用的常规代码外，还必须实现其他项目，以使您的 UDT 与 SQL Server 配合使用。首先，您的结构应具有属性 Microsoft.SqlServer.Server.SqlUserDefinedType。该属性将结构标识为 SQL Server UDT。此外，强烈建议使用 Serializable 属性标记类。SqlUserDefinedType 属性有许多参数，用于提供影响 SQL Server 处理类型方式的信息。这些参数在表 12-3 中描述。

### 表 12-3：SqlUserDefinedType 属性参数

| 参数 | 值 | 说明 |
| :--- | :--- | :--- |
| Format | Native 或 UserDefined | 标识序列化格式。如果使用 Native（使用 Visual Studio 创建 UDT 时的默认值），则它使用 SQL Server 序列化模型。如果将其设置为 UserDefined，则还必须实现 Microsoft.SqlServer.Server.IBinarySerialize。该接口包含两个方法：Read 和 Write。通常，使用 Native 已足够安全，除非您的数据类型需要特殊处理以避免保存错误。例如，如果您正在存储媒体流，则可能会将其设置为 UserDefined 以避免错误地写入流。 |
| IsByteOrdered | Boolean | 如果数据按字节顺序存储，则为 True；如果使用其他顺序存储，则为 false。如果为 true，则可以将默认比较运算符与该类型一起使用，并将其用作主键。比较两个值的能力是设置此属性的绝佳指标。如果将此属性设置为 true，那么如果一个值大于另一个值，IsByteOrdered 很可能为 true。如果不是（例如纬度值），则 IsByteOrdered 为 false。 |
| IsFixedLength | Boolean | 如果此类型的所有实例大小相同，则应将其设置为 true。如果 UDT 仅包含固定大小的元素（例如 int、double 或 char(20)），则此值为 true。如果它包含可变大小的元素（例如 varchar(50) 或 text），则应将其设置为 false。这是一个标记，用于启用 SQL Server 查询处理器的优化。 |
| ValidationMethodName | String | 用于验证 UDT 中数据的方法的名称。加载 UDT 时使用此方法，如果数据有效，则应返回 true。 |
| MaxByteSize | Integer，最大为 8000 | 定义 UDT 的最大大小（以字节为单位）。 |

