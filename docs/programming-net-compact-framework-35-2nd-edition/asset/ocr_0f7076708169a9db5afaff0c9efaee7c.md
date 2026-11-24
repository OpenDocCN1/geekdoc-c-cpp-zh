```
```xml
<!-- xs:schema id="NewDataSet" xmlns=""
xmlns:xs="http://www.w3.org/2001/XMLSchema"
xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
<!-- xs:element name="NewDataSet" msdata:IsDataSet="True">
<!-- xs:complexType>
<!-- xs:choice maxOccurs="unbounded">
<!-- xs:element name="Categories">
<!-- xs:complexType>
<!-- xs:sequence>
<!-- xs:element name="CategoryID"
type="xs:int" minOccurs="0"/>
<!-- xs:element name="CategoryName"
type="xs:string" minOccurs="0"/>
<!-- xs:element name="Description"
type="xs:string" minOccurs="0"/>
<!-- xs:element name="Picture"
type="xs:base64Binary"
minOccurs="0"/>
<!-- xs:element name="rowguid"
msdata:DataType="System.Guid,
mscorlib, Version=1.0.5000.0,
Culture=neutral,
PublicKeyToken="B77a5c561934e089" -->
```
```

Figure 6.30: The XSD Schema for the Document in Figure 6.29

ing distributed applications. “That is, a Web service is a Web site, and at that Web site are .aspx pages containing class definitions of objects that can be instantiated and accessed via the Internet. From the perspective of a .NET Compact Framework client, the client instantiates client-side objects that represent those server-side classes and then sets properties and invokes methods. A client-side object that represents a Web service is referred to as the proxy object.

Visual Studio .NET will generate proxy object code for you. That code substitutes the transmission of the SOAP messages between the client and the Web site for the method calls you write. That is, the proxy code generates and transmits the XML necessary to invoke the server-side method and parses the returned XML to extract output parameters and the return value.

As the application developer, you code instantiations of objects and invocations of their methods; as an executing assembly, your application posts XML to a URL.

To illustrate the relationship between what you code and what is transmitted, let’s write a Web services application. Our intent in this book is not