
![](img/53aa434bb0522d8a751315156b105fa3_49_0.png)

Implementations that do not fully support all five data types for dates and times may have problems with databases that you try to migrate from another implementation. If you have trouble with a migration, check the source and the destination implementations to see how they represent dates and times.

## DATE data type

The DATE type stores year, month, and day values of a date, in that order. The year value is four digits long, and the month and day values are both two digits long. A DATE value can represent any date from the year 0001 to the year 9999. The length of a DATE is ten positions, as in 1957-08-14.

## TIME WITHOUT TIME ZONE data type

The TIME WITHOUT TIME ZONE data type stores hour, minute, and second values of time. The hours and minutes occupy two digits. The seconds value may be only two digits but may also expand to include an optional fractional part. Therefore this data type can represent a time such as (for example) 32 minutes and 58.436 seconds past 9:00 a.m. as 09:32:58.436.

The precision of the fractional part is implementation-dependent but is at least six digits long. A TIME WITHOUT TIME ZONE value takes up eight positions (including colons) when the value has no fractional part, or nine positions (including the decimal point) plus the number of fractional digits when the value does include a fractional part. You specify TIME WITHOUT TIME ZONE data either as time, which gives you the default of no fractional digits, or as TIME WITHOUT TIME ZONE (p), where p is the number of digit positions to the right of the decimal. The example in the preceding paragraph represents a data type of TIME WITHOUT TIME ZONE (3).

## TIMESTAMP WITHOUT TIME ZONE data type

TIMESTAMP WITHOUT TIME ZONE data type includes both date and time information. The lengths and the restrictions on the values of the components of TIMESTAMP WITHOUT TIME ZONE data are the same as they are for DATE and TIME WITHOUT TIME ZONE data, except for one difference: The default length of the fractional part of the time component of a TIMESTAMP WITHOUT TIME ZONE is six digits rather than zero.

If the value has no fractional digits, the length of a TIMESTAMP WITHOUT TIME ZONE is 19 positions — ten date positions, one space as a separator, and eight time positions, in that order. If fractional digits are present (six digits is the default), the length is 20 positions plus the number of fractional digits. The 20th position is for the decimal point. You specify a field as TIMESTAMP WITHOUT TIME ZONE type by using either TIMESTAMP WITHOUT TIME ZONE or TIMESTAMP WITHOUT TIME ZONE (p), where p is the number of fractional digit positions. The value of p can't be negative, and the implementation determines its maximum value.

## TIME WITH TIME ZONE data type

The TIME WITH TIME ZONE data type is the same as the TIME WITHOUT TIME ZONE data type except this type adds information about the offset from Universal Time (UTC, the successor of Greenwich Mean Time or GMT). The value of the offset may range anywhere from -12:59 to +13:00. This additional information takes up six more digit positions following the time — a hyphen as a separator, a plus or minus sign, and then the offset in hours (two digits) and minutes (two digits) with a colon in between the hours and minutes digits. A TIME WITH TIME ZONE value with no fractional part (the default) is 14 positions long. If you specify a fractional part, the field length is 15 positions plus the number of fractional digits.

## TIMESTAMP WITH TIME ZONE data type

The TIMESTAMP WITH TIME ZONE data type functions the same as the TIMESTAMP WITHOUT TIME ZONE data type except that this data type also adds information about the offset from Universal Time. This additional information takes up six more digit positions following the timestamp. (See the preceding section for the form of the time-zone information.) Including time-zone data sets up 25 positions for a field with no fractional part and 26 positions (plus the number of fractional digits) for fields that do include a fractional part. (Six is the default number of fractional digits.)

## Intervals

The interval data types relate closely to the datetime data types. An interval is the difference between two datetime values. In many applications that deal with dates, times, or both, you sometimes need to determine the interval between two dates or two times.

SQL recognizes two distinct types of intervals: the year-month interval and the day-time interval. A year-month interval is the number of years and months between two dates. A day-time interval is the number of days, hours, minutes, and seconds between two instants within a month. You can't mix calculations involving a year-month interval with calculations involving a day-time interval, because months come in varying lengths (28, 29, 30, or 31 days long).

## XML type

