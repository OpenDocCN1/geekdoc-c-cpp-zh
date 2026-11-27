

## XMLPARSE

The XMLPARSE function produces an XML value by performing a nonvalidating parse of a string. You might use it like this:

```
XMLPARSE ( DOCUMENT ' GREAT JOB!' PRESERVE WHITESPACE )
```

The preceding code would produce an XML value that is either XML (UNTYPED DOCUMENT) or XML (ANY DOCUMENT). Which of the two subtypes is chosen depends on the implementation you're using.

## XMLPI

The XMLPI function allows applications to create XML processing instructions. The syntax for this function is:

```
XMLPI NAME target [ , string-expression ] [RETURNING { CONTENT | SEQUENCE } ] )
```

The target placeholder represents the identifier of the target of the processing instruction. The string-expression placeholder represents the content of the PI. This function creates an XML comment of the form:

```
<? target string-expression ?>
```

## XMLQUERY

The XMLQUERY function evaluates an XQuery expression and returns the result to the SQL application. The syntax of XMLQUERY is:

```
XMLQUERY ( XQuery-expression [ PASSING { BY REF argument-list } | BY VALUE } RETURNING { CONTENT | SEQUENCE } { BY REF | BY VALUE } )
```

Here's an example of the use of XMLQUERY:

```
SELECT max_average, XMLQUERY ( 'for $batting_average in /player/batting_average
where /player/lastname = $var1
return $batting_average'
PASSING BY VALUE
'Mantle' AS var1,
RETURNING SEQUENCE BY VALUE )
FROM offensive_stats
```

## XMLCAST

The XMLCAST function is similar to an ordinary SQL CAST function, but it has some additional restrictions. The XMLCAST function enables an application to cast a value from an XML type to either another XML type or an SQL type. Similarly, you can use it to cast a value from some XML type to an XML type. Here are a few restrictions:

- At least one of the types involved, either the source type or the destination type, must be an XML type.
- Neither of the types involved may be an SQL collection type, row type, structured type, or reference type.
- Only values of one of the XML types or the SQL null type may be cast to XML (UNTYPED DOCUMENT) or to XML (ANY DOCUMENT).

Here is an example:

```
XMLCAST ( CLIENT.ClientName AS XML(UNTYPED CONTENT) )
```

![](img/53aa434bb0522d8a751315156b105fa3_386_0.png)

The XMLCAST function is transformed into an ordinary SQL CAST. The only reason for using a separate keyword is to enforce the restrictions listed here.

## Predicates

Predicates return a value of True or False. Some new predicates have been added that specifically relate to XML.

### DOCUMENT

The purpose of the DOCUMENT predicate is to determine whether an XML value is an XML document. It tests to see whether an XML value is an instance of either XML (ANY DOCUMENT) or XML (UNTYPED DOCUMENT). The syntax is:

```
XML-value IS [NOT]
[ANY | UNTYPED] DOCUMENT
```

If the expression evaluates to True, the predicate returns TRUE; otherwise, it returns FALSE. If the XML value is null, the predicate returns an UNKNOWN value. If you don't specify either ANY or UNTYPED, the default assumption is ANY.

### CONTENT

You use the CONTENT predicate to determine whether an XML value is an instance of XML (ANY CONTENT) or XML (UNTYPED CONTENT). Here's the syntax:

```
XML-value IS [NOT]
[ANY | UNTYPED] CONTENT
```

If you don't specify either ANY or UNTYPED, ANY is the default.

### XMLEXISTS

As the name implies, you can use the XMLEXISTS predicate to determine whether a value exists. Here's the syntax:

```
XMLEXISTS ( XQuery-expression
[ argument-list ] )
```

The XQuery expression is evaluated using the values provided in the argument list. If the value queried by the XQuery expression is the SQL NULL value, the predicate's result is unknown. If the evaluation returns an empty XQuery sequence, the predicate's result is FALSE; otherwise, it is TRUE. You can use this predicate to determine whether an XML document contains some particular content before you use a portion of that content in an expression.

### VALID

The VALID predicate is used to evaluate an XML value to see whether it is valid in the context of a registered XML Schema. The syntax of the VALID predicate is more complex than is the case for most predicates:

```
xml-value IS [NOT] VALID
[XML valid identity constraint option]
[XML valid according-to clause]
```

