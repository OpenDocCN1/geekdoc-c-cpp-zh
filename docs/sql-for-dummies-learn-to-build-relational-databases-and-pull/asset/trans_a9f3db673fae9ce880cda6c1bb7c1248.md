

## 映射数据类型

SQL 标准规定，SQL 数据类型必须映射到最接近的可能的 XML Schema 数据类型。_最接近的可能_ 的意思是，SQL 类型允许的所有值都将由 XML Schema 类型允许，且 XML Schema 类型允许的、SQL 类型不允许的值尽可能少。XML 方面（facets），例如 `maxInclusive` 和 `minInclusive`，可以将 XML Schema 类型允许的值限制为相应 SQL 类型允许的值。例如，如果 SQL 数据类型将 `INTEGER` 类型的值限制在 –2147483648 到 2147483647 的范围内，则在 XML 中，`maxInclusive` 值可以设置为 2147483647，`minInclusive` 值可以设置为 –2147483648。以下是此类映射的示例：

```
<xs:simpleType>
    <xs:restriction base="xs:integer">
        <xs:maxInclusive value="2147483647" />
        <xs:minInclusive value="-2147483648" />
        <xs:annotation>
            <sqlxml:sql:type name="INTEGER" />
        </xs:annotation>
    </xs:restriction>
</xs:simpleType>
```

![](img/53aa434bb0522d8a751315156b105fa3_379_0.png)

注释部分保留了 XML 未使用的 SQL 类型定义中的信息，但如果以后将文档映射回 SQL，您可能会发现它很有价值。

## 映射表格

您可以将表映射到 XML 文档。同样，您可以将架构中的所有表或目录中的所有表映射。映射会维护权限。仅对某些表列拥有 `SELECT` 权限的人员只能将这些列映射到 XML 文档。映射实际上会生成两个文档，一个包含表中的数据，另一个包含描述第一个文档的 XML Schema。以下是将 SQL 表映射到包含数据的 XML 文档的示例：

```
<CUSTOMER>
<ROW>
<FirstName>Abe</FirstName>
<LastName>Abelson</LastName>
<City>Springfield</City>
<AreaCode>714</AreaCode>
<Telephone>555-1111</Telephone>
</ROW>
<ROW>
<FirstName>Bill</FirstName>
<LastName>Bailey</LastName>
<City>Decatur</City>
<AreaCode>714</AreaCode>
<Telephone>555-2222</Telephone>
</ROW>
.
.
.
</CUSTOMER>
```

文档的根元素已被赋予表的名称。每个表行包含在 `<row>` 元素中，每个行元素包含一系列列元素，每个列元素以源表中相应的列命名。每个列元素包含一个数据值。

## 处理空值

由于 SQL 数据可能包含空值，您必须决定如何在 XML 文档中表示它们。您可以将空值表示为 nil 或 absent。如果选择 nil 选项，则属性 `xsi:nil="true"` 标记表示空值的列元素。它可能以如下方式使用：

```
<ROW>
<FirstName>Bill</FirstName>
<LastName>Bailey</LastName>
<City xsi:nil="true" />
<AreaCode>714</AreaCode>
<Telephone>555-2222</Telephone>
</ROW>
```

如果选择 absent 选项，可以按如下方式实现：

```
<ROW>
<FirstName>Bill</FirstName>
<LastName>Bailey</LastName>
<AreaCode>714</AreaCode>
<Telephone>555-2222</Telephone>
</ROW>
```

在这种情况下，包含空值的行不存在。没有对它的引用。

## 生成 XML Schema

在从 SQL 映射到 XML 时，生成的第一个文档是包含数据的文档。第二个文档包含架构信息。例如，考虑本章前面“映射表格”部分中所示的 CUSTOMER 文档的架构：

```
<xsd:schema>
<xsd:simpleType name="CHAR_15">
<xsd:restriction base="xsd:string">
<xsd:length value = "15"/>
</xsd:restriction>
</xsd:simpleType>
<xsd:simpleType name="CHAR_25">
<xsd:restriction base="xsd:string">
<xsd:length value = "25"/>
</xsd:restriction>
</xsd:simpleType>
<xsd:simpleType name="CHAR_3">
<xsd:restriction base="xsd:string">
<xsd:length value = "3"/>
</xsd:restriction>
</xsd:simpleType>
<xsd:simpleType name="CHAR_8">
<xsd:restriction base="xsd:string">
<xsd:length value = "8"/>
</xsd:restriction>
</xsd:simpleType>
<xsd:sequence>
<xsd:element name="FirstName" type="CHAR_15"/>
<xsd:element name="LastName" type="CHAR_25"/>
<xsd:element name="City" type="CHAR_25" nillable="true"/>
<xsd:element name="AreaCode" type="CHAR_3" nillable="true"/>
<xsd:element name="Telephone" type="CHAR_8" nillable="true"/>
</xsd:sequence>
</xsd:schema>
```