XML is an acronym for eXtensible Markup Language, which defines a set of rules for adding markup to data. The markup structures the data in a way that conveys what the data means. XML enables the sharing of data between very different platforms.

The XML data type has a tree structure, so a root node may have child nodes, which may, in turn, have children of their own. First introduced in SQL:2003, the XML type was fleshed out in SQL/XML:2005, and further augmented in SQL:2008. The 2005 edition defined five parameterized subtypes, while retaining the original plain-vanilla XML type. XML values can exist as instances of two or even more types, because some of the subtypes are subtypes of other subtypes. (Maybe I should call them sub-subtypes, or even sub-sub-subtypes. Fortunately, SQL:2008 defined a standard way of referring to subtypes.)

The primary modifiers of the XML type are SEQUENCE, CONTENT, and DOCUMENT. The secondary modifiers are UNTYPED, ANY, and XMLSCHEMA. Figure 2-1 shows the tree-like structure illustrating the hierarchical relationships among the subtypes.

![](img/53aa434bb0522d8a751315156b105fa3_51_0.png)

The following list is a rundown of the XML types you should be familiar with. Don't freak out if it looks like Greek (or worse yet, Linear A) to you. I give a more detailed explanation of these types in Chapter 18. I've organized the list to begin with the most basic types and end with the most complicated:

- `XML (SEQUENCE)` : Every basic value in XML is either an SQL NULL value or an XQuery sequence. That way, every XML value is an instance of the `XML (SEQUENCE)` type. XQuery is a query language specifically designed to extract information from XML data. This is the most basic XML type.
- `XML (SEQUENCE)` is the least restrictive of the XML types. It can accept values that are not well-formed XML values. The other XML types, on the other hand, aren't quite so forgiving.
- `XML (CONTENT (ANY))` : This is a slightly more restrictive type than `XML (SEQUENCE)`. Every XML value that is either a NULL value or an XQuery document node (or a child of that document node) is an instance of this type. Every instance of XML (CONTENT (ANY)) is also an instance of XML (SEQUENCE). XML values of the XML (CONTENT (ANY)) type are not necessarily well formed, either. Such values may be intermediate results in a query that are later reduced to well-formed values.
- XML (CONTENT (UNTYPED)) : This is more restrictive than XML (CONTENT (ANY)), and thus any value of the XML (CONTENT (UNTYPED)) type is also an instance of the XML (CONTENT (ANY)) type and the XML (SEQUENCE) type. Every XML value that is either the null value or a non-null value of type XML (CONTENT (ANY)) is an XQuery document node D, such that the following is true for every XQuery element node contained in the XQuery tree T rooted in D:
  - The type-name property is xdt:untyped.
  - The nilled property is False.
  - For every XQuery attribute node contained in T, the type property is xdt:untypedAtomic.
  - For every XQuery attribute node contained in T, the type property is a value of type-name XML (CONTENT (UNTYPED)).
- XML (CONTENT (XMLSCHEMA)) : This is a second subtype of XML (CONTENT (ANY)) besides XML (CONTENT (UNTYPED)). As such it is also a subtype of XML (SEQUENCE). Every XML value that is either the null value or a non-null value of type XML (CONTENT (ANY)) and is also an XQuery document node D such that every XQuery element node that is contained in the XQuery tree T rooted in D
  - Is valid according to the XML Schema S, or
  - Is valid according to an XML namespace N in an XML Schema S, or
  - Is valid according to a global element declaration schema component E in an XML schema S, or
  - Is a value of type XML (CONTENT (XMLSCHEMA)), whose type descriptor includes the registered XML Schema descriptor of S, and, if N is specified, the XML namespace URI of N, or if E is specified, the XML namespace URI of E and the XML NCName of E
- XML (DOCUMENT (ANY)) : This is another subtype of XML (CONTENT (ANY)) type with the added restriction that instances of XML (DOCUMENT (ANY)) are document nodes that have exactly one XQuery element node, zero or more XQuery comment nodes, and zero or more XQuery processing instruction nodes.
- XML (DOCUMENT (UNTYPED)) : Every value that is either the NULL value or a non-null value of type XML (CONTENT (UNTYPED)) that is an XQuery document node whose children property has exactly one XQuery element node, zero or more XQuery
