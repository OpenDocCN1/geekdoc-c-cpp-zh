line tool, a schema can be generated for a type:

```
xsd MyAssembly.dll /type:PersonWithAttributes
```

The result will be output into an .xsd file:

```
<?xml version="1.0" encoding="utf-8"?>
<xs:schema elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="person" nillable="true"
type="PersonWithAttributes" />
  <xs:complexType name="PersonWithAttributes">
    <xs:sequence>
      <xs:element minOccurs="0" maxOccurs="1" name="name"
type="xs:string" />
      <xs:sequence>
        <xs:attribute names="dateOfBirth" type="xs:dateTime"
use="required" />
      </xs:complexType>
</xs:schema>
```

The tool also works in reverse. It can generate a class (or multiple classes) to use for serialization and deserialization according to a provided XML schema:

```
xsd PersonWithAttributes.xsd /classes
```

This will generate a partial class with properties matching the schema:

```
// <remarks/>
[System.CodeDom.Compiler.GeneratedCodeAttribute("xsd",
"4.6.1055.0")]
[System.SerializableAttribute()]
[System.Diagnostics.DebuggerStepThroughAttribute()]
[System.ComponentModel.DesignerCategoryAttribute("code")]
[System.Xml.Serialization.XmlRootAttribute("person", Namespace="",
IsNullable=true)]
public partial class PersonWithAttributes {
```