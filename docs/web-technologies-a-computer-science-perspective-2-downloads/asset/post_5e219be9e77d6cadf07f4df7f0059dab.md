
so on defined by elements in the WSDL namespace are added to the namespace indicated by the targetNamespace attribute of the WSDL definitions element). Referring to Figure 9.17, we see therefore that ExchangeValues is added to the http://tempuri.org/types namespace.

With that introduction to schemas, we'll now examine the simpleType and complexType elements in the next two sections.

### 9.5.3 User-Defined Simple Types

All of the XML Schema built-in types we have covered are simple. One way of defining a simple user-defined type is to specify one or more restrictions on the values of a simple built-in type. The built-in data type that is restricted is called the base type of the restricted type.

For example, the following XML Schema markup defines a simple data type named memberType that restricts the string built-in data type to just four possible values:

```xml
<simpleType name="memberType">
    <restriction base="string">
        <enumeration value="platinum" />
        <enumeration value="preferred" />
        <enumeration value="gold" />
        <enumeration value="member" />
    </restriction>
</simpleType>
```

If a SOAP (or other XML) document is parsed by software that checks for schema conformance and the content of an element is supposed to be of type memberType as thus defined, then an error will occur when the content of this element is anything other than one of the four strings shown.

All built-in data types have various facets that can be used within a restriction to form a simple user-defined type. The enumeration element, for example, represents a facet that applies to all built-in data types except boolean. I will briefly cover most XML Schema facets here; a complete list of the facets available in XML Schema and the built-in types to which each facet applies can be found in Appendix B of the XML Schema Primer [W3C-XML-SCHEMA-PRIMER-1.0].

In addition to enumeration, some other facets are length, minLength, and maxLength, which apply to string-oriented data types such as string, QName, anyURI, and ID; minInclusive, maxInclusive, minExclusive, and maxExclusive, which apply to numeric and time-oriented data types; and totalDigits and fractionDigits, which apply to most numeric data types. Multiple facets may be used to define a single restricted type. For example,

```xml
<simpleType name="priorityType">
    <restriction base="int">
        <minInclusive value="10" />
        <maxInclusive value="100" />
    </restriction>
</simpleType>
```

defines a simple type priorityType that is an int in the range from 11 to 100 (inclusive; the value 10 is excluded). The length facet is used to specify that string values must be of exactly a certain length, while minLength and maxLength are used to specify lower and upper bounds, respectively, on the acceptable lengths of string values. Thus, an analog to the Java char type can be defined using XML Schema markup such as

```xml
<simpleType name="char">
<restriction base="string">
<length value="1" />
</restriction>
</simpleType>
```

The meanings of the other facets mentioned should be clear from their names.

Another facet, pattern, applies to almost every built-in type except a few of the XML DTD types. It takes a value that is a regular expression and specifies that all values belonging to the restricted type must conform with this expression. The XML Schema regular expression syntax is similar to that described for JavaScript in Section 4.12.5. For instance, the type

```xml
<simpleType name="phoneNumType">
<restriction base="string">
<pattern value="\\d{3}-\\d{3}-\\d{4}" />
</restriction>
</simpleType>
```

will match any input string consisting of exactly 10 digits with hyphens following the third and sixth digits. See Appendix F of [W3C-XML-SCHEMA-DATA-1.0] for complete details on XML Schema regular expression syntax.

In addition to restricting built-in types, simple data types can be defined in several other ways. First, the base type for a restriction can be any simple type, user-defined as well as built-in. Second, a simple type can be formed by taking the union of two or more existing simple types. As a rather odd example, if we wanted to create a data type oddType with values that are either the strings in the memberType enumeration described earlier or a phone number as defined by phoneNumType, we could use the XML Schema markup

```xml
<simpleType name="oddType">
<union memberTypes="memberType phoneNumType" />
</simpleType>
```

The value of memberTypes is a white-space-separated list of simple type names.

Finally, a data type whose values are white-space-separated lists such as the value of memberTypes just given can be created using the XML Schema list element. For example,

