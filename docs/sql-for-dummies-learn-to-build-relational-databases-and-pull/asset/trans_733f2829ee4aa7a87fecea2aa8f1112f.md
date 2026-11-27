

![](img/53aa434bb0522d8a751315156b105fa3_49_0.png)

不完全支持所有五种日期和时间数据类型的实现，在尝试从另一个实现迁移数据库时可能会出现问题。如果在迁移过程中遇到困难，请检查源实现和目标实现，了解它们如何表示日期和时间。

## DATE 数据类型

DATE 类型按年、月、日顺序存储日期的年、月、日值。年份值为四位数，月份和日期值均为两位数。DATE 值可以表示从公元 0001 年到公元 9999 年的任何日期。DATE 的长度为十个位置，例如 1957-08-14。

## TIME WITHOUT TIME ZONE 数据类型

TIME WITHOUT TIME ZONE 数据类型存储时间的小时、分钟和秒值。小时和分钟各占两位数。秒值可能只有两位数，但也可以扩展以包含可选的小数部分。因此，此数据类型可以表示例如上午 9:00 之后 32 分 58.436 秒的时间，表示为 09:32:58.436。

小数部分的精度取决于实现，但至少为六位数。当 TIME WITHOUT TIME ZONE 值没有小数部分时，占用八个位置（包括冒号）；当包含小数部分时，占用九个位置（包括小数点）加上小数位数。您可以将 TIME WITHOUT TIME ZONE 数据指定为 time（默认无小数位），或指定为 TIME WITHOUT TIME ZONE (p)，其中 p 是小数点右侧的数字位数。前一段中的示例表示 TIME WITHOUT TIME ZONE (3) 数据类型。

## TIMESTAMP WITHOUT TIME ZONE 数据类型

TIMESTAMP WITHOUT TIME ZONE 数据类型同时包含日期和时间信息。TIMESTAMP WITHOUT TIME ZONE 数据的组件长度和值限制与 DATE 和 TIME WITHOUT TIME ZONE 数据相同，只有一个区别：TIMESTAMP WITHOUT TIME ZONE 的时间组件小数部分默认长度为六位数，而不是零。

如果值没有小数位，TIMESTAMP WITHOUT TIME ZONE 的长度为 19 个位置——十个日期位置、一个作为分隔符的空格和八个时间位置，按此顺序排列。如果存在小数位（默认为六位），长度为 20 个位置加上小数位数。第 20 个位置用于小数点。您可以使用 TIMESTAMP WITHOUT TIME ZONE 或 TIMESTAMP WITHOUT TIME ZONE (p) 将字段指定为 TIMESTAMP WITHOUT TIME ZONE 类型，其中 p 是小数位数。p 的值不能为负数，其实现决定其最大值。

## TIME WITH TIME ZONE 数据类型

TIME WITH TIME ZONE 数据类型与 TIME WITHOUT TIME ZONE 数据类型相同，只是此类型添加了关于协调世界时（UTC，格林威治标准时间 GMT 的继任者）偏移量的信息。偏移量的值范围可从 -12:59 到 +13:00。此附加信息在时间之后占用六个额外数字位置——一个作为分隔符的连字符、一个加号或减号，然后是小时（两位数）和分钟（两位数）的偏移量，小时和分钟数字之间用冒号分隔。没有小数部分（默认）的 TIME WITH TIME ZONE 值长度为 14 个位置。如果指定小数部分，字段长度为 15 个位置加上小数位数。

## TIMESTAMP WITH TIME ZONE 数据类型

TIMESTAMP WITH TIME ZONE 数据类型的功能与 TIMESTAMP WITHOUT TIME ZONE 数据类型相同，只是此数据类型还添加了关于协调世界时偏移量的信息。此附加信息在时间戳之后占用六个额外数字位置。（有关时区信息的格式，请参见前一节。）包含时区数据时，没有小数部分的字段设置为 25 个位置，包含小数部分的字段设置为 26 个位置（加上小数位数）。（默认小数位数为六位。）

## 间隔

间隔数据类型与日期时间数据类型密切相关。间隔是两个日期时间值之间的差值。在许多处理日期、时间或两者的应用程序中，您有时需要确定两个日期或两个时间之间的间隔。

SQL 识别两种不同的间隔类型：年-月间隔和日-时间间隔。年-月间隔是两个日期之间的年数和月数。日-时间间隔是一个月内两个时刻之间的天数、小时数、分钟数和秒数。您不能将涉及年-月间隔的计算与涉及日-时间间隔的计算混合，因为月份长度不一（28、29、30 或 31 天）。

## XML 类型

XML 是 eXtensible Markup Language（可扩展标记语言）的缩写，它定义了一组用于向数据添加标记的规则。标记以传达数据含义的方式对数据进行结构化。XML 使得在非常不同的平台之间共享数据成为可能。