如果使用 nil 方法来处理空值，则此架构适用。absent 方法需要略有不同的元素定义。例如：

```
<xsd:element
name="City" type="CHAR_25" minOccurs="0" />
```

## 对 XML 数据操作的 SQL 函数

SQL 标准定义了许多运算符、函数和伪函数，当应用于 SQL 数据库时，它们生成 XML 值；或当应用于 XML 数据时，生成标准 SQL 形式的结果。这些函数包括 XMLELEMENT、XMLFOREST、XMLCONCAT 和 XMLAGG。在以下部分中，我将简要描述这些函数，以及在 Web 发布时经常使用的几个其他函数。其中一些函数在很大程度上依赖于 XQuery，XQuery 是一种专门用于查询 XML 数据的标准查询语言。XQuery 本身是一个庞大的主题，超出了本书的范围。要了解有关 XQuery 的更多信息，Jim Melton 和 Stephen Buxton 所著的《Querying XML》（由 Morgan Kaufmann 出版）是一个很好的信息来源。

### XMLDOCUMENT

XMLDOCUMENT 运算符以 XML 值作为输入，并返回另一个 XML 值作为输出。新的 XML 值是一个文档节点，根据 XQuery 中计算文档构造函数的规则构建。

### XMLELEMENT

XMLELEMENT 运算符将关系值转换为 XML 元素。您可以在 SELECT 语句中使用该运算符，从 SQL 数据库中提取 XML 格式的数据并将其发布到 Web 上。以下是示例：

```
SELECT c.LastName,
       XMLELEMENT( NAME 'City', c.City ) AS "Result"
       FROM CUSTOMER c
       WHERE LastName="Abelson" ;
```

以下是返回的结果：

| 姓氏 | 结果 |
|---|---|
| Abelson | <City>Springfield</City> |

### XMLFOREST

XMLFOREST 运算符从关系值列表生成 XML 元素列表（或称“森林”）。运算符的每个值都会生成一个新元素。以下是该运算符的示例：

```
SELECT c.LastName,
       XMLFOREST (c.City,
                  c.AreaCode,
                  c.Telephone ) AS "Result"
FROM CUSTOMER c
WHERE LastName = "Abelson" OR LastName="Bailey" ;
```

此片段生成以下输出：

| 姓氏 | 结果 |
|---|---|
| Abelson | <City>Springfield</City><AreaCode>714</AreaCode><Telephone>555-1111</Telephone> |
| Bailey | <City>Decatur</City><AreaCode>714</AreaCode><Telephone>555-2222</Telephone> |

### XMLCONCAT

XMLCONCAT 提供了一种通过串联其 XML 参数来生成元素森林的替代方法。例如，以下代码：

```
SELECT c.LastName,
       XMLCONCAT(
         XMLELEMENT ( NAME "first", c.FirstName ),
         XMLELEMENT ( NAME "last", c.LastName )
       ) AS "Result"
FROM CUSTOMER c
```

生成以下结果：

| 姓氏 | 结果 |
|---|---|
| Abelson | <first>Abe</first><last>Abelson</last> |
| Bailey | <first>Bill</first><last>Bailey</last> |

### XMLAGG

XMLAGG 是聚合函数，以 XML 文档或 XML 文档片段作为输入，并在 GROUP BY 查询中生成单个 XML 文档作为输出。聚合包含一个元素森林。以下示例用于说明该概念：

```
SELECT XMLELEMENT
( NAME "City",
XMLATTRIBUTES ( c.City AS "name" ),
XMLELEMENT ( NAME "last", c.LastName )
) AS "CityList"
FROM CUSTOMER c
GROUP BY City ;
```

在 CUSTOMER 表上运行此查询时，会生成以下结果：

### CityList

```
<City name="Decatur">
<last>Bailey</last>
</City>
<City name="Philo">
<last>Stetson</last>
<last>Stetson</last>
<last>Wood</last>
</City>
<City name="Springfield">
<last>Abelson</last>
</City>
```

### XMLCOMMENT

XMLCOMMENT 函数使应用程序能够创建 XML 注释。其语法为：

```
XMLCOMMENT ( 'comment content'
[RETURNING
{ CONTENT | SEQUENCE } ] )
```

例如：

```
XMLCOMMENT ( 'Back up database at 2 am every night.' )
```

将创建如下所示的 XML 注释：

```
<!--Back up database at 2 am every night.-->
```