```xml
<simpleType name="intList">
<list itemType="int" />
</simpleType>
```

defines a data type with values that are white-space-separated lists of int values. This provides a simple way to represent an array of values.

### 9.5.4 User-Defined Complex Types

As mentioned earlier, complexType is the XML Schema element used to define a complex type, that is, a type whose values are represented in an XML document using markup. For example, Figure 9.17 contains a complexType element defining an XML Schema user-defined complex type named ExchangeValues. An instance document containing an element anExchangeValue conforming with this type definition might look like

```xml
<anExchangeValue xsi:type="ExchangeValues">
<dollars>1.0e+06</dollars>
<euros>0.746826</euros>
<yen>102.56</yen>
</anExchangeValue>
```

Notice that a data value of a complex type will be represented in an XML document by an element that (with certain exceptions, such as empty elements) has as its content other elements specified as part of the type definition. In the example just given, the element of type ExchangeValues contains three elements (dollars, euros, and yen) as content.

Although the syntax of complexType is different from that of the XML DTD ELEMENT tag, their purposes is similar: to define an XML content specification. In the case of complexType, the content is specified indirectly for elements belonging to the defined complex data type, while in the case of ELEMENT the content is specified directly for an element. The sequence element is the XML Schema analog of the sequence operator "," in an XML DTD content specification, so the markup

```xml
<complexType name="ExchangeValues">
<sequence>
<element name="dollars" type="double"/>
<element name="euros" type="double"/>
<element name="yen" type="double"/>
</sequence>
</complexType>
```

is roughly equivalent to the XML DTD markup

```xml
<!ELEMENT anExchangeValue (dollars, euros, yen)>
```

That is, an instance document that contains an element conforming with the ExchangeValues data type must contain three child elements with element type names dollars, euros, and yen, in that order, as shown in an earlier example.

Each of the element elements within a complexType defines an element type that is part of the content of the complex type being defined. As shown, each of the element types has its own associated data type (double in this example), which may be simple or complex, built-in or user-defined. However, if a user-defined type is used, the namespace prefix associated with the schema target namespace must also be used (in the example of Figure 9.17, the appropriate prefix would be tns).

In addition to name and type, element has attributes minOccurs and maxOccurs that are used to specify the minimum number of times that the element must occur and the maximum number of times that it may occur, respectively. Both attribute values default to 1. Thus, markup such as

```xml
<complexType name="Arguments">
<sequence>
<element name="optArg" type="string"
minOccurs="0"/>
</sequence>
</complexType>
```

means that optArg is optional within an element of type Arguments. Any nonnegative integer can be specified as the value for minOccurs and maxOccurs, but it is an error to specify a smaller value for maxOccurs than for minOccurs. Also, the special value unbounded can be specified for maxOccurs, indicating that the expression may be repeated an arbitrary number of times.

You might be wondering how a Java program will respond if it receives a SOAP message that leaves out an optional value: how will this be stored internally in the Java program? In the case of an optional string, as in the last example, it is simply enough to give the corresponding String variable the value null. But what if the optional element is of a type corresponding to a Java primitive type, such as double? The solution is that wscompile represents such variables using the corresponding wrapper class; for instance, it would use Double rather than double as the type of the variable corresponding to the element. Hence, the value null can still be stored in the Java variable corresponding to such an element.

On the other hand, how does a Java program represent an element for which the value of maxOccurs is greater than 1? This is also fairly easy to handle: it stores the data in an array.

An alternative to sequence that is often used in WSDL documents is all. Actually, anyOrder would probably be a better name for this element: the child elements of all may appear in any order within the declared element, but they all must appear exactly once. In fact, an element can be omitted if 0 is specified as the value of its minOccurs attribute (values greater than 1 are not allowed). For example,

```xml
<complexType name="ExchangeValues">
<all>
<element name="dollars" type="double"/>
<element name="euros" type="double"/>
<element name="yen" type="double"/>
</all>
</complexType>
```

still requires that all three elements dollars, euros, and yen appear within an element of type ExchangeValues, but now they are allowed to appear in any order. It is an error