XML 数据类型具有树形结构，因此根节点可能有子节点，而子节点又可能有自己的子节点。XML 类型最初引入于 SQL:2003，在 SQL/XML:2005 中得到充实，并在 SQL:2008 中进一步扩展。2005 版定义了五个参数化子类型，同时保留了原始的普通 XML 类型。XML 值可以作为两个或更多类型的实例存在，因为某些子类型是其他子类型的子类型。（也许我应该称它们为子子类型，甚至子子子类型。幸运的是，SQL:2008 定义了一种引用子类型的标准方式。）

XML 类型的主要修饰符是 SEQUENCE、CONTENT 和 DOCUMENT。次要修饰符是 UNTYPED、ANY 和 XMLSCHEMA。图 2-1 显示了说明子类型之间层次关系的树形结构。

![](img/53aa434bb0522d8a751315156b105fa3_51_0.png)

下面是您应该熟悉的 XML 类型列表。如果这些内容对您来说像天书（或更糟，像线形文字 A），请不要惊慌。我将在第 18 章中对这些类型进行更详细的说明。我按从最基本到最复杂的顺序组织了列表：

- `XML (SEQUENCE)`：XML 中的每个基本值要么是 SQL NULL 值，要么是 XQuery 序列。因此，每个 XML 值都是 `XML (SEQUENCE)` 类型的实例。XQuery 是一种专门用于从 XML 数据中提取信息的查询语言。这是最基本的 XML 类型。

- `XML (SEQUENCE)` 是 XML 类型中限制最少的一种。它可以接受不是格式正确的 XML 值的值。另一方面，其他 XML 类型则不那么宽容。

- `XML (CONTENT (ANY))`：这是一种比 `XML (SEQUENCE)` 稍严格的类型。每个要么是 NULL 值、要么是 XQuery 文档节点（或该文档节点的子节点）的 XML 值都是此类型的实例。XML (CONTENT (ANY)) 的每个实例也是 XML (SEQUENCE) 的实例。XML (CONTENT (ANY)) 类型的 XML 值也不一定格式正确。此类值可能是查询中的中间结果，后来会被简化为格式正确的值。

- XML (CONTENT (UNTYPED))：这比 XML (CONTENT (ANY)) 更严格，因此 XML (CONTENT (UNTYPED)) 类型的任何值也是 XML (CONTENT (ANY)) 类型和 XML (SEQUENCE) 类型的实例。每个要么是 null 值、要么是 XML (CONTENT (ANY)) 类型非 null 值的 XML 值都是 XQuery 文档节点 D，使得根植于 D 的 XQuery 树 T 中包含的每个 XQuery 元素节点都满足以下条件：
  - type-name 属性为 xdt:untyped。
  - nilled 属性为 False。
  - 对于 T 中包含的每个 XQuery 属性节点，type 属性为 xdt:untypedAtomic。
  - 对于 T 中包含的每个 XQuery 属性节点，type 属性为类型名 XML (CONTENT (UNTYPED)) 的值。

- XML (CONTENT (XMLSCHEMA))：这是 XML (CONTENT (ANY)) 的第二个子类型，除了 XML (CONTENT (UNTYPED)) 之外。因此，它也是 XML (SEQUENCE) 的子类型。每个要么是 null 值、要么是 XML (CONTENT (ANY)) 类型非 null 值，并且也是 XQuery 文档节点 D 的 XML 值，使得根植于 D 的 XQuery 树 T 中包含的每个 XQuery 元素节点都满足以下条件之一：
  - 根据 XML 架构 S 有效，或
  - 根据 XML 架构 S 中的 XML 命名空间 N 有效，或
  - 根据 XML 架构 S 中的全局元素声明架构组件 E 有效，或
  - 是 XML (CONTENT (XMLSCHEMA)) 类型的值，其类型描述符包含 S 的已注册 XML 架构描述符，并且如果指定了 N，则包含 N 的 XML 命名空间 URI，或者如果指定了 E，则包含 E 的 XML 命名空间 URI 和 E 的 XML NCName。

- XML (DOCUMENT (ANY))：这是 XML (CONTENT (ANY)) 类型的另一个子类型，附加限制是 XML (DOCUMENT (ANY)) 的实例是文档节点，恰好有一个 XQuery 元素节点、零个或多个 XQuery 注释节点，以及零个或多个 XQuery 处理指令节点。

- XML (DOCUMENT (UNTYPED))：每个要么是 NULL 值、要么是 XML (CONTENT (UNTYPED)) 类型非 null 值的值，该值是 XQuery 文档节点，其 children 属性恰好有一个 XQuery 元素节点、零个或多个 XQuery