This predicate checks to see whether the XML value is one of the five XML subtypes: XML (SEQUENCE), XML (ANY CONTENT), XML (UNTYPED CONTENT), XML (ANY DOCUMENT), or XML (UNTYPED DOCUMENT). Additionally, it might optionally check to see whether the validity of the XML value depends on identity constraints, and whether it is valid with respect to a particular XML Schema (the validity target).

There are four possibilities for the identity-constraint-option component of the syntax:

- WITHOUT IDENTITY CONSTRAINTS: If the identity-constraint-option syntax component isn't specified, WITHOUT IDENTITY CONSTRAINTS is assumed. If Document is specified, then it acts like a combination of the DOCUMENT predicate and the VALID predicate WITH IDENTITY CONSTRAINTS GLOBAL.
- WITH IDENTITY CONSTRAINTS GLOBAL: This component of the syntax means the value is checked not only against the XML Schema, but also against the XML rules for ID/IDREF relationships.
- ID and IDREF are XML attribute types that identify elements of a document.
- WITH IDENTITY CONSTRAINTS LOCAL: This component of the syntax means the value is checked against the XML Schema but not against the XML rules for ID/IDREF or the XML Schema rules for identity constraints.
- DOCUMENT: This component of the syntax means the XML value expression is a document and is valid with IDENTITY CONSTRAINTS GLOBAL syntax with an XML valid according to clause. The XML valid according to clause identifies the schema that the value will be validated against.

## Transforming XML Data into SQL Tables

Until recently, when thinking about the relationship between SQL and XML, the emphasis has been on converting SQL table data into XML to make it accessible on the Internet. SQL:2008 addressed the complementary problem of converting XML data into SQL tables so that it can be easily queried using standard SQL statements. The XMLTABLE pseudo-function performs this operation. The syntax for XMLTABLE is:

```
XMLTABLE ( [ namespace-declaration, ]
XQuery-expression
[ PASSING argument-list ]
COLUMNS XMLtbl-column-definitions
```

where the argument-list is:

```
value-expression AS identifier
```

and XMLtbl-column-definitions is a comma-separated list of column definitions, which may contain:

```
column-name FOR ORDINALITY
```

and/or:

```
column-name data-type
[BY REF | BY VALUE]
[default-clause]
[PATH XQuery-expression]
```

Here's an example of how you might use XMLTABLE to extract data from an XML document into an SQL pseudo-table. A pseudo-table isn't persistent, but in every other respect, it behaves like a regular SQL table. If you want to make it persistent, you can create a table with a CREATE TABLE statement and then insert the XML data into the newly created table.

```
SELECT clientphone.*
FROM
clients_xml ,
XMLTABLE(
'for $m in
$sql/client
return
$m'
PASSING clients_xml.client AS "col*"
COLUMNS
"ClientName" CHARACTER (30) PATH 'ClientName' ,
"Phone" CHARACTER (13) PATH 'phone'
) AS clientphone
```

When you run this statement, you see the following result:

| ClientName | Phone |
| --- | --- |
| Abe Abelson | (714)555-1111 |
| Bill Bailey | (714)555-2222 |
| Chuck Wood | (714)555-3333 |
| (3 rows in clientphone) | |

## Mapping Non-Predefined Data Types to XML

In the SQL standard, the non-predefined data types include domain, distinct UDT, row, array, and multiset. You can map each of these to XML-formatted data, using appropriate XML code. The next few sections show examples of how to map these types.

### Domain

To map an SQL domain to XML, you must first have a domain. For this example, create one by using a CREATE DOMAIN statement:

```sql
CREATE DOMAIN WestCoast AS CHAR (2)
    CHECK (State IN ( 'CA', 'OR', 'WA', 'AK' ) ) ;
```

Now, create a table that uses that domain:

```sql
CREATE TABLE WestRegion (
    ClientName Character (20) NOT NULL,
    State WestCoast NOT NULL
);
```

Here's the XML Schema to map the domain into XML:

```xml
<xsd:simpleType
    Name="DOMAIN.Sales.WestCoast">
<xsd:annotation>
    <xsd:appinfo>
    <sqlxml:sqltype kind='DOMAIN'
        schemaName='Sales'
        typeName='WestCoast'
        mappedType='CHAR_2'
        final='true' />
    </xsd:appinfo>
</xsd:annotation>
<xsd:restriction base='CHAR_2'/>
</xsd:simpleType>
```

